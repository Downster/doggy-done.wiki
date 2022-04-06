# Database Diagram
![](https://i.imgur.com/0KOodKB.png)



# Tables

### User
* Id Primary key, INTEGER, not null
* Email, unique, STRING, not null
* display_name, STRING, not null, max length 30
* firstName, STRING, not null, max length 35
* lastName, STRING, not null, max length 35
* password, , STRING.BINARY, not null
* photo, STRING, not null


### Dog
* Id Primary key, INTEGER, not null
* owner_id Foreign Key, INTEGER, not null
* name STRING, not null, max length 35
* breed STRING, not null, max length 35
* photo STRING

### Task
* Id Primary key, INTEGER, not null
* owner_id Foreign Key, INTEGER, not null
* dog_id Foreign Key, INTEGER
* detail, STRING, not null
* notes, Text, not null
* priority, INTEGER, not null
* due_date, DATETIME
* completed, BOOLEAN, not null

### Lists
* Id Primary key, INTEGER, not null
* owner_id, Foreign Key, Integer, not null
* name, unique, STRING, not null, max length 35


### TaskList - Join table for Tasks and lists
* Id Primary key, INTEGER, not null
* task_id, Foreign Key, INTEGER, not null
* list_id, Foreign Key, INTEGER, not null

