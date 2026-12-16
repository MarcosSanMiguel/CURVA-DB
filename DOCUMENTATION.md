# CURVA Ultra Database — Technical Repository Documentation

> **Version:** 2.4.0  
> **Backend Runtime:** Google Apps Script (V8 Engine) & Google Sheets  
> **AI Extraction Engine:** Google Gemini (`gemini-3.5-flash-lite`)  
> **Frontend Architecture:** Self-Contained HTML5/ES6+ Single-File Components (WordPress Custom HTML Blocks)  
> **Primary Read API:** Google Visualization API (`gviz/tq`)  
> **Primary Write API:** Google Apps Script Web App Endpoint (`doPost`)  
> **Affiliation:** Sam Nunn School of International Affairs, Georgia Institute of Technology (CURVA Project, Dr. Kirk Bowman)

---

## 1. Executive Architecture Summary

The **CURVA Ultra Database** is a specialized, open-access academic repository and multimedia archive documenting global football/soccer ultra supporter groups across six key research dimensions (Identification, History, Behavior, Ideology, Organization, and Representation).

Because the public web portal is hosted on a managed WordPress multisite instance (`sites.gatech.edu/curva`) where server configuration and custom backend deployments are restricted, the entire application employs a **Serverless, Decoupled CQRS Architecture (Command Query Responsibility Segregation)**:

