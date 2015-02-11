#Install and Running


##Install: 
* ruby
* node 0.12 min

Install Git

    apt-get install git git-core


## Install the specifics

    npm install -g forever
    npm install -g grunt-cli
    npm install -g bower

    gem update --system
    gem install compass
    gem install sass

clone the repo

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
