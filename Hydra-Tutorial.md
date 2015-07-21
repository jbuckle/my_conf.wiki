## Installation 

To do this tutorial, we'll be using a [c9](https//c9.io) environment.  I made this decision because we're all already familiar with it and it has a minimal installation footprint on your local machine.  This saves us (again) from the hassle of configuring install environments on laptops that may be underpowered or largely for personal use.

To begin, sign into c9 and navigate to your dashboard.  From there, you should click the large 'new workspace' button and build a workspace with a name/description/access policy of your choosing **that uses the provided 'Rails' template**.  

Once you've hit the create button, c9 will build your workspace and eventually redirect you to it.  From here, we install the version of Ruby that tapas_rails currently uses, set it as our default, and clone down the project we'll be working in for the rest of the tutorial.   

Note that I'll need to invite you to the sample_hydra_app on bitbucket for this to work, so remind me to do this if I don't.

````
rvm install 2.0.0-p481
rvm --default use 2.0.0-p481
git clone https://jbuckle_@bitbucket.org/jbuckle_/sample_hydra_app.git
cd sample_hydra_app
bundle install
rake db:schema:load
````

These steps install the correct version of ruby, clone down our project, install its dependencies, and setup the database.  Note two interesting things about this: 

1. Instead of generating our development database by running ````rake db:migrate````, we use ````rake db:schema:load````.  This builds the database by examining db/schema.rb instead of running all defined migrations in order.  For projects with a large number of migrations, attempting to build a database from scratch with rake db:migrate is both slow and error prone, so while it would probably be fine to do in this case it's good to get in the habit of using db:schema:load when doing a new build.  
2. No test database setup.  In older versions of Rails you would run ````rake db:test:prepare```` to instantiate your test db but now Rails automatically handles creating it and updating it when pending schema migrations are detected.

## Local Fedora/Solr setup 

Now that our application is good to go, we need to install local Fedora and Solr instances to develop against.  Fortunately Hydra makes this very easy.  To begin, run the following command: 

````
rails g hydra:jetty
rake jetty:config
````

