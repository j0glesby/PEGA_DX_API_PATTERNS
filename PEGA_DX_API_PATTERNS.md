## Document Guide

- Check `pega-dx-mcp-README.md` first; use this file for patterns not covered there.
- This is a living document. If a pattern proves incorrect or incomplete, update it immediately so the same mistake is not repeated across projects.
- At the end of a project, review each pattern: mark verified ones **[Verified]**, mark unused or unvalidated ones **[Unverified]**, and remove any that were wrong.
- All examples use generic placeholder names (`EmbeddedPageName`, `PropertyName`, `FlowActionId`, etc.). Do **not** add project-specific field names, page names, or action IDs here — those belong in project code, not in this reference.

# Pega DX API — Client Integration Patterns

A reference for building web clients against Pega Infinity's DX (Constellation) API. These patterns are non-obvious and will save significant debugging time. Read this before writing any fetch calls.

---

## 1. Base URL — Application-Specific Path Required

The generic API root documented in most guides (`/prweb/api/application/v2`) frequently returns **403 Forbidden**. Pega applications are often served under an application-specific context path:

```
/prweb/app/{application-context}/api/application/v2
```

Find the correct path in App Studio → App Settings, or ask the Pega developer for the access group's portal URL. All API calls in this document use this base URL.

---

## 2. Authentication — OAuth2 Client Credentials

Token endpoint: `POST /prweb/PRRestService/oauth2/v1/token`

```
Authorization: Basic base64(CLIENT_ID:CLIENT_SECRET)
Content-Type:  application/x-www-form-urlencoded

grant_type=client_credentials
```

The response returns `{ access_token }`. Use it as `Authorization: Bearer <token>` on all subsequent requests.

**Important:** The token endpoint path uses `/prweb/PRRestService/...`, not the application-specific base URL. It is a separate, fixed path.

**Client credential delivery — Basic auth header vs. body params:** RFC 6749 allows `client_id` and `client_secret` to be sent either in the `Authorization: Basic ...` header or as body fields. Some Pega configurations reject the header form and require body params instead. If the `Authorization` header approach returns 401, try sending credentials in the body:

```
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=CLIENT_ID&client_secret=CLIENT_SECRET
```

Omit the `Authorization` header in this case. Test which form your Pega instance accepts early in integration.

---

## 3. Case IDs — Two Kinds, One Is Usable in URLs

Pega exposes two identifiers for every case:

| Field | Example | Purpose |
|---|---|---|
| `pzInsKey` / `ID` (from create) | `MYAPP-WORK-CASETYPE T-123` | Full internal key — use in API paths |
| `pyID` / `businessID` | `C-123` | Human-readable — display only |

Always **URL-encode the full case ID** before embedding it in a path — it contains spaces:

```js
const encoded = encodeURIComponent(caseID);
fetch(`/cases/${encoded}`);
```

Never construct API URLs using the business ID (`pyID`). It is only for display.

---

## 4. Creating a Case **[Verified]**

```
POST /cases
Content-Type: application/json

{
  "caseTypeID": "MyApp-Work-MyCaseType",
  "content": { "field": "value" },
  "pageInstructions": [
    {
      "instruction": "UPDATE",
      "target": "SomeEmbeddedPage",
      "content": { "PropertyOne": "value1" }
    }
  ]
}
```

`pageInstructions` is accepted at case creation and is the preferred way to pre-populate embedded pages. Pass `content: {}` alongside it when you have no top-level scalar fields to set.

The response shape:

```json
{
  "ID": "MYAPP-WORK-MYCASETYPE T-123",
  "nextAssignmentInfo": {
    "ID": "ASSIGN-WORKLIST MYAPP-WORK-MYCASETYPE T-123!STEP1",
    "name": "Step One",
    "action": "ActionID"
  }
}
```

Extract and keep all three: `ID` (case ID), `nextAssignmentInfo.ID` (assignment ID), `nextAssignmentInfo.action` (action ID). You need all three to advance the case. Note that the action ID key here is `action`, not `actions[0].ID` — that shape only appears when you GET an assignment directly (see §6).

**`AllowedStartingFields` Requirement — Content Fields Blocked Without It**

`POST /cases` with any `content` or `pageInstructions` fields returns 400 `Error_Invalid_Inputs_content` if the Pega case type does not have an `AllowedStartingFields` data transform configured. This transform acts as an allowlist for which properties may be set at case creation time.

