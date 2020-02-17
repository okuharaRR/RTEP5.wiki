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

Security Settings:
- [Raspberry Pi Document](https://www.raspberrypi.org/documentation/configuration/security.md)
- [Initial Settings](https://l.messenger.com/l.php?u=https%3A%2F%2Fqiita.com%2Fhenjiganai%2Fitems%2F2b39dd8cbc3cc3cbe4a4&h=AT1-ZMipojTy0U7UgUuWIaF2QW3SwdQXw4B2c8FJfXMRDBPRUj14S4hxafwEtBjDCwN31vk45GOIo-AStog_1ZDvcgX7cqOJN2I3wjG6EpTjQVsImhKrVSq8dIzx7-TUAVkAVw)