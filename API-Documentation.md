### Task Routes:

* GET /tasks 
> Displays all to-dos
* POST /tasks 
> Add new task
* POST /tasks/:id/delete 
> Delete a specific task
* POST /tasks/:id/edit 
> Edit task by id


### Notes Routes:

* GET /tasks/:id/notes --displays the details for the task, allows the user to add a subtask, due date, field, and notes about the task(redirect)
* POST /notes/:id --post changes to the task detail
* POST /notes/:id/edit --edit notes for a task with a specific id
* POST /notes/:id/delete --delete note by id


### List Routes:

* GET /lists --displays all lists
* GET /lists/:id --displays all the tasks within a specific list
* POST /lists --post a newly added list
* POST /lists/:id/edit --editing a specific list by id
* POST /lists/:id/delete --deletes a specific list by id