```
                                  ┌────────────────────────────────────────┐
                                  │      Client (Browser / WordPress)      │
                                  └───────────────┬────────────────────────┘
                                                  │
                 ┌────────────────────────────────┴────────────────────────────────┐
                 │                                                                 │
      READ PATH (High-Speed Queries)                                    WRITE PATH (Mutations & AI Ingest)
                 │                                                                 │
                 ▼                                                                 ▼
┌─────────────────────────────────┐                               ┌─────────────────────────────────┐
│     Google Visualization API    │                               │    Google Apps Script Web App   │
│            (GViz / TQ)          │                               │            (Code.gs)            │
│   • JSONP/JSON Table Response   │                               │   • LockService (Concurrency)   │
│   • Global CDN Caching          │                               │   • Admin Passcode Auth         │
│   • Zero Apps Script Quota Cost │                               │   • MailApp (Feedback/Alerts)   │
└────────────────┬────────────────┘                               └───────┬─────────────────┬───────┘
                 │                                                        │                 │
                 │                                                        │                 │ Multimodal PDF
                 │                                                        ▼                 ▼
                 │                                              ┌───────────────────┐ ┌─────────────┐
                 │                                              │ Google Drive API  │ │ Gemini API  │
                 │                                              │ (Temporary Staging│ │(flash-lite) │
                 │                                              │  CURVA_Staging)   │ └─────────────┘
                 │                                              └───────────────────┘
                 ▼                                                        │
┌─────────────────────────────────────────────────────────────────────────▼─────────────────────────┐
│                                       Google Sheets Database                                      │
│   [Groups]  •  [Responses]  •  [Sources]  •  [Media]  •  [Tifos]  •  [Feedback]  •  [Raw_Logs]   │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Architectural Pillars
1. **Zero-Backend Maintenance:** Google Sheets acts as the relational database; Google Apps Script operates as the transactional API.
2. **CQRS Read/Write Separation:**
   - **Queries (Read Path):** The client directly queries Google Sheets using Google's Visualization API endpoint (`gviz/tq?tqx=out:json`). Reads bypass Apps Script runtime entirely, eliminating execution timeout limits and daily quotas for public visitors.
   - **Commands (Write Path):** All mutations (creates, updates, batch edits, deletions, and feedback) funnel through `Code.gs` via HTTP `POST` requests secured with a script-managed admin passcode.
3. **Four-Stage Multimodal AI Ingestion Pipeline:** Automatic extraction of 20–30 page research PDFs into relational rows using Gemini (`gemini-3.5-flash-lite`), orchestrated via chunked client-server handshakes with automated rollback capabilities.
4. **Self-Contained Single-File Components:** Every UI view (`home.html`, `group.html`, `tifo.html`, `media.html`, `about.html`) bundles its own scoped CSS, markup, and vanilla ES6+ JavaScript, enabling drop-in deployment inside WordPress Custom HTML blocks.

---

## 2. Repository File Structure

```
CURVA Database/
├── Code.gs             # Backend controller: doPost router, AI extraction, CRUD mutations, locking, email
├── appsscript.json     # Apps Script project manifest (OAuth scopes, runtime settings, deployment mode)
├── home.html           # Main portal: directory catalog, multi-faceted filtering, equirectangular map, AI ingestion modal
├── group.html          # Single group profile: 6 research dimensions, Q&A accordions, dirty-tracking batch editor
├── media.html          # Standalone media player: YouTube embeds, responsive image lightbox, tag manager
├── tifo.html           # Standalone tifo viewer: choreography metadata, year/type filters, admin editor
├── about.html          # Contextual overview: research methodology, academic mission, image showcases
├── images/             # Static repository image assets for documentation and offline backups
└── DOCUMENTATION.md    # This technical specification
```

---

## 3. Database Schema Specification (Google Sheets)

The database consists of structured sheets within a single Google Spreadsheet workbook (`SHEET_ID = 1-13y-zJ8Q6eR-y3yT9-9b...`). 

### 3.1. `Groups` Tab (Parent Table)
Stores primary identity and metadata for each registered Ultra group.

| Column Index | Field Name | Data Type | Key Type | Description / Constraints |
|:---:|:---|:---|:---:|:---|
| 0 | `group_id` | String | **PK** | Unique identifier (format: `GRP_0001`, auto-incrementing zero-padded). |
| 1 | `ultra_group` | String | Index | Group display name (e.g. *Curva Nord*, *Bad Blue Boys*). |
| 2 | `associated_club` | String | Index | Associated professional football club (e.g. *SS Lazio*, *GNK Dinamo*). |
| 3 | `city` | String | Dimension | City of origin. |
| 4 | `country` | String | Dimension | Country of origin (standardized country name matching map coordinates). |
| 5 | `group_tags` | String | CSV List | Categorical classification tags (e.g. `Ultras, Antifa, Terrace Culture`). |
| 6 | `created_at` | ISO 8601 String | Metadata | Timestamp when the group was ingested or created. |
| 7 | `notes` | String | Optional | Administrative notes or internal comments. |

### 3.2. `Responses` Tab (Child Table)
Stores structured survey question-and-answer pairs extracted from research PDFs or input by researchers.

| Column Index | Field Name | Data Type | Key Type | Description / Constraints |
|:---:|:---|:---|:---:|:---|
| 0 | `response_id` | String | **PK** | Hierarchical unique ID (format: `${groupId}_RES_${index}`, e.g., `GRP_0001_RES_001`). |
| 1 | `group_id` | String | **FK** | References `Groups.group_id`. |
| 2 | `ultra_group` | String | Denormalized | Cached group name to simplify single-sheet inspection. |
| 3 | `section_number`| Integer | Dimension | Numeric section indicator (1 through 6). |
| 4 | `section_name` | String | Dimension | Section title (e.g., *Ideological Dimension*). |
| 5 | `question_number`| String | Question ID | Coded question identifier (e.g., `1.1`, `3.4`, `4.12`). |
| 6 | `question` | String | Text | Full verbatim question text. |
| 7 | `binary_or_choice`| String | Categorical | Leading categorical/token answer (e.g., `Yes`, `No`, `Left-wing`, `Amateur`). Extracted via first period delimiter. |
| 8 | `answer_text` | String | Long Text | Detailed analytical answer and narrative explanation. |
| 9 | `confidence` | String | Enum | Confidence rating: `Well-supported`, `Partially supported`, `Not found with sufficient confidence`, `Not applicable`. |
| 10| `confidence_note`| String | Text | Methodological note explaining confidence grading. |
| 11| `research_notes` | String | Text | Archival commentary, internal flags, or researcher remarks. |

### 3.3. `Sources` Tab (Child Table)
Maintains bibliographic citations and web links extracted from research document appendices.

| Column Index | Field Name | Data Type | Key Type | Description / Constraints |
|:---:|:---|:---|:---:|:---|
| 0 | `source_id` | String | **PK** | Scoped unique ID (format: `${groupId}_S${index}`, e.g., `GRP_0001_S001`). |
| 1 | `group_id` | String | **FK** | References `Groups.group_id`. |
| 2 | `ultra_group` | String | Denormalized | Cached group name. |
| 3 | `source_type` | String | Enum | Categorical type: `Academic`, `Journalism`, `Official`, `Documentary / Video`, `Social Media / Community`, `Other`. |
| 4 | `title` | String | Text | Citation title or article headline. |
| 5 | `url` | String | URL | Direct link to reference source. |

### 3.4. `Media` Tab (Child Table)
Stores photographic and video records associated with ultra groups.

| Column Index | Field Name | Data Type | Key Type | Description / Constraints |
|:---:|:---|:---|:---:|:---|
| 0 | `media_id` | String | **PK** | Scoped unique ID (format: `${groupId}_MED_${index}`, e.g., `GRP_0001_MED_001`). |
| 1 | `group_id` | String | **FK** | References `Groups.group_id`. |
| 2 | `ultra_group` | String | Denormalized | Cached group name. |
| 3 | `media_type` | String | Enum | `YouTube Video` or `Image URL`. |
| 4 | `media_link` | String | URL | Primary media source URL (YouTube watch URL or direct image CDN URL). |
| 5 | `tags` | String | CSV List | Media tags (e.g., `Pyro, Corteo, Home Stand, Banner`). |
| 6 | `media_title` | String | Text | Title of media item. |
| 7 | `media_description` | String | Long Text | Contextual description of the event or video. |
| 8 | `thumbnail_url`| String | URL | Preview thumbnail (auto-generated for YouTube: `https://img.youtube.com/vi/{id}/mqdefault.jpg`). |

