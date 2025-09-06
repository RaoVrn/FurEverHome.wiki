# 🔧 API Documentation

## Core Endpoints
| Method | Endpoint           | Description       | Auth |
|--------|--------------------|-------------------|------|
| POST   | /api/auth/register | Register a user   | ❌   |
| POST   | /api/auth/login    | Login a user      | ❌   |
| GET    | /api/pets          | List pets         | ❌   |
| POST   | /api/pets          | Create listing    | ✅   |
| GET    | /api/pets/:id      | View details      | ❌   |
| PUT    | /api/pets/:id      | Update listing    | ✅   |
| DELETE | /api/pets/:id      | Delete listing    | ✅   |

## Filters (GET /api/pets)
You can filter pets using query parameters.

### Available Filters
- **category:** dog, cat, bird, rabbit, other  
- **originType:** owned, stray  
- **urgency:** low, medium, high