Per the Pega documentation: "There are no views during case creation, so to allow users to update specific fields you need to define a data transform called `AllowedStartingFields` for the case type."

If this transform is not configured, always create the case with an empty body and set fields via the first assignment PATCH instead:

```json
{ "caseTypeID": "MyApp-Work-MyCaseType", "content": {} }
```

**Detection:** if `POST /cases` with any content field returns 400 `Error_Invalid_Inputs_content` but the same call with `content: {}` returns 200, the transform is missing. Ask the Pega developer to configure it, or defer all field writes to the first assignment action.

---

## 5. ETag — Optimistic Locking Is Mandatory

Every `PATCH` to either an assignment **or a case action** requires an `If-Match` header containing the ETag from the **previous response**. Pega rejects with 412 if you omit it or send a stale value.

The ETag is **not in the JSON body**. It comes back as an HTTP response header:

```
ETag: "abc123"
```

Inject it into your JSON wrapper at the fetch layer so callers never need to parse raw headers:

```js
const etag = res.headers.get('ETag') ?? res.headers.get('etag');
if (etag) json.etag = etag;   // preserve quotes — If-Match must match exactly
```

Pass it forward on every PATCH **verbatim, including the surrounding double-quotes**:

```
If-Match: "abc123"
```

**Do not strip the quotes.** Pega ETags are quoted strings (e.g. `"abc123"`). The HTTP spec requires `If-Match` to contain the exact ETag value as returned by the server, quotes included. Stripping the quotes causes a 412 mismatch.

**Which responses carry an ETag:**
- `POST /cases` — returns an ETag, but **it is often immediately stale** (see caveat below). Do not use it directly.
- `PATCH /assignments/{id}/actions/{actionId}` — returns a new ETag; use it for the next step.
- `GET /assignments/{id}/actions/{actionId}` — returns the current ETag; use this for the resume flow.
- `PATCH /cases/{id}/actions/{actionId}` (case-level actions) — also requires `If-Match`. The ETag from your most recent assignment PATCH is valid here.

If you don't have the ETag (e.g., resuming after a page reload), GET the assignment first:

```
GET /assignments/{encoded}
```

**Critical caveat — `POST /cases` ETag is often immediately stale.** Pega runs post-create activities (data transforms, routing rules) synchronously after case creation, updating the case before the client even reads the response. The ETag in the `POST /cases` response header is therefore stale as soon as those activities complete. Never use the `POST /cases` ETag for a stage PUT or the first assignment PATCH — always `GET /cases/{id}` first to obtain a fresh ETag.

Similarly, any operation that modifies the case server-side (file uploads, stage transitions, async processes) may invalidate the current ETag. Re-fetch from `GET /cases/{id}` or `GET /assignments/{id}` before each PATCH when in doubt. File uploads in particular: the upload call may trigger a case update — always get a fresh ETag from `GET /assignments/{id}` immediately after upload, before the submit PATCH.

---

## 6. Assignment Actions vs Case-Level Actions — Use the Right Endpoint

Pega DX API exposes two different PATCH targets and they are **not interchangeable**:

| Endpoint | When to use |
|---|---|
| `PATCH /assignments/{assignmentID}/actions/{actionID}` | Advancing a workflow step — the normal in-flight form submission |
| `PATCH /cases/{caseID}/actions/{actionID}` | Standalone case operations outside the workflow (e.g. `pyUpdateCaseDetails`, `pyReopen`) |
| `POST /cases/{caseID}/stages/next` | Advance to the next primary stage — **POST not PATCH**; use this, not `pyChangeStage` |

**Use the assignment endpoint for every workflow step.** The most common mistake is reaching for the case endpoint (`/cases/{id}/actions/...`) because you already have the case ID in hand. This is wrong for in-progress workflow steps. The assignment ID and action ID come from `nextAssignmentInfo` in the case-create response (see §4) and from `nextAssignmentInfo` in each subsequent PATCH response.

Both endpoints require an `If-Match` header (see §5). Both return a new ETag in the response headers.

**`?viewType=form` is only for assignment actions, never case-level actions.** Adding `?viewType=form` to a `PATCH /cases/{id}/actions/{actionId}` call causes Pega to apply strict form-field validation and reject the request with HTTP 400 `Error_Invalid_Inputs_content` — even if the field names are correct. Omit the query parameter entirely for case-level actions; only use it on assignment PATCH calls where you need the next form's metadata in the response.

