# Data Models

## Task Object

{
  "id": 501,
  "title": "Fix login issue",
  "description": "Resolve the bug affecting user login",
  "status": "in_progress",
  "priority": "high",
  "project_id": 2001,
  "assignee_id": 102,
  "created_at": "2025-02-10T10:33:00Z",
  "due_date": "2025-02-15"
}

## Project Object

{
  "id": 2001,
  "name": "Website Redesign",
  "description": "Complete overhaul of frontend and backend",
  "owner_id": 12,
  "created_at": "2025-01-20T08:22:00Z"
}

## User Object

{
  "id": 102,
  "name": "Priya Shah",
  "email": "priya@example.com",
  "role": "manager"
}

## Comment Object

{
  "id": 801,
  "task_id": 501,
  "user_id": 102,
  "comment": "Investigating the issue",
  "created_at": "2025-02-10T12:45:00Z"
}

## Team Object

{
  "id": 77,
  "name": "Backend Team",
  "members": [101, 102, 105]
}
