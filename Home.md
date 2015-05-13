##Getting started
These are the tools you need to install:
* Node.js (download and install from https://nodejs.org/)
* grunt (<code>npm install -g grunt-cli</code>, more info http://gruntjs.com/getting-started)
* bower (<code>npm install -g bower</code>, more info http://bower.io/#install-bower)
* ionic (<code>npm install -g cordova ionic</code>, more info http://ionicframework.com/getting-started/)

If you get an EACCES error during the npm install, NEVER run it with sudo, just give write permissions to that folder (on mac the command is <code>sudo chown -R $(whoami) /path/to/folder/</code>) then run again the npm install.

Then clone the HomeCooked repository and install the project dependencies:
<pre><code>git clone https://github.com/hmecookd/HomeCooked.git

cd /path/to/HomeCooked/
npm install
bower install</code></pre>

To run the client
<pre><code>cd /path/to/HomeCooked/
grunt serve</code></pre>

To clean and reinstall the dependencies run
<pre><code>cd /path/to/HomeCooked/
git clean -dxf
npm cache clean
npm install
bower cache clean
bower install</code></pre>