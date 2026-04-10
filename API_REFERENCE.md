# ByteDance Seedance API Reference

## Overview
The ByteDance Seedance API provides a variety of endpoints for developers to integrate with the Seedance platform. This document outlines the available endpoints, their functionalities, and usage examples.

## Authentication
To access the Seedance API, you must provide a valid API token in the request header.

### Example Header
```
Authorization: Bearer YOUR_API_TOKEN
```

## Endpoints

### 1. Get User Profile
- **Endpoint:** `/api/v1/user/profile`
- **Method:** `GET`
- **Description:** Retrieves the profile information of the authenticated user.

#### Example Request
```
GET /api/v1/user/profile
```

#### Example Response
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "johndoe@example.com"
}
```

### 2. Update User Profile
- **Endpoint:** `/api/v1/user/profile`
- **Method:** `PUT`
- **Description:** Updates the profile information of the authenticated user.

#### Example Request
```
PUT /api/v1/user/profile
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

#### Example Response
```json
{
  "success": true,
  "message": "Profile updated successfully."
}
```

### 3. Get Dance Challenges
- **Endpoint:** `/api/v1/dance/challenges`
- **Method:** `GET`
- **Description:** Retrieves a list of current dance challenges available on the platform.

#### Example Request
```
GET /api/v1/dance/challenges
```

#### Example Response
```json
[
  {
    "id": 101,
    "title": "Challenge 1",
    "description": "Dance like a star!"
  },
  {
    "id": 102,
    "title": "Challenge 2",
    "description": "Show your moves!"
  }
]
```

## Error Handling
All responses include standard HTTP status codes.
- `200`: Success
- `400`: Bad Request
- `401`: Unauthorized
- `404`: Not Found
- `500`: Internal Server Error

## Rate Limiting
The API is rate-limited to prevent abuse. Each user can make up to 100 requests per hour.

## Conclusion
This documentation provides a high-level overview of the Seedance API. For detailed information on each endpoint, please refer to the API documentation on the official website.
