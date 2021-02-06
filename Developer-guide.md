### public Engine(String dbName)
Constructor.<br>
Input: _dbname_ name of the new database instance 

### public ArrayList getAttributes(String entity, String key)
Input: entity name and key<br>
Output: an array list including the attributes of that entity and that key

### public ArrayList getKeys(String entity)
Input: entity name<br>
Output: an array list including the keys of that entity

### public ArrayList getEntities()
Output: an array list including all the entities of the database

### public void put(String key, String attribute,String value, String entity)
Input: a key, an attribute, a value, and an entity<br>
Stores a tuple into the database 

### public void del(String key, String attribute,String value, String entity)
Input: a key, an attribute, a value, and an entity<br>
Deletes the corresponding tuple from the database

### public void upd(String key, String attribute,String oldvalue, String newvalue,String entity)
Input: a key, an attribute, the old value, the new value, and an entity<br>
Replaces the old value with the new one in the corresponding tuple

### public ArrayList get(String key, String attribute, String entity)
Input: a key, an attribute, a value, and an entity<br>
Output: the set of values for that key, that attribute, and that entity 

### public String save()
Saves the in-memory database into a file

### public boolean open(String lastHash)
Input: a hash string<br>
Opens the file and verifies integrity by hash and then, if true, loads data into memory.

### public void reset()
Deletes the in-memory database and the associated file

