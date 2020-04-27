# Welcome! This page includes a build-doc for a Centos7 Velociraptor server, a centos7 Velociraptor client, and a Windows 10 Velociraptor client.

# Build Doc
Step 1) Set up the Server
Download Velociraptor on syslog01-benjamin from github
wget https://github.com/velocidex/velociraptor/releases/download/v0.4.2/velociraptor-v0.4.2-linux-amd64
Create necessary directories for proper installation
mkdir /home/bfretz/velociraptor
mkdir /home/bfretz/velociraptor/bin
mkdir /home/bfretz/velociraptor/tmp
mkdir /home/bfretz/velociraptor/etc
Move the downloaded velociraptor file to /home/bfretz/velociraptor
Rename the file to “velociraptor”
chmod +x velociraptor

Next step is to type in the command which will interactively help create both the server.config.yaml and the client.config.yaml.
From within /home/bfretz/velociraptor
./velociraptor config generate -i

Once both config files are created, start the server!

I ended up getting an error when trying to use TCP port 8889 for the GUI because port 8889 was also being used for where client-server communication would happen. 
I made a necessary change in the server.config.yaml in order to allow for external client data transmission AND GUI access from another server

The first of the two following screenshots shows the new TCP port which the velociraptor clients use to send data to the server. I chose port 8800.
https://172.16.200.10:8800

The second screenshot shows the address and TCP port which users can access the velociraptor GUI on. This was default and I did not change, but took screenshot for port comparison
https://172.16.200.10:8889




After running the same command once the config file was altered, the server started up fine and no errors were given. 


Once started, I had to make a change to my fw-mgmt01 LAN-to-MGMT firewall, allowing connection from srv01-benjamin to syslog01 over port 8889, as well as adding the port 8889/tcp on firewall-cmd on syslog01. I also had to allow port 8800 tcp. Default is 8000, but splunk uses 8000 and I installed this on the same machine. I added 8001 and 8585 but did not need them and later removed. 





Additionally, I made a change to edge01’s DMZ-to-LAN firewall, allowing connections with the destination of syslog01 (172.16.200.10) with the port 8800 and tcp protocol. This one did not need port 8889, because I will not be accessing velociraptor GUI from web01
This change was because I used web01 as my linux server to send logs from

After these changes were made, now the Velociraptor server GUI is reachable at https://172.16.200.10:8889


-------------------------------------------------------------------------------------------------------------------------------
Step 2) Add clients to monitor and investigate
For my linux client, I used web01 which is a CentOS7 server. After installing all the necessary dependencies for a linux box to join an ADDS domain, I joined it to the domain (don’t think domain join was necessary but thought there might be some error because the other boxes are).








Once it was joined to the domain, I did the same wget https://github.com/velocidex/velociraptor/releases/download/v0.4.2/velociraptor-v0.4.2-linux-amd64 as before and set it as an executable.

Using pscp, I pushed my client.config.yaml from srv01-benjamin to web01. I had to loosen firewall rules temporarily for this (action accept / no state established enable).
Once the config file was on web01, i moved it to the same directory as the velociraptor executable -- after typing ./velociraptor-v0.4.2-linux-amd64 --config client.config.yaml client -v everything started properly and web01 was viewable as a client from Velociraptors GUI




For my Windows client, I used btv01-benjamin. I downloaded the windows executable from github through the browser

I then created a file share called “veloci” on srv01-benjamin, and placed the client.config.yaml file inside of it so I could transfer it to btv01-benjamin. 

After moving both the renamed velociraptor.exe and the client.config.yaml to C:\Program Files\Velociraptor\, I was able to start the client using a similar command as was used to start the server.

Zoom and enhance!!!

After some messy looking text, the data started transferring between the two servers.

After this, I went back to srv01 and accessed Velociraptor’s GUI, I was greeted with the homepage showing 2 clients connected. (I took this screenshot later at the end of doing the work because I forgot to in the moment).



By clicking the magnifying glass, I showed the specific connected hosts, and both were connected and currently online!

From this screen, you can select which client you want more information on. From the next screen, you can click “Interrogate” to get the most updated information/data, “VFS” to view the virtual filesystem, and “Collected” to view all collected information from the client.


This is when I started poking around trying to find interesting logs and think of what might be useful to track on each machine. The things I ended up doing from here, I discussed above in Part 2 of this document.
