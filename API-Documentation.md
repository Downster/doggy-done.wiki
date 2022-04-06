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

* GET /tasks/:id/notes 
> Displays the details for the task, allows the user to add a subtask, due date, field, and notes about the task(redirect)
* POST /notes/:id 
> Post changes to the task detail
* POST /notes/:id/edit 
> Edit notes for a task with a specific id
* POST /notes/:id/delete 
> Delete note by id


### List Routes:

* GET /lists 
> Displays all lists
* GET /lists/:id 
> Displays all the tasks within a specific list
* POST /lists 
> Post a newly added list
* POST /lists/:id/edit 
> Edit a specific list by id
* POST /lists/:id/delete 
> Delete a specific list by id




