1. Make sure you have curl installed on the RPi: <br>
`sudo apt-get install libcurl4-openssl-dev`
2. Run on RPi:
git clone https://github.com/nccgroup/thetick
```
cd thetick/src
cd src
make clean
make
cd ../bin
```
3. Now get server.py from the repository and run it on a Linux machine, from which you want to run the command server. If necessary you can adjust the port which you want to be used in server.py.
4. Run ticksvc (binary) as follows on the RPi: <br>
`./ticksvc ADDR PORT` // put in the IP address where ADDR stands and the port of the server where PORT stands, preconfigured port is 5555