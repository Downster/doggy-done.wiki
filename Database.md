#Tables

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
* photo STRING, not null

### Task
* Id Primary key, INTEGER, not null
* owner_id Foreign Key, INTEGER, not null
* dog_id Foreign Key, INTEGER, not null
* detail, STRING, not null
* notes, STRING, not null
