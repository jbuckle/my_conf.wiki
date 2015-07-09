## Setup 

To do this tutorial, we'll be using a [c9](https//c9.io) environment.  I made this decision because we're all already familiar with it and it has a minimal installation footprint on your local machine.  This saves us (again) from the significant hassle of configuring install environments on laptops that may be underpowered or largely for personal use.

To begin, sign into c9 and navigate to your dashboard.  From there, you should click the large 'new workspace' button and build a workspace with a name/description/access policy of your choosing **that uses the provided 'Rails' template**.  

Once you've hit the create button, c9 will build your workspace and eventually redirect you to it.  From here, we have to install appropriate versions of ruby and rails to use for the tutorial going forward.  Note that these versions are identical to those running on plattr and in production.  To accomplish this, execute the following commands on the command line: 

````
rvm install 2.0.0-p481
rvm --default use 2.0.0-p481
gem install rails -v 4.0.8 --no-ri --no-rdoc
````

The rvm commands handle installing the correct version of ruby and setting it to be the default used when no overriding directive in a .ruby-version or .rvmrc file is found<sup>1</sup>.  

<sup>1 - Potentially other dotfiles, too.  I'm not sure.</sup> 