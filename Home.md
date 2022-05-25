# Material Server
<img src="https://github.com/CDeenen/MaterialServer/blob/master/img/Overview.jpg?raw=true" width="250" align="right">
Material Server is a companion app for the <a href="https://github.com/CDeenen/MaterialKeys">Material Keys</a>, <a href="https://github.com/CDeenen/MaterialDeck">Material Deck</a>, and <a href="https://github.com/cdeenen/materialplane">Material Plane</a> modules for <a href="https://foundryvtt.com/">Foundry VTT</a>.<br>
The app forms a bridge between Foundry and the connected hardware device (Novation Launchpad Mk3 for Material Keys, Stream Deck for Material Deck, and sensor for Material Plane). Because Foundry cannot natively support USB devices, or allows websocket servers to run in the client, this app is used to these modules.<br>
<br>
For Material Keys and Material Deck this module is a requirement, for Material Plane it is required in certain circumstances.<br>
<br>
Get the latest release <a href="https://github.com/CDeenen/MaterialServer/releases">here</a>.<br>
Please go to the main <a href="https://github.com/CDeenen/MaterialDeck">Material Deck</a>, <a href="https://github.com/CDeenen/MaterialKeys">Material Keys</a>, or <a href="https://github.com/cdeenen/materialplane">Material Plane</a> repositories for more information on the modules.<br>
<br>
Material Server has been tested on Windows 10, Ubuntu 22.04, MacOS Monterey (M1 chip).

<BR CLEAR="right" />

# Installation
The folling instructions are for Material Server v1.1.0 and up. Instructions for v1.0.2 can be found <a href="https://github.com/CDeenen/MaterialServer/wiki/v1.0.2-Instructions">here</a>.

### Windows
<ul>
  <li>Download the latest <a href="https://github.com/CDeenen/MaterialServer/releases/download/v1.1.0/materialserver-win32-x64.zip">release</a></li>
  <li>Extract the file</li>
  <li>Run 'materialserver.exe'</li>
  <li>If desired, you can move the complete Material Server folder to another location and/or create a shortcut to 'materialserver.exe'</li>
</ul>

### MacOS
<ul>
  <li>Download the latest release:
  <ul>
    <li><a href="https://github.com/CDeenen/MaterialServer/releases/download/v1.1.0/materialserver-macos-x64.zip">Intel</a></li>
    <li><a href="https://github.com/CDeenen/MaterialServer/releases/download/v1.1.0/materialserver-macos-arm64.zip">M1</a></li>
  </ul>
  <li>MacOS: Run 'materialserver'<br>
       You will probably get a message that it can't be opened because the developer cannot be verified. To solve this:
    <ul>
    <li>Click 'Cancel'</li>
    <li>Open 'System Preferences'</li>
    <li>Navigate to 'Security & Privacy</li>
    <li>Unlock the page using the lock in the lower left</li>
    <li>There should be a message: `"materialserver" was blocked from use because it is not from an identified developer', press 'Open Anyway' to the right of that message</li>
    <li>You might get another message to confirm that you want to open it: click 'Open'</li>
    </ul>
  </li>
  <li>If desired, you can move 'materialserver' to another location, such as the 'Applications' folder</li>
</ul>

### Linux

### Running/Building From the Source
If you want to make modifications, or you can't get the prebuild apps to work, you can try running or building the app from the source.<br>
Instructions on how to do so can be found <a href="https://github.com/CDeenen/MaterialServer/wiki/Running-and-Building-From-the-Source">here</a>.

# Configuration & Usage
The Material Server UI has multiple sections. Each can be opened and closed by clicking on the title of the section, indicated by the arrow to the left of the title.<br>
Instructions for configuring and using Material Server is split up across multiple pages, each covering their respective section within the app:
<ul>
<li><a href="https://github.com/CDeenen/MaterialServer/wiki/Status">Status</a></li>
<li><a href="https://github.com/CDeenen/MaterialServer/wiki/Material-Deck">Material Deck</a></li>
<li><a href="https://github.com/CDeenen/MaterialServer/wiki/Material-Keys">Material Keys</a></li>
<li><a href="https://github.com/CDeenen/MaterialServer/wiki/Material-Plane">Material Plane</a></li>
<li><a href="https://github.com/CDeenen/MaterialServer/wiki/Settings">Settings</a></li>
</ul>