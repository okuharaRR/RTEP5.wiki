(Enable ssh connection:
sudo raspi-config->window comes out)

Open terminal: Ctrl+Alt+T

Access server: 
ssh team20@rank510iot.eng.gla.ac.uk
Password: raspberry 

Access pi:
ssh -X pi@192.168.1.101
(See IP address: ifconfig)
( if pi is connected to same network, only this command is required)

Go to RETP5, ls, git status...