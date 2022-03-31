1. Make sure you have curl installed on the RPi: <br>
`sudo apt-get install libcurl4-openssl-dev`
2. The Tick is only compatible with python2 and a Linux machine. So make sure you have access to a Linux machine which has python2 installed. <br>
3. Since pip does no longer support python2 it is not easily possible to install pip for python2 any longer. But we can install pip for python2 by running the following commands: <br>
If curl is not installed run the following command first:<br>
`sudo apt-get install curl`
```
sudo apt update
curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py
sudo python2 get-pip.py
```
4. Now you should have a working version of pip2. Install the following dependencies on the Linux machine that will be used as the CnC server:
```
pip2 install colorama
pip2 install argparse-color-formatter
pip2 install texttable
```
5. Run on RPi: <br>
git clone https://github.com/nccgroup/thetick
```
cd thetick/src
cd src
make clean
make
cd ../bin
```
6. Now get server.py from the repository and run it on a Linux machine, from which you want to run the command server. If necessary you can adjust the port which you want to be used in server.py. <br>
7. Run ticksvc (binary) as follows on the RPi: <br>
`./ticksvc ADDR PORT` // put in the IP address where ADDR stands and the port of the server where PORT stands, preconfigured port is 5555