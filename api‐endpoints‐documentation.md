# API Docs


## Categories

### Get All Categories
- **Method:** `GET`
- **URL:** `/api/categories`
- **Request:** No body required
- **Response:**
```json
[
  {
    "id": "cat_123",
    "name": "Technical Support",
    "description": "Category for technical issues and support requests",
    "tags": [
      {
        "key": "type",
        "value": "support"
      }
    ]
  }
]
```

### Get Category by ID
- **Method:** `GET`
- **URL:** `/api/categories/{id}`
- **Request:** No body required
- **Response:**
```json
{
  "id": "cat_123",
  "name": "Technical Support",
  "description": "Category for technical issues and support requests",
  "tags": [
    {
      "key": "type",
      "value": "support"
    }
  ]
}
```

### Create Category
- **Method:** `POST`
- **URL:** `/api/categories`
- **Request:**
```json
{
  "name": "Technical Support",
  "description": "Category for technical issues and support requests",
  "tags": [
    {
      "key": "type",
      "value": "support"
    }
  ]
}
```
- **Response:**
```json
{
  "id": "cat_123",
  "name": "Technical Support",
  "description": "Category for technical issues and support requests",
  "tags": [
    {
      "key": "type",
      "value": "support"
    }
  ]
}
```

### Update Category
- **Method:** `PUT`
- **URL:** `/api/categories/{id}`
- **Request:**
```json
{
  "name": "Updated Technical Support",
  "description": "Updated category description",
  "tags": [
    {
      "key": "type",
      "value": "support"
    }
  ]
}
```
- **Response:**
```json
{
  "id": "cat_123",
  "name": "Updated Technical Support",
  "description": "Updated category description",
  "tags": [
    {
      "key": "type",
      "value": "support"
    }
  ]
}
```

### Delete Category
- **Method:** `DELETE`
- **URL:** `/api/categories/{id}`
- **Request:** No body required
- **Response:** `204 No Content`

## Sub Categories

### Get All Sub Categories
- **Method:** `GET`
- **URL:** `/api/subcategories`
- **Request:** No body required
- **Response:**
```json
[
  {
    "id": "subcat_456",
    "categoryId": "cat_123",
    "name": "Hardware Issues",
    "description": "Sub-category for hardware related problems"
  }
]
```

### Get Sub Categories by Category ID
- **Method:** `GET`
- **URL:** `/api/categories/{categoryId}/subcategories`
- **Request:** No body required
- **Response:**
```json
[
  {
    "id": "subcat_456",
    "categoryId": "cat_123",
    "name": "Hardware Issues",
    "description": "Sub-category for hardware related problems"
  }
]
```

### Get Sub Category by ID
- **Method:** `GET`
- **URL:** `/api/subcategories/{id}`
- **Request:** No body required
- **Response:**
```json
{
  "id": "subcat_456",
  "categoryId": "cat_123",
  "name": "Hardware Issues",
  "description": "Sub-category for hardware related problems"
}
```

### Create Sub Category
- **Method:** `POST`
- **URL:** `/api/subcategories`
- **Request:**
```json
{
  "categoryId": "cat_123",
  "name": "Hardware Issues",
  "description": "Sub-category for hardware related problems"
}
```
- **Response:**
```json
{
  "id": "subcat_456",
  "categoryId": "cat_123",
  "name": "Hardware Issues",
  "description": "Sub-category for hardware related problems"
}
```

### Update Sub Category
- **Method:** `PUT`
- **URL:** `/api/subcategories/{id}`
- **Request:**
```json
{
  "categoryId": "cat_123",
  "name": "Updated Hardware Issues",
  "description": "Updated sub-category description"
}
```
- **Response:**
```json
{
  "id": "subcat_456",
  "categoryId": "cat_123",
  "name": "Updated Hardware Issues",
  "description": "Updated sub-category description"
}
```

### Delete Sub Category
- **Method:** `DELETE`
- **URL:** `/api/subcategories/{id}`
- **Request:** No body required
- **Response:** `204 No Content`

## Tags

### Get All Tags
- **Method:** `GET`
- **URL:** `/api/tags`
- **Request:** No body required
- **Response:**
```json
[
  {
    "key": "priority",
    "value": "high"
  },
  {
    "key": "department",
    "value": "IT"
  }
]
```

### Create Tag
- **Method:** `POST`
- **URL:** `/api/tags`
- **Request:**
```json
{
  "key": "priority",
  "value": "high"
}
```
- **Response:**
```json
{
  "key": "priority",
  "value": "high"
}
```