### 3.5. `Tifos` Tab (Child Table)
Specialized gallery storing stadium choreographies, massive card displays, and banners.

| Column Index | Field Name | Data Type | Key Type | Description / Constraints |
|:---:|:---|:---|:---:|:---|
| 0 | `tifo_id` | String | **PK** | Scoped unique ID (format: `${groupId}_TIF_${index}`, e.g., `GRP_0001_TIF_001`). |
| 1 | `group_id` | String | **FK** | References `Groups.group_id`. |
| 2 | `ultra_group` | String | Denormalized | Cached group name. |
| 3 | `tifo_title` | String | Text | Headline title of the display. |
| 4 | `year` | String | Date/Year | Year of matchday display (e.g. `2018`). |
| 5 | `media_type` | String | Enum | `Image URL` or `YouTube Video`. |
| 6 | `media_link` | String | URL | Target image/video link. |
| 7 | `description` | String | Long Text | Narrative describing the match, opponent, and design of the tifo. |
| 8 | `thumbnail_url`| String | URL | Display thumbnail URL. |
| 9 | `tags` | String | CSV List | Tifo tags (e.g. `Derby, Overhead Banner, Card Display, Pyro Choreography`). |

### 3.6. Audit & Operational Tabs
- **`Raw_Logs`:** Logs timestamp, `groupId`, step name (`chunk_1`, `chunk_2`, etc.), and raw JSON output returned by Gemini.
- **`Errors`:** Logs timestamp, `groupId`, calling step, exception string, and request payload snippet.
- **`Feedback`:** Stores user-submitted suggestions, corrections, and comments from the public portal.

---

## 4. Backend Controller Method Reference (`Code.gs`)

`Code.gs` executes within the Google Apps Script V8 runtime. All write requests route through `doPost(e)`.

```
=============================================================================================
Method Summary: Code.gs
=============================================================================================
Core Router:
  • doPost(e)

File Staging & Drive Management:
  • stagePdf(base64Data, fileName)
  • cleanupStagedFile(fileId)
  • abortIngestion(fileId, groupId)

AI Extraction Pipeline:
  • getNextGroupId(sheet)
  • processChunk1(fileId)
  • processChunk2(fileId, groupId, ultraGroup)
  • processChunk3(fileId, groupId, ultraGroup)
  • processChunk4(fileId, groupId, ultraGroup)
  • appendResponses(groupId, ultraGroup, responses)
  • callGemini(base64Data, promptText)

CRUD Operations & Cascading Mutations:
  • updateSingleField(tabName, idColumn, idValue, field, value)
  • createMediaItem(p)
  • createSourceItem(p)
  • createTifoItem(p)
  • deleteRowById(tabName, idColumn, idValue)
  • deleteRowsMatchingValue(sheet, colName, matchVal)
  • deleteGroup(groupId)
  • updateGroupProfile(groupId, profile)

Batch Mutation Helpers:
  • batchUpdateResponses(updates)
  • batchUpdateSources(updates)
  • batchUpdateMedia(updates)
  • batchUpdateTifos(updates)

Feedback, Logging & System Utilities:
  • handleSendFeedback(data)
  • logRaw(groupId, stepName, rawJson)
  • logError(groupId, stepName, errorMessage, snippet)
  • jsonResponse(obj, statusCode)
  • authorizeEmailSending()
  • initTifosSheet()
=============================================================================================
```

