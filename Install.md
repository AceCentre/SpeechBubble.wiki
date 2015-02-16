#Install and Running

* [Locally](#-locally)
* [Heroku](#-heroku)
* [Dokku (with Digital Ocean)](#-dokku)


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

Install the VM (if digital ocean - select application and dokku)

>> git clone https://github.com/ACECentre/SpeechBubble.git
>> git remote add dokku dokku@_ip_address_here:_appname_
>> git push dokku master

Now something about yo and gruntbuildcontrol (maybe using [this](https://github.com/DaftMonk/generator-angular-fullstack)) - just not sure how it gets to the server.. 

