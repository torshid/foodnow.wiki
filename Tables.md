## This wiki is a listing of the tables the database has.

### users
* **id** _SERIAL_ identifier
* **name** _VARCHAR_ full name
* **mail** _VARCHAR, UNIQUE_ email address
* **password** _VARCHAR_ hashed password

### restos
* **id** _SERIAL_ identifier
* **name** _VARCHAR_ name
* **pseudo** _VARCHAR, UNIQUE_ @name
* **mail** _VARCHAR_ contact email address
* **phone** _VARCHAR_ contact phone number
* **accessible** _BOOLEAN_ page accessible by everyone
* **warnmsg** _VARCHAR_ warning message if page not accessible

### menus
* **id** _SERIAL_ identifier
* **restoid** _INTEGER_ belonging restaurant
* **name** _VARCHAR_ name
* **disposition** _SMALLINT_ order of appearence
* **visible** _BOOLEAN_ accessible by everyone

### employees
* **id** _SERIAL_ identifier
* **restoid** _INTEGER_ employer
* **userid** _INTEGER_ employee
* **role** _SMALLINT_ hierarchy

### followers
* **follower** _INTEGER_ FOREIGN KEY references users(id)
* **followed** _INTEGER_ FOREIGN KEY references users(id)

### restolikes
* **userId** _INTEGER_ FOREIGN KEY references users(id)
* **restoId** _INTEGER_ FOREIGN KEY references restos(id)