### 4.1. Core Router & Concurrency Control

#### `doPost(e)`
- **Purpose:** Entry point for all incoming HTTP `POST` requests sent to the Apps Script Web App URL.
- **Concurrency Locking:** Acquires a script lock via `LockService.getScriptLock().waitLock(30000)`. If multiple requests arrive concurrently, subsequent requests wait up to 30 seconds for the lock to release, guaranteeing atomic writes and preventing ID collision race conditions.
- **Authentication Check:** 
  - Allows `action === "send_feedback"` without authentication.
  - For all other actions, verifies `data.passcode === PropertiesService.getScriptProperties().getProperty("ADMIN_PASSCODE")`. Returns HTTP 401 on mismatch.
- **Returns:** JSON serialized via `jsonResponse(result, statusCode)`. Always releases the lock in a `finally` block.

---

### 4.2. File Staging & Ingestion Rollback

#### `stagePdf(base64Data, fileName)`
- **Parameters:** `base64Data` (string), `fileName` (string).
- **Behavior:**
  1. Locates or creates a Google Drive folder named `"CURVA_Staging_Temp"`.
  2. Strips data URL headers (e.g. `data:application/pdf;base64,`).
  3. Decodes binary using `Utilities.base64Decode()`.
  4. Creates a temporary `application/pdf` Blob and saves it into Drive.
- **Returns:** `{ status: "success", fileId: "<DRIVE_FILE_ID>" }`.

#### `cleanupStagedFile(fileId)`
- **Parameters:** `fileId` (string).
- **Behavior:** Calls `DriveApp.getFileById(fileId).setTrashed(true)`.

#### `abortIngestion(fileId, groupId)`
- **Parameters:** `fileId` (string), `groupId` (string).
- **Behavior:** Executes a compensating rollback transaction:
  1. Trashes the temporary staged PDF file from Google Drive if `fileId` is present.
  2. Triggers `deleteGroup(groupId)` to purge any partial records created across all sheets if `groupId` was assigned.
- **Returns:** `{ status: "success", aborted: true, driveCleaned: boolean, groupDeleted: boolean }`.

---

### 4.3. AI Extraction Pipeline Methods

#### `callGemini(base64Data, promptText)`
- **Parameters:** `base64Data` (string), `promptText` (string).
- **Runtime Model:** `gemini-3.5-flash-lite`.
- **Behavior:**
  - Retrieves `GEMINI_API_KEY` from `PropertiesService.getScriptProperties()`.
  - Dispatches an HTTP `POST` to `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`.
  - Transmits a multimodal payload with PDF inline data (`mimeType: "application/pdf"`) alongside the structured extraction prompt.
  - Enforces `generationConfig: { responseMimeType: "application/json" }` to guarantee valid JSON candidate output.
- **Error Handling:** Throws an exception on non-200 responses or empty candidates.

#### `getNextGroupId(sheet)`
- **Parameters:** `sheet` (SpreadsheetApp.Sheet - Groups tab).
- **Behavior:** Scans column A for existing `GRP_XXXX` keys, calculates `Math.max(parsedIds)`, and returns the next formatted string (e.g., `GRP_0014`).

#### `processChunk1(fileId)`
- **Target Data:** Page 1 Group Profile + Section 1 (Group Identification, 1.1–1.6) + Section 2 (Historical Dimension, 2.1–2.5).
- **Behavior:**
  1. Reads staged PDF from Drive.
  2. Invokes Gemini with Chunk 1 schema prompt.
  3. Generates new `groupId` via `getNextGroupId`.
  4. Appends a new row to `Groups` sheet.
  5. Calls `appendResponses(groupId, ultraGroup, result.responses)`.
- **Returns:** `{ status: "success", groupId, ultraGroup, count }`.

#### `processChunk2(fileId, groupId, ultraGroup)`
- **Target Data:** Section 3 (Behavioral Dimension, 3.1–3.7) + Section 4 (Ideological Dimension, 4.1–4.15).
- **Behavior:** Calls Gemini, logs raw output to `Raw_Logs`, and appends parsed Q&A items to `Responses`.

