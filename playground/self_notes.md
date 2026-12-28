### How to setup 


#### The UV commands --  


```bash 

uv sync   #install the uv dependicies 

source .venv/bin/activate    #start the env 


```

#### To run the test 

```bash

(tinydb) abhi@Abhisheks-Mac-mini tinydb % pwd
/Users/abhi/Github/tinydb
(tinydb) abhi@Abhisheks-Mac-mini tinydb %

#run here 

pytest  

```


### Structure and files --- 

tests (folder) - has the test files 


tinydb (folder) - has the tinydb files

- the main database.py create the TinnyDB class , uses the json from python and made in storages file

storage.py ( file ) -> 
- this create the JSONStorage, that stores the data and create file  , a touch function to create the json file and other class to do operations


middlewares.py ( file ) -> 
- this creates the middleware layer write the data to the cache and write the data to the db for faster access


operations.py ( file ) -> 
- the file is for adding the operations, use the MutableMapping to create the data and add changing operations

utils.py (file) -> 
- the file is has FrozenDict and LRUCache 

queries.py ( file ) ->
- the file is 


table.py (file) ->
- the file is used for - 








### Links --- 

- https://docs.python.org/3/library/json.html



