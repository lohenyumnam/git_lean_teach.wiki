# User Management API Contract

## Base URL


## Authentication

### 1. Register a User
**`POST /auth/register`**  
Creates a new user account.

#### Request Body (JSON):
```json
{
  "name": "John Doe",
  "email": "johndoe@example.com",
  "password": "SecurePass123"
}
```

Response (201 Created):
```json
{
  "userId": "12345",
  "name": "John Doe",
  "email": "johndoe@example.com",
  "createdAt": "2025-03-18T12:00:00Z"
}