# Tasks Endpoints

## Get All Tasks
GET /tasks

Optional filters:
- status
- priority
- assignee_id
- project_id

## Get Task by ID
GET /tasks/{id}

## Create Task
POST /tasks

Required fields:
- title
- project_id

## Update Task
PATCH /tasks/{id}

## Delete Task
DELETE /tasks/{id}
