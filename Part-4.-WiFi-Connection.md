If one of the steps in the [Connect to WiFi](Part-3.-Connect-to-WiFi) section (where you enter AT commands) didn't work for you, try running the same command again. I've had a command not work, then 2 seconds later I tried again and it did.

Also check to make sure that:

1. Your WiFi SSID and password are correct

2. You ran ```AT+CWMODE=3``` (or ```AT+CWMODE=1```). Try resetting (```AT+RST```) after you do this.

3. If you think it might be an error with previously entered network details, you can clear them with this: ```AT+CWJAP="",""```

4. If you get an ```ERROR``` response when you run ```AT+CWLAP``` try unplugging and reconnecting the Cactus Micro.

5. If nothing seems to work but you're still seeing networks listed when you run ```AT+CWLAP``` it might be your network. Make sure that it's set to WPA/WPA2.

There is a fantastic PDF on these commands with the ESP8266 in particular [here](http://rancidbacon.com/files/kiwicon8/ESP8266_WiFi_Module_Quick_Start_Guide_v_1.0.4.pdf). Don't pay attention to anything before page 5.

[<< Part 4: Troubleshooting the Connection](Part-4.-Troubleshooting-the-Connection) - [Part 4: Hub Connection >>](Part-4.-Hub-Connection)