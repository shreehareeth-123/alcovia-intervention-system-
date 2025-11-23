SQL Database schema
lua
id (PK)
name
status  -- Normal | Locked | Remedial
current_task

scss
id (PK)
student_id (FK)
quiz_score
focus_minutes
created_at

lua
id (PK)
student_id (FK)
task
status  -- Assigned | Complete

Backend API points
JSON
{
  "student_id": "123",
  "quiz_score": 4,
  "focus_minutes": 30
}
JSON
{
  "student_id": "123",
  "task": "Read Chapter 4"
}

Frontend (Focus Mode App)
Normal State

Start Focus Timer

Daily Quiz Input

Locked State

Message displayed:

“Analysis in progress. Waiting for Mentor…”

Remedial State

Shows remedial task

Button: Mark Complete

n8n Mentor Workflow

Workflow steps:

Webhook Trigger (from Backend)

Extract student data

Send Email / Slack message to mentor

Wait for approval (WAIT node)

HTTP Request → /assign-intervention

Sends task back to backend to unlock student

n8n JSON is included in:

/n8n_workflow/workflow.json

If no mentor action within 12 hours:
  → Auto-unlock student
  → Auto-assign default task (e.g., “Repeat Quiz”)
  → Send escalation email to Head Mentor
  
