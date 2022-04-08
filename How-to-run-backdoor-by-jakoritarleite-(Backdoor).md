1. Get client.py and server.py from [https://github.com/jakoritarleite/backdoor](https://github.com/jakoritarleite/backdoor) <br>
2. In both client.py and server.py set the IP address of the machine with which you will be controlling the RPi and also set the port you want to use. <br>
3. Run server.py on the controlling machine.
4. If your current python version on the RPi is below 3.6, make sure to adjust line 59 to the following line (can be done using sudo nano): <br>
```s.send(str.encode("Welcome Dad \nI\`m " + str(Client.get_ip())+"\n\n"))```
5. Run client.py on the RPi4
6. You should now see a message on the controlling machine telling you, that someone connected. If you now write shell into the console, you will be able to use the RPi's shell.