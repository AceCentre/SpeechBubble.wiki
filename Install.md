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

switch to the develop branch 


then from within the project root:

    npm install
    bower install
    grunt build


forever start /path_to_dist_directory/server/app.js