### Update Tag
- **Method:** `PUT`
- **URL:** `/api/tags/{key}`
- **Request:**
```json
{
  "key": "priority",
  "value": "critical"
}
```
- **Response:**
```json
{
  "key": "priority",
  "value": "critical"
}
```

### Delete Tag
- **Method:** `DELETE`
- **URL:** `/api/tags/{key}`
- **Request:** No body required
- **Response:** `204 No Content`

## Tickets

### Get All Tickets
- **Method:** `GET`
- **URL:** `/api/tickets`
- **Query Parameters:** `status`, `priority`, `severity`, `categoryId`, `subCategoryId`, `userId`, `agentId`
- **Request:** No body required
- **Response:**
```json
[
  {
    "id": "ticket_789",
    "categoryId": "cat_123",
    "subCategoryId": "subcat_456",
    "userId": "user_101",
    "title": "Computer won't start",
    "description": "Desktop computer fails to boot up",
    "content": "When I press the power button, nothing happens. No lights, no fans spinning.",
    "tagIds": ["tag_urgent", "tag_hardware"],
    "agentId": "agent_202",
    "status": "open",
    "priority": "high",
    "severity": "high",
    "createdAt": "2023-01-01T00:00:00Z",
    "updatedAt": "2023-01-01T00:00:00Z",
    "closedAt": null
  }
]
```

### Get Ticket by ID
- **Method:** `GET`
- **URL:** `/api/tickets/{id}`
- **Request:** No body required
- **Response:**
```json
{
  "id": "ticket_789",
  "categoryId": "cat_123",
  "subCategoryId": "subcat_456",
  "userId": "user_101",
  "title": "Computer won't start",
  "description": "Desktop computer fails to boot up",
  "content": "When I press the power button, nothing happens. No lights, no fans spinning.",
  "tagIds": ["tag_urgent", "tag_hardware"],
  "agentId": "agent_202",
  "status": "open",
  "priority": "high",
  "severity": "high",
  "createdAt": "2023-01-01T00:00:00Z",
  "updatedAt": "2023-01-01T00:00:00Z",
  "closedAt": null
}
```

### Create Ticket
- **Method:** `POST`
- **URL:** `/api/tickets`
- **Request:**
```json
{
  "categoryId": "cat_123",
  "subCategoryId": "subcat_456",
  "userId": "user_101",
  "title": "Computer won't start",
  "description": "Desktop computer fails to boot up",
  "content": "When I press the power button, nothing happens. No lights, no fans spinning.",
  "tagIds": ["tag_urgent", "tag_hardware"],
  "priority": "high",
  "severity": "high"
}
```
- **Response:**
```json
{
  "id": "ticket_789",
  "categoryId": "cat_123",
  "subCategoryId": "subcat_456",
  "userId": "user_101",
  "title": "Computer won't start",
  "description": "Desktop computer fails to boot up",
  "content": "When I press the power button, nothing happens. No lights, no fans spinning.",
  "tagIds": ["tag_urgent", "tag_hardware"],
  "agentId": null,
  "status": "open",
  "priority": "high",
  "severity": "high",
  "createdAt": "2023-01-01T00:00:00Z",
  "updatedAt": "2023-01-01T00:00:00Z",
  "closedAt": null
}
```

### Update Ticket
- **Method:** `PUT`
- **URL:** `/api/tickets/{id}`
- **Request:**
```json
{
  "categoryId": "cat_123",
  "subCategoryId": "subcat_456",
  "userId": "user_101",
  "title": "Updated: Computer won't start",
  "description": "Updated description",
  "content": "Updated detailed content",
  "tagIds": ["tag_urgent", "tag_hardware"],
  "agentId": "agent_202",
  "status": "in_progress",
  "priority": "medium",
  "severity": "medium"
}
```
- **Response:**
```json
{
  "id": "ticket_789",
  "categoryId": "cat_123",
  "subCategoryId": "subcat_456",
  "userId": "user_101",
  "title": "Updated: Computer won't start",
  "description": "Updated description",
  "content": "Updated detailed content",
  "tagIds": ["tag_urgent", "tag_hardware"],
  "agentId": "agent_202",
  "status": "in_progress",
  "priority": "medium",
  "severity": "medium",
  "createdAt": "2023-01-01T00:00:00Z",
  "updatedAt": "2023-01-02T10:30:00Z",
  "closedAt": null
}
```

