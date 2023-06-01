Below you can find instructions on how to run or build Material Server from the source.<br>
These instructions might be incomplete, depending on the specifics of your machine. If you've found the instructions to be lacking, please let me know so I can update them.

## Prerequisites
### Windows
<ul>
<li>node.js</li>
<li>Python v3</li>
<li>Microsoft Visual C++</li>
</ul>

### MacOS
<ul>
<li>node.js</li>
<li>Python v3</li>
<li>Xcode or Command Line Tools</li>
</ul>

### Linux
<ul>
<li>node.js</li>
<li>Python v3</li>
<li>A C++ compiler</li>
<li>Installed and configured ALSA</li>
<li>The libasound2-dev and build-essential packages</li>
</ul>

## Running Material Server
<ol>
<li><a href="https://github.com/CDeenen/MaterialServer/archive/refs/tags/v1.1.0.zip">Download</a> and unarchive the source code</li>
<li>Open a terminal window and navigate to the Material Server folder</li>
<li>Run 'npm update' and then 'npm install' to update existing dependencies and install new dependencies</li>
<li>Run 'npm start' to start the app</li>
</ol>

## Building Material Server
<ol>
<li>Make sure the app runs using the instructions above</li>
<li>Run 'npm run make' to build the app</li>
<li>The app should be built in '/out/materialserver-[platform]'</li>
</ol>