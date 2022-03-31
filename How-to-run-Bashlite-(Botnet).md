1. Get client.c and server.c from [https://github.com/hammerzeit/BASHLITE](https://github.com/hammerzeit/BASHLITE) <br>
2. Adjust client.c so it has the server's IP and port (port variable found in initConnection by default 6667)
3. Put client.c on the RPi and put server.c is on the machine acting as the command server.
4. Navigate to the directory in which server.c is on the command server, and build server.c using: <br>
`gcc -pthread -o server server.c`
5. Before building client.c adjust line 1879 to: <br>	
return "UNKN";
6. Navigate to the directory in which client.c is on the RPi and build client.c using: <br>
`gcc -o client client.c`
7. Run server as follows: <br>
`./server [port] [threads]` replace [port] with the port specified in client.c and replace [threads] with the amount of threads you want running
8. Run client as follows: <br> 
`./client `
9. Now you should get a notification on the command server that a connection has been established. Every minute now a command to print "Pong" will be sent to all active bots.