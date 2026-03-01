# MetaMech Simulation Studio - API Documentation

Complete API reference for MetaMech Simulation Studio backend.

**Base URL:** `http://localhost:3001/api` (development)  
**Production:** `https://app.metamechsolutions.com/api`

---

## Authentication

All endpoints except `/auth/register` and `/auth/login` require authentication.

**Authentication Method:** JWT Bearer Token

```
Authorization: Bearer YOUR_JWT_TOKEN
```

---

## Auth Endpoints

### Register New User

**POST** `/auth/register`

Create a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",           // optional
  "lastName": "Doe",             // optional
  "organization": "Acme Corp"    // optional
}
```

**Response (201):**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "organization": "Acme Corp",
    "role": "user"
  },
  "token": "jwt_token_here"
}
```

**Errors:**
- `400` - Missing required fields
- `409` - User already exists

---

### Login

**POST** `/auth/login`

Authenticate existing user.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (200):**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "organization": "Acme Corp",
    "role": "user"
  },
  "token": "jwt_token_here"
}
```

**Errors:**
- `400` - Missing credentials
- `401` - Invalid credentials
- `403` - Account deactivated

---

### Get Current User

**GET** `/auth/me`

Get authenticated user's profile.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Response (200):**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "organization": "Acme Corp",
  "role": "user",
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

---

### Logout

**POST** `/auth/logout`

Logout current user (client-side token invalidation).

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Response (200):**
```json
{
  "message": "Logged out successfully"
}
```

---

### Request Password Reset

**POST** `/auth/forgot-password`

Request password reset email.

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Response (200):**
```json
{
  "message": "If the email exists, a reset link has been sent"
}
```

---

### Reset Password

**POST** `/auth/reset-password`

Reset password with token from email.

**Request Body:**
```json
{
  "token": "reset_token_from_email",
  "newPassword": "newpassword123"
}
```

**Response (200):**
```json
{
  "message": "Password reset successful"
}
```

**Errors:**
- `400` - Invalid or expired token

---

## Project Endpoints

### List Projects

**GET** `/projects`

Get all projects for authenticated user.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Query Parameters:**
- `search` (optional) - Search by name or description
- `sort` (optional) - Sort field (default: `updated_at`)
- `order` (optional) - Sort order (default: `DESC`)

**Response (200):**
```json
{
  "projects": [
    {
      "id": "uuid",
      "name": "My Project",
      "description": "Project description",
      "thumbnailUrl": "/uploads/thumbnail.png",
      "version": 1,
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-02T00:00:00.000Z",
      "lastOpened": "2024-01-02T00:00:00.000Z",
      "tags": ["tag1", "tag2"]
    }
  ]
}
```

---

### Get Project

**GET** `/projects/:id`

Get single project by ID with full data.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Response (200):**
```json
{
  "id": "uuid",
  "name": "My Project",
  "description": "Project description",
  "data": {
    "schemaVersion": 3,
    "name": "My Project",
    "units": "mm",
    "scene": {},
    "camera": {},
    "processNodes": [],
    "processEdges": [],
    "scenarios": [],
    "environmentAssets": [],
    "actors": [],
    "underlays": []
  },
  "thumbnailUrl": "/uploads/thumbnail.png",
  "version": 1,
  "createdAt": "2024-01-01T00:00:00.000Z",
  "updatedAt": "2024-01-02T00:00:00.000Z",
  "tags": []
}
```

**Errors:**
- `404` - Project not found

---

### Create Project

**POST** `/projects`

Create new project.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Request Body:**
```json
{
  "name": "My New Project",
  "description": "Optional description",
  "data": {}, // optional, defaults to empty project
  "tags": ["tag1"]  // optional
}
```

**Response (201):**
```json
{
  "id": "uuid",
  "name": "My New Project",
  "description": "Optional description",
  "data": {
    "schemaVersion": 3,
    "processNodes": [],
    // ... default empty structure
  },
  "thumbnailUrl": null,
  "version": 1,
  "createdAt": "2024-01-01T00:00:00.000Z",
  "updatedAt": "2024-01-01T00:00:00.000Z",
  "tags": ["tag1"]
}
```

---

### Update Project

**PUT** `/projects/:id`

Update existing project.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Request Body:**
```json
{
  "name": "Updated Name",           // optional
  "description": "Updated desc",    // optional
  "data": {},                       // optional
  "thumbnailUrl": "/uploads/...",   // optional
  "tags": ["tag1", "tag2"]         // optional
}
```

**Response (200):**
```json
{
  "id": "uuid",
  "name": "Updated Name",
  "description": "Updated desc",
  "data": {},
  "thumbnailUrl": "/uploads/...",
  "version": 2,  // incremented
  "updatedAt": "2024-01-03T00:00:00.000Z",
  "tags": ["tag1", "tag2"]
}
```

**Errors:**
- `404` - Project not found

---

### Duplicate Project

**POST** `/projects/:id/duplicate`

Create copy of existing project.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Response (201):**
```json
{
  "id": "new_uuid",
  "name": "My Project (Copy)",
  "description": "...",
  "thumbnailUrl": null,
  "version": 1,
  "createdAt": "2024-01-03T00:00:00.000Z",
  "updatedAt": "2024-01-03T00:00:00.000Z",
  "tags": []
}
```

---

### Delete Project

**DELETE** `/projects/:id`

Delete project permanently.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Response (200):**
```json
{
  "message": "Project deleted successfully"
}
```

**Errors:**
- `404` - Project not found

---

### Save Project Version

**POST** `/projects/:id/versions`

Save current project state as a version.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Request Body:**
```json
{
  "comment": "Added new conveyor system"  // optional
}
```

**Response (201):**
```json
{
  "message": "Version saved successfully",
  "version": 2
}
```

---

## Upload Endpoints

### Upload File

**POST** `/uploads`

Upload file (underlay image, DWG, export).

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
Content-Type: multipart/form-data
```