---

## 7. Advancing a Case — PATCH an Assignment Action

```
PATCH /assignments/{encodedAssignmentID}/actions/{actionID}?viewType=form
Content-Type: application/json
If-Match: {etag}

{ "content": {} }
```

**`?viewType=form` is essential for intermediate steps.** Without it, the response does not include the next form's data. With it, the response body contains `data.caseInfo.content` populated with whatever Pega computed for the next step, eliminating a follow-up GET.

**Final step caveat — use `?viewType=none` when no next form exists.** When the PATCH advances the case to a completed state or a stage with no further assignment form to render, `?viewType=form` causes Pega to throw `Error_Execution_Error` because it tries to render a form that doesn't exist. Use `?viewType=none` for the final assignment PATCH:

```
PATCH /assignments/{id}/actions/{actionId}?viewType=none
```

The response still returns the updated case state but without form UI metadata. You can tell you're on the final step when `nextAssignmentInfo` is absent from the response. When in doubt, start with `?viewType=form` for all intermediate steps and switch to `?viewType=none` only for the step you know is last.

The PATCH response shape:

```json
{
  "nextAssignmentInfo": { "ID": "...", "name": "...", "action": "..." },
  "assignments": [{ "ID": "...", "name": "...", "actions": [{ "ID": "..." }] }],
  "data": { "caseInfo": { "content": { ... } } }
}
```

`nextAssignmentInfo` and `assignments[0]` are both present in some versions; treat them as fallbacks of each other. The next action ID may be in `nextAssignmentInfo.action` or `assignments[0].actions[0].ID` — check both.

---

## 8. Resuming an In-Progress Case

To resume a case from a list (e.g., after a page reload):

1. **GET** `/cases/{encodedCaseID}` — get the current assignments list.
2. Parse `data.caseInfo.assignments[0]` (or `caseInfo.assignments[0]` — check both paths) for the current assignment ID and available actions.
3. **GET** `/assignments/{encodedAssignmentID}/actions/{actionID}` — fetch the current form state and its ETag.

The case GET response nests under either `data.caseInfo` or `caseInfo` directly depending on the Pega version — check both:

```js
const caseInfo =
  (res.data?.caseInfo) ??
  (res.caseInfo);
```

A case with no open assignments is resolved. Check `pyStatusWork.startsWith('Resolved-')` to determine this before attempting to resume.

**Critical — `GET /assignments/{id}/actions/{actionId}` is required before every PATCH (not just resume).** Calling `GET /assignments/{id}` alone does **not** acquire the editing lock. Without the action-level GET first, the assignment's `actions[]` may be empty and the subsequent PATCH will fail or return a 412. Always call `GET /assignments/{id}/actions/{actionId}` first to open the form session and obtain a valid ETag — this applies to the initial fresh-start flow as well as the resume flow.

**`GET /assignments/next?caseID=...` only finds WORKLIST assignments.** This endpoint searches only the current operator's personal worklist. If a case was created by a service account or backend agent (e.g., via MCP), its assignment may land in a WORKBASKET and will not appear in the results. Use `GET /cases/{id}` and read `caseInfo.assignments[]` directly — it returns all assignments regardless of type — then filter for the WORKLIST assignment per §21.

---

## 9. Listing Cases — Use Data Views, Not /cases

The `/cases` collection endpoint is not reliable for listing an operator's cases with useful field sets. Use Pega **Data Views** instead:

```
POST /data_views/{DataViewID}
Content-Type: application/json

{
  "select": [
    { "field": "pzInsKey" },
    { "field": "pyID" },
    { "field": "pyStatusWork" },
    { "field": "pxCreateDateTime" },
    { "field": "CustomField" }
  ],
  "filter": {
    "filterConditions": {
      "F1": {
        "lhs": { "field": "pxCreateOperator" },
        "comparator": "EQ",
        "rhs": { "value": "operatorID" }
      }
    },
    "logic": "F1"
  },
  "paging": { "pageNumber": 1, "pageSize": 50 }
}
```

Data Views have a `D_` prefix by convention (`D_MyCaseList`, `D_MyDataObject`). Always include `pzInsKey` in the select — it is the full case ID needed for API calls. `pyID` is the display ID only.

