# Example Workflows

## Create → Assign → Complete a Task

1. Create a task  
2. Assign it to a user  
3. Update status to "completed"

## Get All Tasks in a Project

curl -X GET "https://api.taskflow.com/v1/projects/2001/tasks" \
-H "Authorization: Bearer YOUR_API_KEY"

## Filter Tasks by Priority

curl -X GET "https://api.taskflow.com/v1/tasks?priority=high" \
-H "Authorization: Bearer YOUR_API_KEY"
