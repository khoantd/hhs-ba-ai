# Data Model

## Entity Relationship Diagram
```
[Entity A] ──1:N──► [Entity B] ──M:N──► [Entity C]
```

## Entities

### [EntityName]
| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| id | UUID | Yes | auto | Unique identifier |
| created_at | DateTime | Yes | now() | Creation timestamp |
| updated_at | DateTime | Yes | now() | Last modification |

## Database Conventions
- Table names: snake_case, plural
- Column names: snake_case
- Primary keys: UUID v4
- Timestamps: Always include created_at and updated_at
- Soft delete: Use deleted_at column
