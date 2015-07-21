## Prerequisite Setup 

To do this tutorial, we'll be using a [c9](https//c9.io) environment.  I made this decision because we're all already familiar with it and it has a minimal installation footprint on your local machine.  This saves us (again) from the significant hassle of configuring install environments on laptops that may be underpowered or largely for personal use.

To begin, sign into c9 and navigate to your dashboard.  From there, you should click the large 'new workspace' button and build a workspace with a name/description/access policy of your choosing **that uses the provided 'Rails' template**.  

Once you've hit the create button, c9 will build your workspace and eventually redirect you to it.  From here, we install the version of Ruby that tapas_rails currently uses, set it as our default, and clone down the project we'll be working in for the rest of the tutorial.   

Note that I'll need to invite you to the sample_hydra_app on bitbucket for this to work. 

````
rvm install 2.0.0-p481
rvm --default use 2.0.0-p481
git clone https://jbuckle_@bitbucket.org/jbuckle_/sample_hydra_app.git
cd sample_hydra_app
bundle install
rake db:migrate
````