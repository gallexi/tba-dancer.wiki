Day 4 of working!

At this point I've added fields for the user to have a bio, a contact email, and a height, and set it up so that users can edit their profile. I've learned a bit about forms, and but the biggest news is what I've learned about migrations!

Apparently, you can't edit your database tables by just editing original migrations. This was the main problem with all of my grief the other night; there is a correct way to edit database tables, I wasn't doing it, and I had no idea how far off I was. Instead of editing original migration files, you have to create new migrations, using commands like add_column, which will add columns to tables in your database. This tutorial was good for that: http://guides.rubyonrails.org/active_record_migrations.html.

My back-end is pretty much all set up now. In the future, I would like to add capability for users to upload their own profile pictures, but I'll save that venture for later. I also need to add the ability for users to close their open partner searches when they've found a partner.

Next up: Front-end! 