#### `processChunk3(fileId, groupId, ultraGroup)`
- **Target Data:** Section 5 (Organizational Dimension, 5.1–5.20) + Section 6 (Representational Dimension, 6.1–6.21).
- **Behavior:** Calls Gemini, logs raw output to `Raw_Logs`, and appends parsed Q&A items to `Responses`.

#### `processChunk4(fileId, groupId, ultraGroup)`
- **Target Data:** "Works Cited" or "SOURCES" bibliography appendix.
- **Behavior:**
  1. Instructs Gemini to parse source entries and classify them into standard source types.
  2. Generates scoped source IDs (`${groupId}_S001`, `${groupId}_S002`, etc.).
  3. Bulk appends rows to `Sources` sheet using `setValues()`.
  4. **Post-Processing:** Automatically invokes `cleanupStagedFile(fileId)` to purge the PDF from Google Drive.
- **Returns:** `{ status: "success", groupId, sourcesCount }`.

#### `appendResponses(groupId, ultraGroup, responses)`
- **Parameters:** `groupId` (string), `ultraGroup` (string), `responses` (array of objects).
- **Behavior:**
  - Scans existing `Responses` sheet to find the current maximum index for `groupId`.
  - Splits leading binary or categorical tokens from `answer_text` at the first period delimiter (e.g., `"Yes. The group actively uses pyro..."` -> Token: `"Yes"`, Answer: `"The group actively uses pyro..."`).
  - Constructs a 2D matrix of row values and executes a single `sheet.getRange(...).setValues(rows)` call for maximum execution speed.

---

### 4.4. Mutation, Deletion & Batch Helpers

#### `deleteRowsMatchingValue(sheet, colName, matchVal)`
- **High-Performance Deletion Pattern:** Instead of executing `sheet.deleteRow()` in an O(N) loop (which triggers catastrophic latency in Google Sheets due to repeated sheet recalculation), this function:
  1. Reads the entire sheet into memory via `getDataRange().getValues()`.
  2. Filters out matching rows in JavaScript memory.
  3. Clears sheet contents (`clearContents()`).
  4. Writes back the retained data using a single `setValues()` batch call.
- **Returns:** Integer count of deleted rows.

#### `deleteGroup(groupId)`
- **Cascading Delete Execution:** Purges all child records across all tables linked by foreign key:
  - `Groups` (where `group_id === groupId`)
  - `Responses` (where `group_id === groupId`)
  - `Sources` (where `group_id === groupId`)
  - `Media` (where `group_id === groupId`)
  - `Tifos` (where `group_id === groupId`)
- **Returns:** `{ status: "success", deletedGroupId: groupId }`.

#### `updateGroupProfile(groupId, profile)`
- **Parameters:** `groupId` (string), `profile` (object with updated `ultra_group`, `associated_club`, `city`, `country`, `group_tags`).
- **Synchronized Denormalization:** Updates the master row in `Groups`. If the `ultra_group` name was altered, it iterates through `Responses`, `Sources`, `Media`, and `Tifos` sheets to update all denormalized group name strings, maintaining referential integrity across the system.

#### Batch Update Functions (`batchUpdateResponses`, `batchUpdateSources`, `batchUpdateMedia`, `batchUpdateTifos`)
- **Pattern:** Accepts an array of update objects (`updates: [...]`).
- **Optimization:** Loads sheet data once, constructs a HashMap lookup table mapping Primary Keys to physical row numbers (`rowMap[id] = rowIndex`), and applies cell updates.

---

### 4.5. Feedback & Public Actions

#### `handleSendFeedback(data)`
- **Parameters:** `data` (`{ groupName, groupId, dimension, senderEmail, message }`).
- **Security:** Public endpoint — no admin passcode required.
- **Behavior:**
  1. Constructs an email notification specifying group, dimension, user email, and message body.
  2. Dispatches an email to Dr. Kirk Bowman (`kirk.bowman@inta.gatech.edu`) via `MailApp.sendEmail()`. If `senderEmail` is valid, sets `replyTo`.
  3. Appends an audit entry into the `Feedback` tab of the spreadsheet.
- **Returns:** `{ status: "success", message: "Feedback sent successfully" }`.

---

## 5. API & Action Routing Protocol

