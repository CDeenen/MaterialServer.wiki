<img src="https://github.com/CDeenen/MaterialServer/blob/master/img/MaterialPlane.jpg?raw=true" align="right">
The 'Material Plane' section gives an overview of the current status of Material Plane related things.<br>
<br>
Material Server can be used to help connect the Material Plane sensor to Foundry.<br>
It is not always required to use Material Server. It is only required in the following situations:<br>
<ul>
<li>The Foundry server is secured (using SSL/https)</li>
<li>You want to connect to the sensor through the USB cable</li>
</ul>

At the top, you can find a status indicator for 'Material Plane' and the 'Material Plane Sensor'.<br>
If Material Server is connected to a Foundry client that has Material Plane running and configured to use Material Server, 'Material Plane Connected' will show a green tick mark.<br>
If Material Server is connected to the sensor, 'Material Plane Sensor Connected' will show a green tick mark.<br>

### Configuring Material Plane to use Material Server
It is required to configure Material Plane to connect to Material Sensor instead of directly to the sensor. In the module settings, you have to tick 'Use Material Server', and you need to fill in the correct 'Material Server IP Address'.<br>
If connecting to the sensor through WiFi, no further configuration is required. If connecting through USB, see below.

### Connecting Through USB
You need to configure the sensor to enable communication through the USB port. There are 2 ways to do this:<br>
<br>
<b>Webserver</b><br>
<ol>
<li>Connect to the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-webserver">sensor's webserver</a>. By default this is <a href="http://materialsensor.local">http://materialsensor.local</a></li>
<li>In the 'Status' tab, tick 'Serial Output'</li>
</ol>

<b>Serial Terminal</b><br>
<ol>
<li>Open a serial terminal, for example the one built into the <a href="https://www.arduino.cc/">Arduino</a> application, or <a href="https://sourceforge.net/projects/y-a-terminal/">YAT</a>, and connect to the sensor</li>
<li>Set the terminal to a 250000 baud rate, the termination characters to NL&CR</li>
<li>Send 'GET STATUS' to ensure the communication channel is open
<ul><li>It should respond with a lot of data containing the status of the sensor</li></ul></li>
<li>Send 'SET SERIALOUT TRUE' to enable the serial output
<ul><li>It should respond with 'Serial Output set to: Enabled', followed with a 'ping' message every half second</li></ul></li>
</ol>

<b>Configuring Material Server to use USB</b>
<ol>
<li>Make sure you close the serial terminal session used above</li>
<li>Select the correct COM port at 'USB COM Port'. 
<ul><li>If it isn't shown, press the refresh button on the right</li>
<li>If you're unsure about which COM port is the correct one, disconnect the sensor and press the refresh button. Take note of the COM ports in the dropdown menu. Then connect the sensor and press refresh again. Select the port that has just appeared.</li></ul></li>
<li>Tick 'Enable USB'
<ul><li>This will restart Material Server, after which it will automatically connect to the sensor</li></ul></li>
</ol>