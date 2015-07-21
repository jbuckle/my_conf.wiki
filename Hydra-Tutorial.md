## Installation 

For this tutorial we'll be using a Vagrant managed VM bundled with the sample application we'll be working on.  While I initially intended to use a [Cloud 9](http://c9.io) environment, it turns out running both a Jetty servlet with Fedora/Solr installed and a rails server requires more than 512 MB of memory.  

To begin, ensure that you are using Vagrant version 1.7.2 and VirtualBox 4.3.28 on your local machine.  Once these dependencies are in place, run the following commands in a directory of your choosing to clone down the project, start the VM, and ssh in.

````sh
$ git clone https://#{YOUR_BITBUCKET_USERNAME}@bitbucket.org/jbuckle_/sample_hydra_app.git
$ cd sample_hydra_app 
$ vagrant up 
$ vagrant ssh
````

Note that all commands from hereon out assume that you are ssh'd into your VM unless explicitly stated otherwise. 

Before proceeding, we have to install the correct version of Ruby and perform some Rails-but-not-Hydra specific installation steps.  These are listed below: 

````sh
~ $ rbenv install 2.0.0-p481 
~ $ cd /vagrant 
/vagrant $ gem install bundler --no-ri --no-rdoc
/vagrant $ bundle install --without production
/vagrant $ rake db:schema:load
/vagrant $ rake test
````

If everything worked, your test suite should pass.  There are two things that shouldn't seem familiar in the command block above.  The first is the use of ````rbenv install````.  [Rbenv](https://github.com/sstephenson/rbenv) is a tool for switching between ruby versions on a system.  We are using rbenv here because it is what was already installed on the base box I found.  The second interesting thing is the ````rake db:schema:load```` command.  Unlike ````rake db:migrate````, which alters the database by executing every pending migration in chronological order, the schema load command reads from Rails.root/db/schema.rb to generate the database in one pass.  Because migrations are slow and flaky when run in large numbers, it is recommended that you get in the habit of using db:schema:load when creating a fresh database for an existing application.  