### Assign Ticket to Agent
- **Method:** `PATCH`
- **URL:** `/api/tickets/{id}/assign`
- **Request:**
```json
{
  "agentId": "agent_202"
}
```
- **Response:**
```json
{
  "id": "ticket_789",
  "agentId": "agent_202",
  "status": "assigned",
  "updatedAt": "2023-01-02T10:30:00Z"
}
```

### Close Ticket
- **Method:** `PATCH`
- **URL:** `/api/tickets/{id}/close`
- **Request:**
```json
{
  "resolution": "Issue resolved by replacing power supply"
}
```
- **Response:**
```json
{
  "id": "ticket_789",
  "status": "closed",
  "closedAt": "2023-01-03T15:45:00Z",
  "updatedAt": "2023-01-03T15:45:00Z"
}
```

### Delete Ticket
- **Method:** `DELETE`
- **URL:** `/api/tickets/{id}`
- **Request:** No body required
- **Response:** `204 No Content`

## Comments

### Get Comments by Ticket ID
- **Method:** `GET`
- **URL:** `/api/tickets/{ticketId}/comments`
- **Request:** No body required
- **Response:**
```json
[
  {
    "id": "comment_111",
    "ticketId": "ticket_789",
    "userId": "user_101",
    "content": "I tried unplugging and plugging back in, but still no luck.",
    "createdAt": "2023-01-01T10:30:00Z",
    "updatedAt": "2023-01-01T10:30:00Z"
  }
]
```

### Get Comment by ID
- **Method:** `GET`
- **URL:** `/api/comments/{id}`
- **Request:** No body required
- **Response:**
```json
{
  "id": "comment_111",
  "ticketId": "ticket_789",
  "userId": "user_101",
  "content": "I tried unplugging and plugging back in, but still no luck.",
  "createdAt": "2023-01-01T10:30:00Z",
  "updatedAt": "2023-01-01T10:30:00Z"
}
```

### Create Comment
- **Method:** `POST`
- **URL:** `/api/tickets/{ticketId}/comments`
- **Request:**
```json
{
  "userId": "user_101",
  "content": "I tried unplugging and plugging back in, but still no luck."
}
```
- **Response:**
```json
{
  "id": "comment_111",
  "ticketId": "ticket_789",
  "userId": "user_101",
  "content": "I tried unplugging and plugging back in, but still no luck.",
  "createdAt": "2023-01-01T10:30:00Z",
  "updatedAt": "2023-01-01T10:30:00Z"
}
```

### Update Comment
- **Method:** `PUT`
- **URL:** `/api/comments/{id}`
- **Request:**
```json
{
  "content": "Updated: I tried unplugging and plugging back in, but still no luck."
}
```
- **Response:**
```json
{
  "id": "comment_111",
  "ticketId": "ticket_789",
  "userId": "user_101",
  "content": "Updated: I tried unplugging and plugging back in, but still no luck.",
  "createdAt": "2023-01-01T10:30:00Z",
  "updatedAt": "2023-01-01T11:00:00Z"
}
```

### Delete Comment
- **Method:** `DELETE`
- **URL:** `/api/comments/{id}`
- **Request:** No body required
- **Response:** `204 No Content`

## Documents

### Get All Documents
- **Method:** `GET`
- **URL:** `/api/documents`
- **Query Parameters:** `categoryId`, `subCategoryId`
- **Request:** No body required
- **Response:**
```json
[
  {
    "id": "doc_333",
    "tags": [
      {
        "key": "type",
        "value": "manual"
      }
    ],
    "categories": ["cat_123"],
    "subcategories": ["subcat_456"]
  }
]
```

### Get Document by ID
- **Method:** `GET`
- **URL:** `/api/documents/{id}`
- **Request:** No body required
- **Response:**
```json
{
  "id": "doc_333",
  "tags": [
    {
      "key": "type",
      "value": "manual"
    }
  ],
  "categories": ["cat_123"],
  "subcategories": ["subcat_456"]
}
```

### Create Document
- **Method:** `POST`
- **URL:** `/api/documents`
- **Request:**
```json
{
  "tags": [
    {
      "key": "type",
      "value": "manual"
    }
  ],
  "categories": ["cat_123"],
  "subcategories": ["subcat_456"]
}
```
- **Response:**
```json
{
  "id": "doc_333",
  "tags": [
    {
      "key": "type",
      "value": "manual"
    }
  ],
  "categories": ["cat_123"],
  "subcategories": ["subcat_456"]
}
```