**Form Data:**
- `file` - File to upload (required)
- `projectId` - Associated project ID (optional)
- `purpose` - File purpose: `underlay`, `export`, `thumbnail` (optional)

**Response (201):**
```json
{
  "id": "uuid",
  "filename": "abc123.png",
  "originalFilename": "layout.png",
  "url": "/uploads/abc123.png",
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

**Allowed File Types:**
- Images: `.jpg`, `.jpeg`, `.png`, `.webp`
- CAD: `.dwg`, `.dxf`

**Max File Size:** 50MB

**Errors:**
- `400` - No file uploaded or invalid type
- `413` - File too large

---

### Get File Metadata

**GET** `/uploads/:id`

Get uploaded file metadata.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Response (200):**
```json
{
  "id": "uuid",
  "filename": "abc123.png",
  "originalFilename": "layout.png",
  "fileType": "image/png",
  "fileSize": 1234567,
  "url": "/uploads/abc123.png",
  "purpose": "underlay",
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

---

### Delete File

**DELETE** `/uploads/:id`

Delete uploaded file.

**Headers:**
```
Authorization: Bearer YOUR_TOKEN
```

**Response (200):**
```json
{
  "message": "File deleted successfully"
}
```

---

## Health Check

### Health Check

**GET** `/health`

Check API health status (no auth required).

**Response (200):**
```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

---

## Error Responses

All error responses follow this format:

```json
{
  "error": {
    "message": "Error description",
    "code": "ERROR_CODE",      // optional
    "details": {}              // optional, development only
  }
}
```

### Common HTTP Status Codes

- `200` - Success
- `201` - Created
- `204` - No Content
- `400` - Bad Request
- `401` - Unauthorized (not logged in)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `409` - Conflict (e.g., duplicate email)
- `413` - Payload Too Large
- `429` - Too Many Requests
- `500` - Internal Server Error

---

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **Limit:** 100 requests per 15 minutes per IP
- **Response when exceeded:** `429 Too Many Requests`

```json
{
  "error": {
    "message": "Too many requests from this IP, please try again later."
  }
}
```

---

## CORS Policy

**Development:** `http://localhost:5173`  
**Production:** `https://app.metamechsolutions.com`

Credentials (cookies) are allowed for same-origin requests.

---

## Examples

### Complete Authentication Flow

```javascript
// 1. Register
const registerRes = await fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'password123'
  })
});
const { token } = await registerRes.json();

// 2. Use token for authenticated requests
const projectsRes = await fetch('/api/projects', {
  headers: { 'Authorization': `Bearer ${token}` }
});
const { projects } = await projectsRes.json();
```

### Create and Update Project

```javascript
// Create project
const createRes = await fetch('/api/projects', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    name: 'My Simulation',
    description: 'Warehouse layout'
  })
});
const project = await createRes.json();

// Update project
const updateRes = await fetch(`/api/projects/${project.id}`, {
  method: 'PUT',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    data: {
      // Full project data
      schemaVersion: 3,
      processNodes: [/* ... */],
      // ...
    }
  })
});
```

### Upload Underlay Image

```javascript
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('projectId', project.id);
formData.append('purpose', 'underlay');

const uploadRes = await fetch('/api/uploads', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`
  },
  body: formData
});
const upload = await uploadRes.json();
```

---

## Client Libraries

### Axios Configuration

```javascript
import axios from 'axios';

axios.defaults.baseURL = 'http://localhost:3001';
axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;

// With interceptors
axios.interceptors.response.use(
  response => response,
  error => {
    if (error.response?.status === 401) {
      // Handle unauthorized
    }
    return Promise.reject(error);
  }
);
```

---

## Webhooks (Future)

Webhook support is planned for:
- Project updates
- Simulation completions
- Export completions

---

**MetaMech Simulation Studio API** v1.0.0

For questions: api@metamechsolutions.com
