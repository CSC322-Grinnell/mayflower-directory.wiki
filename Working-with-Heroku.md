You can view the logs with `heroku logs` or by using the Web interface.  (They are hidden in the upper right hand corner.)

Some database commands

* `heroku pg:psql` connects to the database
* `select email from users;` lists the email of all the users
* `delete from users where email like '%grinnell.edu'` deletes all of the users with a Grinnell email address
* `delete from users where NOT(email like '%admin%');` deletes all of the admin users