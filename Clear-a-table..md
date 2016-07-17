*from http://tinydb.readthedocs.io/en/latest/api.html#tinydb.database.TinyDB.purge_table

``    purge_table(name)``
Purge a specific table from the database. CANNOT BE REVERSED!
Parameters:	name (str) – The name of the table.

``    purge_tables()``
Purge all tables from the database. CANNOT BE REVERSED!

on another note 
copy a table
``

     t=db.table("<table name>")  #read from a named table

     array=t.all()#an array of json objects that are magically searched by tinyDB  

     db.insert_multiple(array) #store it in the default table...
``

