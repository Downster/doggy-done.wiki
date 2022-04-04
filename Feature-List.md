Welcome to the doggy-done wiki!

### Users
* users can sign up with their e-mail address (unique)
* users have a display name and can set a profile photo (do we need a unique username?)
* users can add dogs
* users can create tasks and lists and (optionally?) associate a dog
* users can look at tasks via individual tasks lists or through a global view ("inbox")

### Dogs
* dogs are associated with an owner
* dogs have a name, basic info such as breed, etc.
* owners (users) can upload a photo of their dog, because what is a dog website without photos of the dogs??
* dogs can be associated with tasks (e.g. Take Fluffertons to the vet)

### Tasks
* Tasks can be created on the main landing page ("inbox") or via the task list
* Tasks belong to a list (tasks with "no list" technically belong to inbox)
* Tasks have a due date
* Tasks can be completed or incomplete
* Tasks have a priority
* Tasks can be trashed 

### Lists
* Consist of one or more tasks (implementation via join table)
* Users can add tasks directly "to" lists from the UI
* Lists can be sorted by priority, task due date, ( bonus drag and drop?)

### Contacts
* Users can add/remove contacts
* Bonus: users can give Doggie Dos to their contacts (these would show up in inbox)