All write requests are HTTP `POST` requests sent with payload `{ action: "<ACTION_NAME>", passcode: "<PASSCODE>", ... }`.

| Action Name | Required Parameters | Auth Req? | Function Called | Expected Output |
|:---|:---|:---:|:---|:---|
| `verify_passcode` | `passcode` | Yes | Direct validation | `{ status: "success", verified: true }` |
| `stage_pdf` | `base64Data`, `fileName` | Yes | `stagePdf` | `{ status: "success", fileId }` |
| `ingest_chunk_1` | `fileId` | Yes | `processChunk1` | `{ status: "success", groupId, ultraGroup, count }` |
| `ingest_chunk_2` | `fileId`, `groupId`, `ultraGroup` | Yes | `processChunk2` | `{ status: "success", groupId, count }` |
| `ingest_chunk_3` | `fileId`, `groupId`, `ultraGroup` | Yes | `processChunk3` | `{ status: "success", groupId, count }` |
| `ingest_chunk_4` | `fileId`, `groupId`, `ultraGroup` | Yes | `processChunk4` | `{ status: "success", groupId, sourcesCount }` |
| `abort_ingestion` | `fileId`, `groupId` | Yes | `abortIngestion` | `{ status: "success", aborted: true }` |
| `update_group_profile` | `groupId`, `profile` | Yes | `updateGroupProfile` | `{ status: "success", groupId, updated: true }` |
| `update_field` | `tabName`, `idColumn`, `idValue`, `field`, `value` | Yes | `updateSingleField` | `{ status: "success", updated: { ... } }` |
| `batch_update_responses` | `updates` (array) | Yes | `batchUpdateResponses` | `{ status: "success", updated: count }` |
| `batch_update_sources` | `updates` (array) | Yes | `batchUpdateSources` | `{ status: "success", updated: count }` |
| `batch_update_media` | `updates` (array) | Yes | `batchUpdateMedia` | `{ status: "success", updated: count }` |
| `batch_update_tifos` | `updates` (array) | Yes | `batchUpdateTifos` | `{ status: "success", updated: count }` |
| `create_media` | `payload` or fields | Yes | `createMediaItem` | `{ status: "success", mediaId }` |
| `delete_media` | `mediaId` | Yes | `deleteRowById("Media", ...)` | `{ status: "success", deletedId }` |
| `create_tifo` | `payload` or fields | Yes | `createTifoItem` | `{ status: "success", tifoId }` |
| `delete_tifo` | `tifoId` | Yes | `deleteRowById("Tifos", ...)` | `{ status: "success", deletedId }` |
| `create_source` | `payload` or fields | Yes | `createSourceItem` | `{ status: "success", sourceId }` |
| `delete_source` | `sourceId` | Yes | `deleteRowById("Sources", ...)` | `{ status: "success", deletedId }` |
| `delete_group` | `groupId` | Yes | `deleteGroup` | `{ status: "success", deletedGroupId }` |
| `send_feedback` | `message`, `groupName`, `groupId`, `dimension`, `senderEmail` | **No** | `handleSendFeedback` | `{ status: "success", message: "..." }` |

---

## 6. Frontend Component Architecture & Engineering Patterns

The frontend consists of standalone single-file HTML components embedded within WordPress Custom HTML blocks.

### 6.1. Google Visualization (GViz) Data Ingestion Pattern
All query traffic leverages Google's Visualization endpoint:
```javascript
const GVIZ_URL = tab => `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:json&sheet=${tab}`;

function parseGviz(rawText) {
    // Strips the JSONP envelope: /*O_o*/ google.visualization.Query.setResponse({...});
    const start = rawText.indexOf('{');
    const end = rawText.lastIndexOf('}');
    if (start === -1 || end === -1) return [];
    
    const json = JSON.parse(rawText.substring(start, end + 1));
    const cols = json.table.cols.map(c => (c && c.label) ? c.label.toLowerCase().trim() : '');
    
    return json.table.rows.map(row => {
        const item = {};
        row.c.forEach((cell, idx) => {
            const key = cols[idx];
            if (key) {
                item[key] = cell ? (cell.v !== null ? cell.v : '') : '';
            }
        });
        return item;
    });
}
```

