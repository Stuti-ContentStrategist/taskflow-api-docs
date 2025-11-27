# TaskFlow API Documentation

TaskFlow is a project and task management API designed for SaaS platforms. 
It enables developers to build workflows for task creation, assignment, user 
management, team collaboration, comments, and analytics.

This documentation covers authentication, endpoints, data models, example workflows, 
and system behavior.

## Base URL

https://api.taskflow.com/v1

## Authentication

All requests require an API key:

Authorization: Bearer YOUR_API_KEY

See authentication.md for full details.

## Available Resources

- Tasks
- Projects
- Users
- Teams
- Comments
- Analytics

Refer to the /endpoints directory for full API references.

## Quick Start Example

curl -X GET "https://api.taskflow.com/v1/tasks" \
-H "Authorization: Bearer YOUR_API_KEY"