---

## 10. File / Attachment Uploads

Upload a file as a temporary attachment, then link it to a case field via `pageInstructions`.

**Step 1 — upload the file:**

```
POST /attachments/upload
[multipart/form-data — do NOT set Content-Type manually; the browser sets the boundary]

appendUniqueIdToFileName: "true"
file: <file binary>           ← v2 API field name is "file" (v1 used "arg" — do NOT use arg in v2)
contextID: <caseID>           ← optional; automatically links the upload to the case
```

Response: `{ "ID": "temp-attachment-id" }`

**Step 2 — link it to a case field in the next PATCH (only needed if contextID was not provided):**

```json
{
  "content": {},
  "pageInstructions": [
    {
      "instruction": "REPLACE",
      "target": ".AttachmentFieldName",
      "content": { "ID": "temp-attachment-id" }
    }
  ]
}
```

The target field on the case must be defined as an **attachment field** (data page `D_pzAttachmentFieldInfo`) in Pega. Pega processes the file server-side after the PATCH — the client never parses file content. Any computed results appear in the response body of the same PATCH (if `?viewType=form` is appended).

**Alternative — link to an action's attachment field via `attachments[]` array**

When the Pega assignment action exposes an attachment property (a field defined as an attachment reference in the action's view), the `pageInstructions REPLACE` approach above will be rejected. Use the `attachments` array in the PATCH body instead:

```json
{
  "content": {},
  "attachments": [
    {
      "type": "File",
      "attachmentFieldName": "AttachmentFieldName",
      "category": "File",
      "ID": "temp-attachment-id"
    }
  ]
}
```

`attachmentFieldName` is the Pega property name of the attachment field as it appears in the action's view (discover it from `GET /assignments/{id}/actions/{actionId}?viewType=page`). The temporary ID from the upload step is passed here directly — Pega converts the temporary instance to a proper work attachment on submit.

**Combining embedded-page content and attachment in a single submit** — `content` (with nested embedded-page data) and `attachments` can be sent together in one PATCH and Pega handles both correctly:

```json
{
  "content": {
    "EmbeddedPageName": {
      "PropertyOne": "value1",
      "PropertyTwo": "value2"
    }
  },
  "attachments": [
    {
      "type": "File",
      "attachmentFieldName": "AttachmentFieldName",
      "category": "File",
      "ID": "temp-attachment-id"
    }
  ]
}
```

Both are persisted in the same submit call. This is the pattern to use when the final step of a workflow must collect intake fields AND an attachment simultaneously. **[Verified]**

**ETag rule for uploads:** the `POST /attachments/upload` call may modify the case, invalidating the current ETag. Always re-fetch the ETag from `GET /assignments/{id}` immediately after upload and before the submit PATCH — do not reuse the ETag from the stage jump or a prior PATCH.

---

## 11. Error Response Shapes — Parse All Three

Pega returns errors in inconsistent structures across versions and error types. A resilient client must check all of them:

```js
const pegaMsg =
  body.errors?.[0]?.message ??
  body.errorDetails?.[0]?.message ??
  body.localizedValue ??
  body.message ??
  `HTTP ${status}`;
```

Common Pega error HTTP status codes:
- **400** — bad request body or invalid field value
- **401** — invalid / expired token
- **403** — wrong API base URL, wrong access group, or operator lacks privilege
- **409** — ETag mismatch (stale optimistic lock); re-fetch the assignment to get a fresh ETag
- **412** — precondition failed (missing or wrong `If-Match` header)

Common Pega error code strings (in `errors[0].message` or `errorDetails[0].message`):

| Error code | Meaning and fix |
|---|---|
| `Error_Invalid_Inputs_content` | Field not in `AllowedStartingFields` (case creation) or not in the action's view (assignment PATCH). Check the action's view for valid field names; remove invalid fields from the body. |
| `Error_Stale_Resource` | ETag is outdated. Re-fetch from `GET /cases/{id}` or `GET /assignments/{id}` and retry. |
| `Error_Invalid_Page_Instructions` | `pageInstructions` target doesn't exist on the case, is misspelled, or is not a writable embedded page. Verify the target name with `GET /assignments/{id}/actions/{actionId}?viewType=page`. |
| `Error_Upload_Empty_File` | The uploaded file has no content. Validate on the client before submitting. |
| `FLOWPROBLEMS` (in assignment ID) | A flow connector failed server-side (misconfigured rule or data transform). The case lands in a `ASSIGN-WORKBASKET ...!FLOWPROBLEMS` assignment. This is a Pega app configuration issue, not an API error. Use the stage jump pattern (§20) to bypass broken connectors. |
| `Error_Execution_Error` (HTTP 500) | Pega threw a server-side exception during processing. Most commonly caused by sending an **empty string for a typed property** (e.g. `""` for a date or number field) — Pega cannot coerce `""` to the target type and throws. Strip all empty-string values from the content object before submitting: `Object.fromEntries(Object.entries(data).filter(([, v]) => v !== ''))`. Never send `""` to date, number, or enum fields. **[Verified]** |

---

## 12. Content-Type Rules

| Request | Content-Type |
|---|---|
| JSON body (cases, assignments, data views) | `application/json` |
| File upload (`/attachments/upload`) | **Omit** — let the browser set `multipart/form-data; boundary=...` |
| OAuth token request | `application/x-www-form-urlencoded` |
| All responses | Always parse as JSON |

Setting `Content-Type: multipart/form-data` manually (without the boundary) will cause the server to reject the upload.

---

## 13. Standard Pega Field Names

These are built-in Pega fields present on every case — use them when selecting from data views:

| Field | Meaning |
|---|---|
| `pzInsKey` | Full case key (unique, use in API paths) |
| `pyID` | Business-readable case ID (display only) |
| `pyStatusWork` | Case status string (e.g. `New`, `Resolved-Completed`) |
| `pxCreateDateTime` | ISO-8601 creation timestamp |
| `pxUpdateDateTime` | ISO-8601 last update timestamp |
| `pxCreateOperator` | Operator ID of the creator |
| `pxCreateOpName` | Display name of the creator |

Custom fields live alongside these without any namespace prefix.

---

## 14. Minimal fetchDx Wrapper

A single authenticated fetch wrapper is all you need. Inject the ETag here so all call sites can read `json.etag` uniformly:

```ts
async function fetchDx(path: string, options: RequestInit = {}): Promise<unknown> {
  const url = `${API_BASE_URL}${path}`;
  const headers: Record<string, string> = {
    Accept: 'application/json',
    ...(options.headers as Record<string, string>),
  };
  if (token) headers['Authorization'] = `Bearer ${token}`;

  const res = await fetch(url, { ...options, headers });

  if (!res.ok) {
    let msg = `${res.status} ${res.statusText}`;
    try {
      const body = await res.json() as Record<string, unknown>;
      msg = (body.errors as Array<{message?:string}>)?.[0]?.message
        ?? (body.errorDetails as Array<{message?:string}>)?.[0]?.message
        ?? body.localizedValue as string
        ?? body.message as string
        ?? msg;
    } catch { /* ignore */ }
    throw new Error(msg);
  }

  const json = await res.json() as Record<string, unknown>;
  const etag = res.headers.get('ETag') ?? res.headers.get('etag');
  if (etag) json['etag'] = etag;  // preserve quotes — If-Match requires exact ETag value
  return json;
}
```

---

## 15. Quick-Reference: Call Sequence for a Multi-Step Case

```
1. POST   /attachments/upload              → tempAttachmentID
2. POST   /cases                           → caseID, assignmentID, actionID
3. GET    /cases/{caseID}                  → fresh ETag (POST ETag is stale — see §5)
4. GET    /assignments/{asgn}/actions/{act}→ open editing lock, confirms valid ETag
5. PATCH  /assignments/{asgn}/actions/{act}?viewType=form   [with pageInstructions if attaching]
          If-Match: <etag from step 4>
          → nextAssignmentInfo, data.caseInfo.content, new ETag header
6. PATCH  /assignments/{asgn}/actions/{act}?viewType=form   [repeat for each intermediate step]
          If-Match: <etag from previous PATCH>
          body: { "content": {} }          (empty if Pega owns the data)
7. PATCH  /assignments/{asgn}/actions/{act}?viewType=none   [final step only — no next form]
          If-Match: <etag from previous PATCH>
8. (case transitions to Resolved when no nextAssignmentInfo is returned)
```

To resume at step 5+ after a reload:
```
GET /cases/{encodedCaseID}                 → assignments[0].ID + actions[0].ID
GET /assignments/{asgn}/actions/{act}      → open editing lock + fresh ETag
Then continue from step 5
```

---

## 16. Client State — What to Persist Across Multi-Step Forms

For any multi-step form backed by a Pega workflow, you must persist three values across every step transition — not just the case ID:

| Value | Source | Needed for |
|---|---|---|
| `caseId` | `POST /cases` → `ID` | Case-level GET/PATCH calls, display |
| `assignmentId` | `POST /cases` → `nextAssignmentInfo.ID`, refreshed each PATCH | Next PATCH URL |
| `actionId` | `POST /cases` → `nextAssignmentInfo.action`, refreshed each PATCH | Next PATCH URL |
| `etag` | Response header of POST/PATCH, refreshed each PATCH | `If-Match` on next PATCH |

Store all four in your client state (localStorage draft, Zustand store, etc.) and update all four after every PATCH response. Missing any one of them causes the next step to fail.

After each PATCH, extract the next assignment info with a fallback:

```js
const nextAsgn =
  res.nextAssignmentInfo ??
  (res.assignments?.[0]
    ? { ID: res.assignments[0].ID, action: res.assignments[0].actions?.[0]?.ID }
    : null);
```

When `nextAsgn` is null, the case has completed (no more open steps).

---

## 17. Screen Flows — How They Actually Work (and When to Avoid Them)

A Pega screen flow groups multiple form screens into a single assignment. Each screen has its own action ID (e.g. `CollectStep1`, `CollectStep2`). The full assignment ID in the URL always refers to the parent assignment, not the individual screen.

**To discover screen flow steps and their navigation IDs:**

```
GET /assignments/{id}/actions/{currentStepActionId}?viewType=page
```

Look at `uiResources.navigation.steps[]`. Each step has:
- `actionID` — the flow action ID for that screen (e.g. `CollectStep1`)
- `ID` — the navigation step ID used for the PATCH endpoint (e.g. `AssignmentSF1`)
- `links.open.href` — the exact URL for navigating to that step

Only the **current** step's view fields are returned. You cannot GET future steps' fields while on the current step.

**To navigate to a specific screen within the flow** (the "Next" button equivalent):

```
PATCH /assignments/{id}/navigation_steps/{stepNavigationID}?viewType=page
If-Match: {etag}
Content-Type: application/json

{ "content": {}, "pageInstructions": [...] }
```

`stepNavigationID` comes from `uiResources.navigation.steps[].ID` (e.g. `AssignmentSF1`), **not** from the action ID. This endpoint saves current-screen data and advances to the target screen without running exit connectors. The response returns the new screen's view fields.

**The broken-connector risk:** If submitting a screen step triggers a Pega flow connector that fails server-side (e.g. a misconfigured data transform or routing rule), the case lands in a `FLOWPROBLEMS` workbasket. This is a Pega app configuration issue, not an API error. The symptom: the PATCH returns 200 but the response shows `ASSIGN-WORKBASKET ...!FLOWPROBLEMS` instead of a next assignment.

**For WSS / headless intake forms, skip the screen flow entirely.** Collect all data locally across multiple UI screens, then submit in a single `POST /cases` call with all data in `pageInstructions`, and jump the stage directly (see §20). This is more reliable because:
- You control exactly when data is written
- You avoid mid-flow connector failures
- All user data can be gathered locally and submitted in a single Pega call

---

## 18. Embedded Pages — Finding Real Property Names **[Verified]**

Pega form fields often live inside embedded pages (not directly on the case). The display label ("Contact First Name") does not match the property path.

**To find property names for the current screen:**

```
GET /assignments/{id}/actions/{actionId}?viewType=page
```

Parse `uiResources.resources.views.{viewName}` recursively. Fields have a `config.value` like `@P .EmbeddedPageName.PropertyName`. Strip `@P ` and the leading `.` to get the Pega property path:

```
config.value = "@P .SomeEmbeddedPage.SomeProperty"
→ embedded page: SomeEmbeddedPage
→ property within page: SomeProperty
```

**To find property names for a future screen (e.g. screen 2 of a screen flow)** when you cannot navigate to it due to a broken connector:

```
GET /cases/{completedCaseID}/views/{viewName}
```

Use the ID of a case that has already completed that screen (e.g. found via audit trail or created by a Pega admin). The response `data.caseInfo.content` shows the embedded page's actual stored values with real property names. You can also extract field references from `uiResources.resources.views.{viewName}` the same way as above.

**To write to an embedded page**, use `pageInstructions` in the PATCH body — `content` alone cannot target nested pages:

```json
{
  "content": { "TopLevelField": "value" },
  "pageInstructions": [
    {
      "instruction": "UPDATE",
      "target": "SomeEmbeddedPage",
      "content": {
        "PropertyOne": "value1",
        "PropertyTwo": "value2"
      }
    }
  ]
}
```

`pageInstructions` must be forwarded through any server-side proxy alongside `content` — it is a sibling key in the request body, not nested inside `content`.

---

## 19. Server-Side Proxy (BFF) Patterns **[Verified]**

When Pega is behind a server-side proxy (e.g., a Node/Express BFF that holds OAuth credentials), two extra rules apply:

**Forward `If-Match` from client to Pega.** The ETag is generated per-client-session and must flow from the browser → BFF → Pega unchanged. The BFF must not generate or cache its own ETag; it must pass through whatever the browser sends.

```ts
const ifMatch = req.headers['if-match'];
const headers: Record<string, string> = {};
if (ifMatch) headers['If-Match'] = String(ifMatch);
// include in pegaFetch options
```

**Inject ETag into the JSON response body.** HTTP response headers from Pega are not automatically forwarded to the browser through a JSON proxy. Extract the ETag from Pega's response and attach it to the JSON body before returning to the client — otherwise the browser has no way to read it:

```ts
const raw = upstream.headers.get('ETag') ?? upstream.headers.get('etag');
if (raw) {
  const json = await upstream.json();
  json.etag = raw; // preserve quotes — If-Match requires the exact quoted ETag value
  res.json(json);
}
```

**Never set `Content-Type` on multipart uploads.** When proxying a file upload from the browser to Pega's `/attachments/upload`, do not set `Content-Type: multipart/form-data` — the browser or `FormData` API sets it with the correct boundary automatically. Setting it manually removes the boundary and Pega rejects the request.
---

## 20. Directly Jumping to a Stage **[Verified]**

When a flow connector is broken, or when a headless client collects all data locally and needs to fast-forward the case to a known stage (e.g. after submitting a multi-screen intake form in one shot), use the stage PUT:

```
PUT /cases/{encodedCaseID}/stages/{stageID}
If-Match: {etag}
Content-Type: application/json

{}
```

`stageID` is the internal stage identifier (e.g. `PRIM2`, `PRIM0`). Find it from `GET /cases/{id}` → `data.caseInfo.stages[].ID`.

The response is the full updated case info — same shape as `GET /cases/{id}` — with the new assignments for the target stage already populated. Extract the next assignment from `data.caseInfo.assignments[0]`.

**Important:**
- Requires a valid `If-Match` ETag. If you don't have one, `GET /cases/{id}` first — the response header carries the current ETag.
- This bypasses all flow connectors between the current and target stage. Any data transforms or routing rules attached to the skipped connectors will not run. Use only when you have independently ensured the case data is correct.
- A 409 CONFLICT usually means a stale or missing ETag, not a state conflict.

**Recommended headless intake pattern when the screen-flow connector is broken:**
1. Collect all form data locally across multiple UI screens (no API calls during navigation)
2. `POST /cases` with all data in `pageInstructions` → caseID + ETag
3. `GET /cases/{id}` → fresh ETag (the POST ETag is stale — see §5)
4. `PUT /cases/{id}/stages/{targetStageID}` → advances to target stage, returns next assignment
5. Proceed with the target stage's assignment (e.g. upload, review)

**Caveat — `AllowedStartingFields` must be configured for step 2 to accept data.** Without it, `POST /cases` with any `pageInstructions` or `content` fields returns 400. See §4. If the transform is missing, step 2 becomes `POST /cases` with empty `content: {}` and all form data must be collected via the target stage's assignment PATCH instead.

**Writing intake/embedded-page data when `AllowedStartingFields` is absent — use the target stage's assignment action**

Even if `POST /cases` cannot accept any content, embedded-page fields that appear in the action's view of a later-stage assignment are fully writable via that assignment's PATCH. Discovery steps:

1. `GET /assignments/{id}/actions/{actionId}?viewType=page` — parse `uiResources.resources.views.{viewName}` for field references (`config.value` like `@P .EmbeddedPageName.PropertyName`). Fields with `config.readOnly !== true` are writable.
2. The same fields are returned in `data.caseInfo.content.EmbeddedPageName` of the GET response with their current values.
3. Submit them nested under the embedded page name in `content`:
   ```json
   { "content": { "EmbeddedPageName": { "PropertyOne": "value1" } } }
   ```
4. Pega persists all embedded-page data on case save — the values are visible in Dev Studio's Intake Details tab and in subsequent action views. **[Verified]**

This pattern lets a headless client collect intake data across multiple UI screens and submit it all in the final assignment PATCH, bypassing the `AllowedStartingFields` limitation entirely.

---

## 21. Multiple Assignments After a Stage Jump — Finding the Right One **[Verified]**

After `PUT /cases/{id}/stages/{stageID}`, the response may contain more than one assignment. Pega commonly creates two:

| Type | ID prefix | Purpose |
|---|---|---|
| **WORKLIST** | `ASSIGN-WORKLIST` | The operator-facing assignment your client should act on |
| **WORKBASKET** | `ASSIGN-WORKBASKET` | Internal routing/flow assignment — ignore from the client |

The WORKLIST assignment has `actions[]` populated with available action IDs; the WORKBASKET assignment typically has an empty `actions[]`. Filter for the WORKLIST type (or the one with non-empty actions) when extracting the next step:

```js
const assignments = caseInfo?.assignments ?? [];
const target =
  assignments.find((a) => a.ID?.includes('ASSIGN-WORKLIST')) ??
  assignments.find((a) => (a.actions?.length ?? 0) > 0) ??
  assignments[0]; // last-resort fallback
```

Use `target.ID` as the assignment ID and `target.actions[0].ID` as the action ID for the subsequent PATCH.

**Note:** The `data.caseInfo` nesting is inconsistent across Pega versions. Check both paths:

```js
const caseInfo = stageResponse.data?.caseInfo ?? stageResponse.caseInfo;
```

---

## 22. Save-Only PATCH — Persist Data Without Advancing the Flow **[Verified]**

```
PATCH /assignments/{encodedAssignmentID}/actions/{actionID}/save
Content-Type: application/json
If-Match: {etag}

{ "content": {}, "pageInstructions": [...] }
```

The `/save` suffix saves form data in-progress without triggering flow connectors, routing rules, or required-field validation. Only dictionary-level (property-type) validations run. The response returns an updated ETag that must be used for any subsequent call.

**When to use it:**
- Autosave during a long multi-screen form
- Writing data to the case after detecting a broken connector, without advancing the flow
- Any time you want to persist partial content before the user is ready to submit

**Key differences from the submit PATCH:**
- Does not advance to the next assignment step
- Does not trigger data transforms or routing rules attached to flow connectors
- Required-field validation is skipped — partial content is accepted
- Returns a new ETag; use it for the next save or the eventual submit PATCH

The response shape and ETag forwarding rules are the same as a regular assignment PATCH (see §5 and §19).

---

## 23. OAuth Password Grant — Operator-Scoped Tokens

When an endpoint requires a token that carries a specific operator's identity (e.g., for assignment actions that are operator-scoped, or A2A/Agent API calls that need operator context), use the password grant instead of client_credentials:

```
POST /prweb/PRRestService/oauth2/v1/token
Authorization: Basic base64(CLIENT_ID:CLIENT_SECRET)
Content-Type:  application/x-www-form-urlencoded

grant_type=password&username={operatorID}&password={operatorPassword}
```

The response shape is the same as client_credentials: `{ access_token, expires_in }`. Use the token as `Authorization: Bearer <token>` on downstream calls.

**When you need this:** endpoints that act on behalf of a specific operator (not a service account). Most DX API calls work with client_credentials tokens; reach for the password grant only when client_credentials tokens are rejected or the operation requires operator context.

**Token caching:** cache the operator token the same way as the client_credentials token — store it with an expiry timestamp and refresh it a few minutes before it expires (see §14 for the pattern).

**Note:** Some Pega Infinity configurations disable the password grant for security hardening. Client credentials is the standard and preferred flow for machine-to-machine integrations. Confirm with the Pega administrator that the password grant is enabled before building a dependency on it.
