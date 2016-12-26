12/25/16

I'm going to use this sort of as a blog to keep track of everything I'm doing. Last night I got this app sort of off the ground. This included getting an intro to relational database design from this tutorial: https://www.ntu.edu.sg/home/ehchua/programming/sql/relational_database_design.html. For my overall design, I've decided to have three models: Users, Comps, and Seeks. Users will have many seeks, and comps will have many seeks, and each seek will be one user looking for one partner in one style, level, and role, for one comp.

Today I incorporated Google authentication using this tutorial: https://richonrails.com/articles/google-authentication-in-ruby-on-rails. I'm going to need to start digging into the real logic of creating "seeks" and finding partners soon, but I think in the meantime I have a few more views and index pages I need to set up.

I'm definitely going to do the backend and rails stuff first. If someone else would like to come do the frontend, be my guest =] Otherwise, I'll make it pretty once the backend is up and running.


12/25/16...later that night

So...apparently when you're changing your database...you really need to restart the server...

...four...hours...wasted...

and now my database is a bit messed up =[


12/25/16...even later

I've learned that the issue with my database being a bit messed up is that my browser was holding a cookie which kept me logged in, but in the meantime I deleted the database and recreated it so my app had no idea *who* the person was who was supposedly logged in. That's neat.

Current problems: I'm very confused with git and how some things seem to come along with branching and checkouts but the db doesn't seem to be included with that. I looked briefly for my .gitignore to see if the db is in that, but I couldn't find it and I moved on quickly. Definitely too tired to continue coding; I'll follow up with this in the morning.

Things I learned about today:
-Relational database design
-Setting up google auth
-Database migrations

Todo tomorrow: 
-Seed with some comps
-Write indexing of seeks in comps page