### 6.2. Interactive Equirectangular Projection Map (`home.html`)
The main portal renders a dependency-free interactive world map by projecting geographic centroid coordinates onto a 2:1 equirectangular world map graphic (`Equirectangular_projection_SW.jpg`).

```javascript
// Mathematical conversion of WGS84 (lat/lng) coordinates to percentage offsets:
const [lat, lng] = COUNTRY_COORDS[country];
const xPercent = (lng + 180) / 360 * 100;
const yPercent = (90 - lat) / 180 * 100;

// Render pin element dynamically:
pin.style.left = `${xPercent}%`;
pin.style.top = `${yPercent}%`;
```
Clicking any country pin filters the active catalog in real time without external mapping libraries like Leaflet or Mapbox.

### 6.3. Client-Side Dirty Tracking & Batch Save Bar (`group.html`)
To prevent unnecessary network calls while enabling rapid inline editing by researchers, `group.html` implements client-side dirty state tracking:
1. When an admin modifies an input or textarea, the component caches the mutation in staging objects (`pendingResponseEdits`, `pendingSourceEdits`, `pendingMediaEdits`, `pendingTifoEdits`, `pendingGroupProfileEdits`).
2. A sticky bottom bar (`curvaDirtySaveBar`) updates dynamically, displaying the count of pending edits.
3. Clicking **"Save All Changes"** bundles all staged mutations into respective batch arrays and dispatches them in parallel using `Promise.all`:
   ```javascript
   await Promise.all([
       callBackend({ action: 'batch_update_responses', updates: Object.values(pendingResponseEdits) }),
       callBackend({ action: 'batch_update_sources', updates: Object.values(pendingSourceEdits) }),
       callBackend({ action: 'batch_update_media', updates: Object.values(pendingMediaEdits) }),
       callBackend({ action: 'batch_update_tifos', updates: Object.values(pendingTifoEdits) }),
       updateProfilePromise
   ]);
   ```

---

## 7. Security, Quotas, and Failure Recovery

### 7.1. Security Considerations
- **Admin Authentication:** Protected by an environment secret (`ADMIN_PASSCODE`) managed via Apps Script's `PropertiesService`.
- **Public Surface:** Only `send_feedback` is unauthenticated. All write and delete actions reject invalid or missing passcodes with HTTP 401.
- **Input Sanitization:** All client components implement an `escapeHtml()` helper to neutralize XSS vectors before injecting user strings into innerHTML.

### 7.2. Quota Management
- **Read Scalability:** Utilizing GViz uncouples reads from Google Apps Script execution quotas, allowing the public site to withstand heavy traffic spikes.
- **Execution Timeout Mitigation:** Google Apps Script enforces a 6-minute maximum execution time. By dividing PDF analysis across four discrete client-orchestrated chunk requests, each individual execution completes well within 15–30 seconds.

### 7.3. Fault Tolerance & Compensation
If an error occurs during PDF extraction or if the user clicks "Cancel Ingestion":
- The client triggers an `AbortController.abort()` to drop in-flight fetch connections.
- The client dispatches `abort_ingestion`, which trashes the temporary Drive PDF and executes `deleteGroup(groupId)` to delete any orphaned rows in Google Sheets.

---

## 8. Deployment & Environment Setup

1. **Google Sheets Workbook:** Create a Google Sheet with tabs: `Groups`, `Responses`, `Sources`, `Media`, `Tifos`, `Raw_Logs`, `Errors`, `Feedback`.
2. **Google Apps Script:**
   - Paste `Code.gs` into the project editor.
   - Configure Script Properties in **Project Settings > Script Properties**:
     - `ADMIN_PASSCODE`: Secret administrative password.
     - `GEMINI_API_KEY`: Google AI Studio API key.
   - Run `authorizeEmailSending()` once to authorize the `MailApp` OAuth scope.
   - Run `initTifosSheet()` once to initialize and style the Tifos tab.
3. **Web App Deployment:**
   - Click **Deploy > New Deployment**.
   - Type: **Web app**.
   - Execute as: **Me (User deploying)**.
   - Who has access: **Anyone** (allows anonymous visitors to submit feedback and admin calls via passcode).
4. **WordPress Integration:**
   - Paste `home.html`, `group.html`, `tifo.html`, `media.html`, and `about.html` into corresponding WordPress Custom HTML blocks.
   - Update `APPS_SCRIPT_URL` and `SHEET_ID` in the JavaScript configuration constants at the top of each script block.
