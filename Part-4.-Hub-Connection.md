If you're having trouble getting the Cactus Micro to connect to the hub here are some things to check:

1. **Make sure you are on the same WiFi network.** The Pi (or whatever else you're using to run the hub) _needs_ to be connected to WiFi in order for the Cactus Micro to talk to it. You can still connect the Pi via ethernet but it must also be connected to WiFi.

2. Make sure that the IP address you're using is correct (**hubIP** in the sketch). It must be the IP address that the Pi has from the WiFi network. You can find the Pi's IP address from the command line with ```$ hostname -I```

3. Make sure that the port you're telling the Cactus Micro to connect to is the same port the hub is serving on. The hub should print out **Node hub serving on port** and then the port number it's configured for. Use that port number (**port** in the sketch).

4. You can manually try connecting to the hub using AT commands like we did with the WiFi. Follow the [Connect to WiFi](Part-3.-Connect-to-WiFi) instructions, and, after Step 9, run ```AT+CIPMUX=1```. You should get the response ```OK```. Now try connecting to the hub with ```AT+CIPSTART="TCP","IP_ADDRESS",PORT```, replacing IP_ADDRESS with the hub's IP and PORT with the port number the hub is serving on. If the connection is successful, you will see ```OK Linked```.
If you get ```ERROR```, try closing the connection (```AT+CIPCLOSE```) and trying again.

I mentioned this for WiFi debugging, but there is a fantastic PDF on AT commands with the ESP8266 in particular [here](http://rancidbacon.com/files/kiwicon8/ESP8266_WiFi_Module_Quick_Start_Guide_v_1.0.4.pdf). Don't pay attention to anything before page 5.

[<< Part 4: WiFi Connection](Part-4.-WiFi-Connection)