

***

form http://tinydb.readthedocs.io/en/latest/usage.html#advanced-queries
# Custom test with parameters:
`def test_func(val, m, n):`
    `return m <= val <= n`
`db.search(User.age.test(test_func, 0, 21))`
`db.search(User.age.test(test_func, 21, 99))`
***
A searching library may be a help if you are looking for something deeper
***
https://pypi.python.org/pypi/Whoosh/