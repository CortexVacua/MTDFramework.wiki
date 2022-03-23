1. Run on RPi4: <br>
`apt-get install python3-venv`
2. Create directory /opt/MTDFramework/ by running: <br>
`mkdir /opt/MTDFramework`
3. Move **MTDDeployerServer.py**, **config.json** and **config-schema.json** to **/opt/MTDFramework/** with FileZilla or MobaXterm
4. Run on RPi4: <br>
```
python3 -m venv /opt/MTDFramework/venv3
source /opt/MTDFramework/venv3/bin/activate
pip install jsonschema==3.0.0
deactivate
```
5. Move **MTDFramework.service** to **/etc/systemd/system/** with FileZilla or MobaXterm
6. Run on RPi4:
``` 
systemctl daemon-reload
systemctl enable MTDFramework
```
7. Restart system or start service manually by running:
```
systemctl start MTDFramework
```

With this done the framework should be up and running in the background. This even persists after a reboot/restart.
