# API Reference

Complete API documentation for the Aerie Part Management System.

## Table of Contents

- [Authentication](#authentication)
- [Base URL](#base-url)
- [Response Format](#response-format)
- [Error Handling](#error-handling)
- [Endpoints](#endpoints)
  - [Parts](#parts)
  - [Part Actions](#part-actions)
  - [File Operations](#file-operations)
  - [Onshape Integration](#onshape-integration)
  - [Statistics](#statistics)
  - [Authentication](#authentication-endpoints)

## Authentication

All API endpoints require authentication using an API key.

**Header Required:**
```
X-API-Key: your-api-key-here
```

**Example Request:**
```bash
curl -H "X-API-Key: your-api-key" http://localhost:5000/api/parts
```

**Unauthorized Response (401):**
```json
{
  "error": "Unauthorized"
}
```

## Base URL

**Development:**
```
http://localhost:6060/api
```

**Production:**
```
http://localhost:5000/api
```

Or your configured domain/port.

## Response Format

### Success Response

**Status Code:** 200, 201

**Format:**
```json
{
  "part": { /* part object */ },
  "message": "Operation successful"
}
```

### Error Response

**Status Code:** 400, 401, 404, 500

**Format:**
```json
{
  "error": "Error message",
  "field": "fieldName"  // Optional, for validation errors
}
```

## Error Handling

| Status Code | Meaning |
|-------------|---------|
| 200 | Success |
| 201 | Created successfully |
| 400 | Bad request / Validation error |
| 401 | Unauthorized (missing or invalid API key) |
| 404 | Resource not found |
| 500 | Internal server error |

## Endpoints

### Parts

#### GET /api/parts

Get all parts with optional filtering and pagination.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `category` | string | Filter by category (review, cnc, hand, completed) |
| `search` | string | Search in name, notes, subsystem, assigned, material, part_id |
| `sort_by` | string | Sort field (name, status, assigned, created_at) |
| `sort_order` | string | Sort order (asc, desc) - default: desc |
| `limit` | integer | Maximum number of results |
| `offset` | integer | Pagination offset |

**Example:**
```bash
curl -H "X-API-Key: your-key" \
  "http://localhost:5000/api/parts?category=review&limit=10&offset=0"
```

**Response:**
```json
{
  "parts": [
    {
      "id": 1,
      "part_id": "DT-001",
      "name": "Drivetrain Gear",
      "subsystem": "Drivetrain",
      "material": "Aluminum 6061",
      "amount": 2,
      "status": "Pending",
      "category": "review",
      "assigned": "John Doe",
      "notes": "CNC required",
      "type": "cnc",
      "onshape_link": "https://cad.onshape.com/...",
      "misc_info": {},
      "created_at": "2025-01-14T10:30:00Z",
      "updated_at": "2025-01-14T10:30:00Z"
    }
  ],
  "total": 25,
  "limit": 10,
  "offset": 0
}
```

#### POST /api/parts

Create a new part.

**Request Body:**
```json
{
  "partId": "DT-001",
  "name": "Drivetrain Gear",
  "subsystem": "Drivetrain",
  "material": "Aluminum 6061",
  "amount": 2,
  "status": "Pending",
  "category": "review",
  "assigned": "",
  "notes": "CNC required",
  "type": "cnc",
  "onshape_link": "https://cad.onshape.com/...",
  "miscInfo": {}
}
```

**Required Fields:**
- `partId` (string) - Unique part identifier
- `subsystem` (string) - Part subsystem
- `material` (string) - Material type

**Optional Fields:**
- `name` (string)
- `amount` (integer) - Default: 1
- `status` (string) - Default: "Pending"
- `category` (string) - Default: "review"
- `assigned` (string)
- `notes` (string)
- `type` (string) - "cnc" or "hand"
- `onshape_link` (string)
- `miscInfo` (object)

**Response (201):**
```json
{
  "id": 1,
  "part_id": "DT-001",
  "name": "Drivetrain Gear",
  /* ... other fields ... */
}
```

#### GET /api/parts/:id

Get a specific part by ID.

**Example:**
```bash
curl -H "X-API-Key: your-key" http://localhost:5000/api/parts/1
```

**Response:**
```json
{
  "id": 1,
  "part_id": "DT-001",
  /* ... part data ... */
}
```

#### PUT /api/parts/:id

Update a specific part.

**Request Body:**
```json
{
  "name": "Updated Name",
  "status": "In Progress",
  "notes": "Updated notes"
}
```

**Response:**
```json
{
  "id": 1,
  "name": "Updated Name",
  /* ... updated part data ... */
}
```

#### DELETE /api/parts/:id

Delete a specific part.

**Example:**
```bash
curl -X DELETE -H "X-API-Key: your-key" \
  http://localhost:5000/api/parts/1
```

**Response:**
```json
{
  "message": "Part deleted successfully"
}
```

### Part Actions

#### POST /api/parts/:id/approve

Approve a part and move it from review to the appropriate category.

**Request Body:**
```json
{
  "type": "cnc"  // or "hand"
}
```

**Response:**
```json
{
  "message": "Part approved successfully",
  "part": { /* updated part */ }
}
```

#### POST /api/parts/:id/assign

Assign a part to a student.

**Request Body:**
```json
{
  "assigned": "John Doe"
}
```

**Response:**
```json
{
  "message": "Part assigned successfully",
  "part": { /* updated part */ }
}
```

#### POST /api/parts/:id/unclaim

Unclaim a part (remove assignment).

**Response:**
```json
{
  "message": "Part unclaimed successfully",
  "part": { /* updated part */ }
}
```

#### POST /api/parts/:id/complete

Mark a part as completed.

**Response:**
```json
{
  "message": "Part marked as completed",
  "part": { /* updated part */ }
}
```

#### POST /api/parts/:id/revert

Revert a part to its previous state.

**Response:**
```json
{
  "message": "Part reverted successfully",
  "part": { /* updated part */ }
}
```

### File Operations

#### POST /api/parts/:id/upload

Upload a STEP or GLB file for a part.

**Request:**
- Method: POST
- Content-Type: multipart/form-data
- Field name: `file`

**Allowed Extensions:**
- .step
- .stp
- .glb

**Example:**
```bash
curl -X POST \
  -H "X-API-Key: your-key" \
  -F "file=@model.step" \
  http://localhost:5000/api/parts/1/upload
```

**Response:**
```json
{
  "message": "File uploaded successfully",
  "filename": "model.step",
  "glb_filename": "model.glb"  // If STEP file was converted
}
```

#### GET /api/parts/:id/download

Download the original uploaded file.

**Example:**
```bash
curl -H "X-API-Key: your-key" \
  http://localhost:5000/api/parts/1/download \
  -o part-file.step
```

**Response:**
- File download (STEP or GLB)

#### GET /api/parts/:id/file

Get the 3D model file (GLB format) for viewing.

**Example:**
```bash
curl -H "X-API-Key: your-key" \
  http://localhost:5000/api/parts/1/file
```

**Response:**
- GLB file for 3D viewing

### Onshape Integration

#### GET /api/parts/:id/drawing

Get drawing PDF from Onshape.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `onshape_link` | string | Onshape document URL (if not stored in part) |

**Example:**
```bash
curl -H "X-API-Key: your-key" \
  "http://localhost:5000/api/parts/1/drawing?onshape_link=https://cad.onshape.com/..." \
  -o drawing.pdf
```

**Response:**
- PDF file download

#### GET /api/parts/:id/model

Get 3D model from Onshape (GLTF format).

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `onshape_link` | string | Onshape document URL (if not stored in part) |

**Example:**
```bash
curl -H "X-API-Key: your-key" \
  "http://localhost:5000/api/parts/1/model?onshape_link=https://cad.onshape.com/..."
```

**Response:**
- GLTF file

#### POST /api/parts/:id/views

Store camera views for a part.

**Request Body:**
```json
{
  "views": [
    {
      "name": "Front View",
      "camera": {
        "position": [0, 0, 5],
        "target": [0, 0, 0]
      }
    }
  ]
}
```

**Response:**
```json
{
  "message": "Views saved successfully"
}
```

#### GET /api/parts/:id/views

Get all saved camera views for a part.

**Response:**
```json
{
  "views": [
    {
      "name": "Front View",
      "camera": {
        "position": [0, 0, 5],
        "target": [0, 0, 0]
      }
    }
  ]
}
```

#### GET /api/parts/:id/views/:index

Get a specific camera view by index.

**Response:**
```json
{
  "name": "Front View",
  "camera": {
    "position": [0, 0, 5],
    "target": [0, 0, 0]
  }
}
```

### Statistics

#### GET /api/parts/stats

Get overall statistics.

**Response:**
```json
{
  "total": 100,
  "by_category": {
    "review": 15,
    "cnc": 25,
    "hand": 30,
    "completed": 30
  },
  "by_status": {
    "Pending": 15,
    "In Progress": 55,
    "Completed": 30
  },
  "by_subsystem": {
    "Drivetrain": 40,
    "Intake": 30,
    "Shooter": 30
  }
}
```

#### GET /api/parts/leaderboard

Get student leaderboard (parts completed).

**Response:**
```json
{
  "leaderboard": [
    {
      "name": "John Doe",
      "completed": 25,
      "in_progress": 5
    },
    {
      "name": "Jane Smith",
      "completed": 20,
      "in_progress": 3
    }
  ]
}
```

#### GET /api/parts/categories/:category

Get parts by category.

**Parameters:**
- `category`: "review", "cnc", "hand", or "completed"

**Example:**
```bash
curl -H "X-API-Key: your-key" \
  http://localhost:5000/api/parts/categories/review
```

**Response:**
```json
{
  "parts": [ /* array of parts */ ],
  "count": 15
}
```

### Administrative

#### POST /api/parts/wipe

**⚠️ WARNING**: Deletes all parts from the database. Use with extreme caution!

**Request Body:**
```json
{
  "confirm": "DELETE_ALL_PARTS"
}
```

**Response:**
```json
{
  "message": "All parts deleted successfully",
  "count": 100
}
```

### Authentication Endpoints

#### GET /api/parts/auth/check

Check if API key is valid (rate-limited: 2 second delay between checks per IP).

**Response (200):**
```json
{
  "authenticated": true
}
```

**Response (401):**
```json
{
  "error": "Unauthorized"
}
```

**Response (429):**
```json
{
  "error": "Rate limit exceeded. Please wait before trying again."
}
```

## Part Object Schema

```typescript
{
  id: number,                    // Auto-generated
  part_id: string,               // User-defined unique ID
  name: string,                  // Part name
  subsystem: string,             // Subsystem (Drivetrain, Intake, etc.)
  material: string,              // Material type
  amount: number,                // Quantity needed
  status: string,                // "Pending", "In Progress", "Completed"
  category: string,              // "review", "cnc", "hand", "completed"
  assigned: string,              // Assigned student name
  notes: string,                 // Additional notes
  type: string,                  // "cnc" or "hand"
  onshape_link: string,          // Onshape document URL
  misc_info: object,             // Additional metadata
  created_at: string,            // ISO 8601 datetime
  updated_at: string             // ISO 8601 datetime
}
```

## Examples

### JavaScript/Fetch

```javascript
// Get all parts
async function getParts() {
  const response = await fetch('http://localhost:5000/api/parts', {
    headers: {
      'X-API-Key': 'your-api-key'
    }
  });
  const data = await response.json();
  return data.parts;
}

// Create a new part
async function createPart(partData) {
  const response = await fetch('http://localhost:5000/api/parts', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-API-Key': 'your-api-key'
    },
    body: JSON.stringify(partData)
  });
  return await response.json();
}

// Upload a file
async function uploadFile(partId, file) {
  const formData = new FormData();
  formData.append('file', file);

  const response = await fetch(`http://localhost:5000/api/parts/${partId}/upload`, {
    method: 'POST',
    headers: {
      'X-API-Key': 'your-api-key'
    },
    body: formData
  });
  return await response.json();
}
```

### Python/Requests

```python
import requests

API_KEY = "your-api-key"
BASE_URL = "http://localhost:5000/api"
HEADERS = {"X-API-Key": API_KEY}

# Get all parts
response = requests.get(f"{BASE_URL}/parts", headers=HEADERS)
parts = response.json()["parts"]

# Create a new part
part_data = {
    "partId": "DT-001",
    "name": "Gear",
    "subsystem": "Drivetrain",
    "material": "Aluminum",
    "amount": 2
}
response = requests.post(f"{BASE_URL}/parts", json=part_data, headers=HEADERS)
new_part = response.json()

# Upload a file
with open("model.step", "rb") as f:
    files = {"file": f}
    response = requests.post(
        f"{BASE_URL}/parts/1/upload",
        files=files,
        headers=HEADERS
    )
    result = response.json()
```

### cURL

```bash
# Get all parts
curl -H "X-API-Key: your-key" http://localhost:5000/api/parts

# Create a new part
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-key" \
  -d '{"partId":"DT-001","name":"Gear","subsystem":"Drivetrain","material":"Aluminum"}' \
  http://localhost:5000/api/parts

# Upload a file
curl -X POST \
  -H "X-API-Key: your-key" \
  -F "file=@model.step" \
  http://localhost:5000/api/parts/1/upload

# Get statistics
curl -H "X-API-Key: your-key" http://localhost:5000/api/parts/stats

# Get leaderboard
curl -H "X-API-Key: your-key" http://localhost:5000/api/parts/leaderboard
```

## Rate Limiting

The `/api/parts/auth/check` endpoint is rate-limited to prevent brute-force attacks:
- Maximum: 1 request per 2 seconds per IP address
- Exceeding the limit returns a 429 (Too Many Requests) error

## Best Practices

1. **Always include API key** in the `X-API-Key` header
2. **Validate data** before sending to the API
3. **Handle errors gracefully** - check response status codes
4. **Use pagination** for large datasets (limit/offset)
5. **Cache responses** when appropriate
6. **Use HTTPS** in production
7. **Keep API keys secure** - never commit to version control
8. **Test endpoints** with tools like Postman or curl before integrating

---

For more information:
- [Installation Guide](Installation)
- [Development Guide](Development)
- [Configuration](Configuration)
