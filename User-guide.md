
***
### use database _dbname_
starts a new instance of an in-memory database having _dbname_ as a name<br>
Example `use database example`

### save database
stores the in-memory database into a file in the application directory. The file name is that assigned to the current database instance.<br>
This command returns the hash of the file for integrity checking.

### delete database
deletes the file associated to the current database instance, that started with the `use database` command.

### open database _hash_
opens the file associated to the current database instance and load data into memory. Also, this command verifies file integrity.<br>
Example `open database 70c881d4a26984ddce795f6f71817c9cf4480e79 `

### put _key_ _attribute_ _value_ _entity_
stores a tuple composed of a _key_, an _attribute_, a _value_, and an _entity_.<br> It is worth noting that the _value_ is multi-value field.
Example<br>
`put A1, firstname, George, Person`<br>
`put A1, lastname, Lucas, Person`<br>
`put A2, name, Frank, Employee`<br>
`put A2, telephone, 2123456, Employee`<br>
`put A2, telephone, 987655, Employee`

### delete _key_ _attribute_ _value_ _entity_
deletes a tuple identified by the tuple composed of _key_,_attribute_, _value_, and _entity_ 

### update _key_ _attribute_ _oldvalue_ _newvalue_ _entity_
updates the tuple identified by the tuple composed of _key_,_attribute_, _oldvalue_, and _entity_ by replacing _oldvalue_ with _newvalue_

### get _key_ _attribute_ _entity_
given a _key_, an _attribute_, and an _entity_, return a value(s)

### get entities
returns the set of the entities

### get keys _entity_
given an _entity_, returns all the keys of that entity

### get attributes _entity_ _key_
given an _entity_ and a _key_, returns all the attributes for that key

