1. If git is not installed on the RPi4 run: <br>
`apt-get install git`
2. Run on RPi4: <br>
`git clone https://github.com/Error996/bdvl`
3. Change directory on RPi4: <br>
`cd bdvl/`
4. Congigure setup.py as desired. If you do not want to use nano, you can use MobaXTerm's inbuilt editor. <br>
5. Run on RPi4: <br>
`sh etc/depinstall.sh && make`
If an error occurs here, it can be ignored if it is the following one: make: [kit] Error 1 (ignored)
6. Now to finish the installation run: <br>
`etc/auto.sh build/username.b64` username should be the username that you defined in setup.py, by default it's "super"


