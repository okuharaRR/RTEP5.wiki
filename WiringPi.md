show manual: 
- man gpio 

Turn on and off LED:
- gpio -g mode 17 output 
- gpio -g write 17 1
- gpio -g write 17 0

Compile:
- make blink8

Execute:
- sudo ./blink8

Show PIN numbers:
- gpio readall