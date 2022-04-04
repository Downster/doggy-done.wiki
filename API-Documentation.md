This is a single page application

Task Routes:

get /tasks: displays all to-dos
post /tasks: add new task
delete /tasks/:id: delete a specific task
put /tasks/:id: edit task by id
******************************************************************************************************************************************************
Notes Routes:

get /tasks/:id/notes: displays the details for the task, allows the user to add a subtask, due date, field, and notes about the task(redirect)
post /notes/:id: posting changes to the task detail
post /notes/:id/edit: edit notes for a task with a specific id
post /notes/:id/delete: delete note by id
*****************************************************************************************************************************************************
List Routes:

get /lists: displays all lists
get /lists/:id: displays all the tasks within a specific list
post /lists: post a newly added list
post /lists/:id/edit: editing a specific list by id
post /lists/:id/delete: deletes a specific list by id




