# Environment:
Server: Ubuntu, VM on Koding.com    Localhost: Mac OSx10
Content:    
A.Set IPTables(FireWall)    
B.Setup Tomcat    
C.
D. Setup Mongodb

# Preparations:
1. Apply for a virtual machine on Koding.com, login.
2. Access /root as super user by the following command
   `sudo su -`
3. If you meet problem, you can "Reinitialize" your VM.
![](https://github.com/loganlo/resources/blob/master/Prep%201.jpg)
![](https://github.com/loganlo/resources/blob/master/prep2.jpg)


# A. Set IPTables(FireWall)
Port to be opened:    
22(SSH), 80(HTTP), 123(NTP), 443(HTTPS), 8084(Tomcat),   
27017, 27019(Mongodb), 56789(Koding), loopback.    
Port might need:    
Mongodb: 27018,28017.    
Reference:    
https://help.ubuntu.com/community/IptablesHowTo?action=show&redirect=Iptables    
For more help of iptables commands, type    
`iptables -h`    

1. Install iptables    
   `sudo apt-get install iptables`
2. Accept income traffic: SSH,HTTP,NTP,HTTPS    
   `sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT`    
   `sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT`    
   `sudo iptables -A INPUT -p tcp --dport 123 -j ACCEPT`    
   `sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT`    
   `sudo iptables -A INPUT -p tcp --dport 8084 -j ACCEPT`   
   `sudo iptables -A INPUT -p tcp --dport 56789 -j ACCEPT`   
  
3. Allow Mongodb in/out traffic   
   `sudo iptables -A INPUT -p tcp --destination-port 27017`     
         `-m state --state NEW,ESTABLISHED -j ACCEPT`    
   `sudo iptables -A INPUT -p tcp --destination-port 27019`     
         `-m state --state NEW,ESTABLISHED -j ACCEPT`       
   
4. Preserve current sessions    
   `sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT ` 

5. Enable loopback    
   `sudo iptables -I INPUT 1 -i lo -j ACCEPT`

6. Block all of the rest    
   `sudo iptables -A INPUT -j DROP`

7. Verify the result with the following command    
   `iptables -L`
   ![](https://github.com/loganlo/resources/blob/master/A1.png)
   Refresh your VM to ensure you are not shut out.

8. Save firewall configurations   
   (a) Save your firewall rules  
      `sudo sh -c "iptables-save > /etc/iptables.rules"`    
   (b) Open network interface configuration file   
      `sudo nano /etc/network/interfaces`   
   (c) Assume interface eth0 is used, let the current rule to be loaded    
       before interface is up(pre-up) and after it is down(post-down).    
       Add the following scripts after `iface lo inet loopback`     
      `pre-up iptables-restore < /etc/iptables.rules`    
      `post-down iptables-restore < /etc/iptables.downrules`    
![](https://github.com/loganlo/resources/blob/master/A2.png)

# B. Install Tomcat
1. Download latest tomcat, find path from official website    
   `wget http://apache.mesi.com.ar/tomcat/tomcat-8/v8.0.24/bin/apache-tomcat-8.0.24.tar.gz -P /tmp`

2. Decompress and move   
   `sudo tar -zxf /tmp/apache-tomcat-*.tar.gz -C /opt`
   `sudo mv /opt/apache-tomcat-8.0.24/ /home/loganlo/tomcat`    

3. Set username/ password   
   (a) Open file tomcat-users.xml   
       `sudo nano /home/loganlo/tomcat/conf/tomcat-users.xml`   
   (b) Add these lines just above `</tomcat-users>`     
       `<role rolename="manager-gui"/>`     
       `<role rolename="manager-script"/>`     
       `<role rolename="manager-jmx"/>`     
       `<role rolename="manager-status"/>`
       `<role rolename="admin"/>`     
       `<user username="admin" password="admin" roles="manager-gui,manager-script,manager-jmx,manager-status,admin-gui,admin-script"/>`     
 
4. Change tomcat server port    
   (a) Open file server.xml   
       `sudo nano /home/loganlo/tomcat/conf/server.xml`    
   (b) Find this line, change the port 8080 to 8084   
       `<Connector port="8084" protocol="HTTP/1.1" ….>`    

5. Execute Tomcat    
   (a) Execute Tomcat     
      `sudo bash /home/loganlo/tomcat/bin/startup.sh`
      If you want to restart Tomcat, execute shutdown.sh then startup.sh   
   (b) Check the url path of tomcat manager, the username/password are admin/admin    
      as set in step 3. The domain name shall be "yourusername".koding.io      
      `loganlo.koding.io:8084/manager`    
![](https://github.com/loganlo/resources/blob/master/B1.png)

6. Try Java container, upload an application(.WAR file) to Tomcat    
   (a) Download Calendar.war from    
      https://code.google.com/p/gwt-examples/downloads/detail?name=Calendar.war    

   (b) Upload Calendar.war. You can achieve this by both ways.   
      Find the button "Select WAR file to upload" on `loganlo.koding.io:8084/manager`   
      Upload your file and click "Deploy".   
![](https://github.com/loganlo/resources/blob/master/B2.png)

      Or drag and drop the file to VM. Move it to folder /home/logan/tomcat/webapps    
![](https://github.com/loganlo/resources/blob/master/B3.png)

   (c) Go to the url path of the application.    
       `http://loganlo.koding.io:8084/Calendar/`    
![](https://github.com/loganlo/resources/blob/master/B4.png)

# C. Set SSH
Reference:   
https://help.github.com/articles/generating-ssh-keys/#platform-linux   
http://learn.koding.com/guides/ssh-into-your-vm/   
1. Generate a new SSL key on localhost   
   a. Generate a key by username, here for example "loganlo"   
      `ssh-keygen -t rsa -b 4096 -C loganlo`   
   b. Decide the storage path of key file. Here just press "Enter" for    
      /loganlo/.ssh/id_rsa     
      Enter password twice, here for example "loganlo".   
![](https://github.com/loganlo/resources/blob/master/C1.png)

   c. Add your key to the ssh-agent.   
      `eval "$(ssh-agent -s)"`   
      `ssh-add ~/.ssh/id_rsa`   
      Enter password again.    
![](https://github.com/loganlo/resources/blob/master/C2.png)
   d. Copy your public key from .ssh/id_rsa.pub     

2. Add key in your server on Koding VM   
   On your VM on Koding.com, Create folder ".ssh" and file "authorized_keys".   
   `mkdir -p ~/.ssh`    
   `nano ~/.ssh/authorized_keys`    
   Paste the public key in step 1.d to "authorized_keys".

3. Connect with SSH
   On your localhost, connect to the server with SSH
   ssh loganlo@loganlo.koding.io
![](https://github.com/loganlo/resources/blob/master/C4t.png)

# D. Setup Mongodb
Reference: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/   
1. Install Mongodb by following commands:   
   a. `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10`    
   b. `echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list`    
   c. `sudo apt-get update`   
   d. `sudo apt-get install -y mongodb-org`   
   e. `sudo apt-get install -y mongodb-org=3.0.4 mongodb-org-server=3.0.4 mongodb-org-shell=3.0.4 mongodb-org-mongos=3.0.4 mongodb-org-tools=3.0.4`   
   f. `echo "mongodb-org hold" | sudo dpkg --set-selections`   
   g. `echo "mongodb-org-server hold" | sudo dpkg --set-selections`   
   h. `echo "mongodb-org-shell hold" | sudo dpkg --set-selections`   
   i. `echo "mongodb-org-mongos hold" | sudo dpkg --set-selections`   
   j. `echo "mongodb-org-tools hold" | sudo dpkg --set-selections`   

2. Start Mongodb with   
   `sudo service mongod start`
   If you want to stop/restart Mongodb, type   
   `sudo service mongod stop`   
   `sudo service mongod restart`   

