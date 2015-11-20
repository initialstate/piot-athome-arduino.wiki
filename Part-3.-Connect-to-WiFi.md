<p align="center"><img src="https://pixabay.com/static/uploads/photo/2013/07/13/11/34/wifi-158401_640.png" width="400"></p>

Checking if you can actually connect to WiFi before introducing a bunch of other tasks for the Cactus Micro to do is always a good idea. It'll also help you troubleshoot down the line since you'll know it's not the internet connection.

We can communicate directly with the WiFi chip through [AT commands](https://room-15.github.io/blog/2015/03/26/esp8266-at-command-reference/) if we pull Pin 13 on the Cactus Micro high. The [CMNetworkTest.ino](https://github.com/InitialState/piot-athome-arduino/blob/master/CMNetworkTest.ino) sketch in this repository pulls the pin high and allows us to input commands to the WiFi chip and then read the output of those commands.

To make sure that you can connect to an internet network:

1. Run the [CMNetworkTest.ino](https://github.com/InitialState/piot-athome-arduino/blob/master/CMNetworkTest.ino) sketch (make sure that your Cactus Micro is plugged in and you're connected to the right Port in the IDE)

2. Open the Serial Monitor

3. At the bottom of the window, to the left of the Baud Rate (should be 9600), you will see a dropdown that is probably set to “Newline”. Change this to “Both NL & CR” - this lets us actually input commands instead of just reading outputs

4. Check that AT commands can be run by entering ```AT``` (the box where you type commands is at the top of the Serial Monitor). You should get the response ```OK```

5. Make sure that the reset command works with ```AT+RST```. There will be a bit of output and then you should see ```ready```

6. Enable the chip to act as an "Access Point" and a "Station" (just use 1 if you want it to just be a "Station"): ```AT+CWMODE=3```. You should get the response ```OK```

7. List surrounding WiFi networks: ```AT+CWLAP```. Make sure that the one you want to connect to is listed (sometimes the Serial Monitor loses characters when reading the WiFi module's output, so just look for something that seems to have most of the same letters as your network) 

8. Connect to your WiFi network (it should be the same one your hub is running on) using ```AT+CWJAP="SSID","password"```. You should get the response ```OK```

9. Check to see if you've gotten an IP address: ```AT+CIFSR```

The most important of these steps is the ```AT+CWJAP``` command. If you can't connect to your WiFi network and you're sure that the SSID and password are correct, wait a few seconds and then try running the command again. If it still doesn't work, unplug and replug the Cactus Micro and go through these steps again.

Now that we're connected to the internet, let's get connected to the hub!

[<< Part 3: Connecting to the Hub](Part-3.-Connecting-to-the-Hub) - [Part 3: Send Test Data >>](Part-3.-Send-Test-Data)