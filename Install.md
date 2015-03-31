
* [Locally](#locally)
* [AWS](#aws)
* [Heroku](#heroku)
* [Dokku (with Digital Ocean)](#dokku)

- - -

##Locally

###Install: 
* ruby
* node 0.12 min

Install Git

    apt-get install git git-core


### Install the specifics

    npm install -g forever
    npm install -g grunt-cli
    npm install -g bower

    gem update --system
    gem install compass


### Clone the repo

    git clone https://github.com/ACECentre/SpeechBubble.git

switch to the develop branch 

    git checkout develop

then from within the project root:

    cd SpeechBubble

and install the components of the project and build it:

    npm install
    bower install
    grunt build

To run temporarily:

    node server/app.js

To run 'forever':

    forever start /path_to_dist_directory/server/app.js

##AWS

The site is already configured for AWS - the .ebextensions directory contains the relevant code to host with an elastic beanstalk app. Its designed to act as a Auto-scaling app with NGINX. There are some configuration variables you will need to add. You can see a list of these at SpeechBubble/server/config/local.env.sample.js


##Heroku


###Install the specifics
    npm install -g forever
    npm install -g grunt-cli
    npm install -g bower

    gem update --system
    gem install compass

###Clone the repo

    git clone https://github.com/ACECentre/SpeechBubble.git

    cd SpeechBubble

    npm install -g yo
    npm install -g generator-angular-fullstack

### Build

     yo angular-fullstack:heroku

### Release 
     grunt buildcontrol:heroku


##Dokku

[Dokku](https://github.com/progrium/dokku) attempts to take some of the build and deploy steps that Heroku is so good at but on any VM. 

Install the VM (if digital ocean - select application and dokku)

###Locally:

     git clone https://github.com/ACECentre/SpeechBubble.git
     git remote add dokku dokku@_ip_address_here:_appname_
     git push dokku master

Now something about yo and gruntbuildcontrol (maybe using [this](https://github.com/DaftMonk/generator-angular-fullstack)) - just not sure how it gets to the server.. 

###On the server 

Add the environment variables:
e.g.

> dokku config:set _appname_ NODE_ENV=development MONGOLAB_URI='mongodb=//URI_HERE' SESSION_SECRET='speechbubble-secret' FACEBOOK_ID='app-id'  FACEBOOK_SECRET='secret' TWITTER_ID='app-id' TWITTER_SECRET='secret' GOOGLE_ID='app-id' GOOGLE_SECRET='secret' MAILCHIMP_API_KEY='api-key' MAILCHIMP_LIST_ID='list-id' MANDRILL_API_KEY='api-key' SUPPORT_EMAIL='someemail@domain.com'

