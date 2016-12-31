## This wiki is about the architecture of the project.

### Config module
The config module is a configuration file, which defines database credentials, and many other parameters such as the min and max length of a user's email address.

### Jinja module
The jinja module regroups python methods callable by templates. The _checkSessions_ method is called in the beginning of each layout to manage the user state (if connected or not, by the use of cookies and sessions). Another necessary method is _isLogged_ to check whether the the current user is logged in.

### Common module
The common module regroups methods which are often used by entities to avoid redundancy. Some examples are _md5_, _validPhone_, _redirectLogin_. The method to be used for creating a new connection to the database is _db_. There are also important methods to make queries easily such as _selectone_, _insert_ or _delete_.
These functions basically convert a given dictionary to an SQL query, execute it, and returns desired results:
```python
selectone('users', { 'id' : 1 }) # SELECT * FROM users WHERE id = 1
insert('employees', { 'restoid' : 5, 'userid' : 8, 'role' : 1 }) # INSERT INTO employees (restoid, userid, role) VALUES (5, 8, 1)
```

### Entities
Entities are distinct parts of the project, an entity depends on other entities minimally.
* They must be in the folder _/entities_ of the project.
* They are automatically loaded to the server.
* Each entity should have a main variable called **page** of type _Blueprint_.
* An entity can have a method called **reset**. All the reset methods are called when the website should be reset. A reset can be anything, but in general, it drops and recreates the tables the entity works on.
* An entity can have its own css and js files beside the main ones (called _style.css_ and _common.js_), which should be in the _/static/(styles|scripts)_ folder and have the names **[_entity_].css** and **[_entity_].js**.

Example of a basic entity accessible with the links _/example_ and _/hello_:
```python
from flask import render_template
from common import *

import datetime

page = Blueprint(__name__)

@page.route('/example')
def main():
    now = datetime.datetime.now()
    return render_template('example.html', current_time = now.ctime())

@page.route('/hello')
def main():
    return 'hello'

def reset():
    with db() as connection:
        with connection.cursor() as cursor:
            try:
                cursor.execute("""DROP TABLE IF EXISTS examples""")
                cursor.execute("""CREATE TABLE examples (id SERIAL, example VARCHAR UNIQUE)""")
            except dbapi2.Error:
                connection.rollback()
            else:
                connection.commit()
    return
```

### Tables
Tables is a folder which contains modules dealing with database operations. These must be imported to entities when needed. For example, the module _users_ (referring to the table of the same name) have methods for creating a new user, loading a user from credentials (mail, password) or by id.