### Update Document
- **Method:** `PUT`
- **URL:** `/api/documents/{id}`
- **Request:**
```json
{
  "tags": [
    {
      "key": "type",
      "value": "guide"
    }
  ],
  "categories": ["cat_123", "cat_124"],
  "subcategories": ["subcat_456"]
}
```
- **Response:**
```json
{
  "id": "doc_333",
  "tags": [
    {
      "key": "type",
      "value": "guide"
    }
  ],
  "categories": ["cat_123", "cat_124"],
  "subcategories": ["subcat_456"]
}
```

### Delete Document
- **Method:** `DELETE`
- **URL:** `/api/documents/{id}`
- **Request:** No body required
- **Response:** `204 No Content`

## Suggested Responses

### Get All Suggested Responses
- **Method:** `GET`
- **URL:** `/api/suggested-responses`
- **Request:** No body required
- **Response:**
```json
[
  {
    "id": "response_555",
    "response": "Have you tried turning it off and on again?",
    "documents": ["doc_333", "doc_334"]
  }
]
```

### Get Suggested Response by ID
- **Method:** `GET`
- **URL:** `/api/suggested-responses/{id}`
- **Request:** No body required
- **Response:**
```json
{
  "id": "response_555",
  "response": "Have you tried turning it off and on again?",
  "documents": ["doc_333", "doc_334"]
}
```

### Create Suggested Response
- **Method:** `POST`
- **URL:** `/api/suggested-responses`
- **Request:**
```json
{
  "response": "Have you tried turning it off and on again?",
  "documents": ["doc_333", "doc_334"]
}
```
- **Response:**
```json
{
  "id": "response_555",
  "response": "Have you tried turning it off and on again?",
  "documents": ["doc_333", "doc_334"]
}
```

### Update Suggested Response
- **Method:** `PUT`
- **URL:** `/api/suggested-responses/{id}`
- **Request:**
```json
{
  "response": "Please try restarting your device and let us know if the issue persists.",
  "documents": ["doc_333", "doc_334", "doc_335"]
}
```
- **Response:**
```json
{
  "id": "response_555",
  "response": "Please try restarting your device and let us know if the issue persists.",
  "documents": ["doc_333", "doc_334", "doc_335"]
}
```

### Delete Suggested Response
- **Method:** `DELETE`
- **URL:** `/api/suggested-responses/{id}`
- **Request:** No body required
- **Response:** `204 No Content`

## Additional Utility Endpoints

### Get Ticket Statistics
- **Method:** `GET`
- **URL:** `/api/tickets/stats`
- **Request:** No body required
- **Response:**
```json
{
  "total": 150,
  "open": 45,
  "in_progress": 30,
  "closed": 75,
  "by_priority": {
    "low": 20,
    "medium": 80,
    "high": 35,
    "critical": 15
  },
  "by_severity": {
    "low": 25,
    "medium": 70,
    "high": 40,
    "critical": 15
  }
}
```

### Search Tickets
- **Method:** `GET`
- **URL:** `/api/tickets/search`
- **Query Parameters:** `q` (search query), `status`, `priority`, `severity`, `categoryId`
- **Request:** No body required
- **Response:** Same as Get All Tickets

### Search Documents
- **Method:** `GET`
- **URL:** `/api/documents/search`
- **Query Parameters:** `q` (search query), `categoryId`, `subCategoryId`
- **Request:** No body required
- **Response:** Same as Get All Documents

## Error Responses

All endpoints may return the following error responses:

### 400 Bad Request
```json
{
  "error": "Bad Request",
  "message": "Invalid request data",
  "details": {
    "field": "categoryId",
    "issue": "Category ID is required"
  }
}
```

### 401 Unauthorized
```json
{
  "error": "Unauthorized",
  "message": "Authentication required"
}
```

### 403 Forbidden
```json
{
  "error": "Forbidden",
  "message": "Insufficient permissions"
}
```

### 404 Not Found
```json
{
  "error": "Not Found",
  "message": "Resource not found"
}
```

### 422 Unprocessable Entity
```json
{
  "error": "Unprocessable Entity",
  "message": "Validation failed",
  "details": [
    {
      "field": "title",
      "message": "Title is required"
    }
  ]
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred"
}
```

## Status Codes

- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `204 No Content` - Resource deleted successfully
- `400 Bad Request` - Invalid request data
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `422 Unprocessable Entity` - Validation failed
- `500 Internal Server Error` - Server error
