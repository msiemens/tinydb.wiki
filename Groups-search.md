from http://tinydb.readthedocs.io/en/latest/usage.html#advanced-queries
# Groups:

`    

      # User is member of at least one admin group
      db.search(User.groups._any_(Group.name == 'admin'))


     # User is only member of admin groups
     db.search(User.groups._all_(Group.name == 'admin'))`

how to add groups **_(broken link)_**