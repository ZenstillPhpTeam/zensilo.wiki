Add below line in your controller where you need to send notification

**$this->sendNotification($from, $to, $type, $project_id = 0, $task_id = 0, $notes);**

**$type** based we differed content so should follow the notification name as below:

leave_request_new - _New Leave request to your lead_

leave_request_accepted - _Leave request accepted_

leave_request_declined - _Leave request declined_


time_sheet_new, time_sheet_accepted, time_sheet_declined


expense_new, expense_accepted, expense_declined


new_project, new_task, project_status, task_status, project_completed, task_completed



## For any other custom notification

**type** should be custom and add a notes for that. It will shown to end user


