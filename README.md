Hosting multiple sites on a single AWS EC2 instance

Project Overview: 

Deployed multiple static websites on a single AWS EC2 instance using Apache. Configured directory structure, managed permissions, and enabled multi-site access using folder-based routing.

What I Implemented:
- Launched and configured EC2 (Ubuntu)
- Installed and configured Apache2
- Used wget and unzip to deploy website templates
- Structured multiple sites under /var/www/html 
- Configured inbound security rules

Architecture
Client (Browser) → EC2 (Apache Web Server)

Step-by-Step Implementation:

1. Go to your EC2 dashboard and create a key pair and security group from the left menu bar.
<img width="1920" height="899" alt="Screenshot 2026-02-27 230201" src="https://github.com/user-attachments/assets/02572917-cae9-4da6-b118-dd5770ee7066" />

- KEY PAIR
  
  Click on key pair >> Create Key Pair
<img width="281" height="219" alt="Screenshot 2026-02-27 230417" src="https://github.com/user-attachments/assets/34b2d040-b4a1-4761-a517-e32192924fb8" />
<img width="1919" height="862" alt="Screenshot 2026-02-27 230441" src="https://github.com/user-attachments/assets/1f0f11f1-7028-4463-b794-b1d57ea32e89" />


  Give a name to your key pair >> Create Key Pair
  
<img width="1919" height="849" alt="Screenshot 2026-02-27 230516" src="https://github.com/user-attachments/assets/4363788c-9b69-4f64-981a-13c19f9f0bfc" />


  The file will be downloaded into your machine.
  
<img width="448" height="153" alt="Screenshot 2026-02-27 230534" src="https://github.com/user-attachments/assets/de59f352-b62e-414a-b82e-bbaceadf3e05" />


- SECURITY GROUP
  
  Select on Create Security Group
  
<img width="1919" height="859" alt="Screenshot 2026-02-27 230550" src="https://github.com/user-attachments/assets/62ec1ed3-0800-4a68-8b76-4c68e712cc65" />


  Give a name and description for your Security Group.
  
<img width="1919" height="859" alt="Screenshot 2026-02-27 230622" src="https://github.com/user-attachments/assets/f80c991d-e312-471c-9336-8cceef3c8fc9" />


  Click on Add rules in Inbound rules and add SSH, HTTP, HTTPs rules and set source as 'Anywhere IPv4'.
  
<img width="1919" height="850" alt="Screenshot 2026-02-27 230751" src="https://github.com/user-attachments/assets/26baaf7a-12ad-4b7c-b389-ac9e90094677" />


  Create Security Group.
  
  
2. Launch an Instance
   
  Click on Launch Instances.
  
<img width="1919" height="855" alt="Screenshot 2026-02-27 230831" src="https://github.com/user-attachments/assets/51493d75-fd62-4890-9645-05879bf01c43" />


  Give a name to your instance and select any AMI. I selected Ubuntu.
  
<img width="1919" height="852" alt="Screenshot 2026-02-27 230857" src="https://github.com/user-attachments/assets/491457d3-a47c-4fdb-bba0-2627fcecd5bd" />


  Select Instance type. Then Key Pair and Security Group that we created earlier.
  
<img width="1259" height="528" alt="Screenshot 2026-02-27 230930" src="https://github.com/user-attachments/assets/f957b757-2530-446c-9a31-750579483702" />
<img width="1252" height="562" alt="Screenshot 2026-02-27 230948" src="https://github.com/user-attachments/assets/f7716a7b-dc19-4cc3-b79a-c70b12eaf5d1" />
<img width="1236" height="617" alt="Screenshot 2026-02-27 231023" src="https://github.com/user-attachments/assets/bba660b2-4e2a-428e-82af-b4c7903e5e7a" />


  Click on Launch Instance.
  
<img width="614" height="655" alt="Screenshot 2026-02-27 231045" src="https://github.com/user-attachments/assets/48feeed9-d4b5-4ba1-bce2-660743ef995b" />


3. Connect your instance using SSH Client.
   
   Select your instance and click on connect.
   
<img width="1576" height="260" alt="Screenshot 2026-02-27 231108" src="https://github.com/user-attachments/assets/57648a6c-a5c2-4b28-b8cb-57284a4b4849" />


  Select SSH Client from the tabs and copy the command from the 'Example'.
  
<img width="1871" height="696" alt="Screenshot 2026-02-27 231124" src="https://github.com/user-attachments/assets/8d0b9d1b-68f6-4ab4-9201-a9100e9a7c71" />


  Open CMD on your machine and change the directory to Downloads(or wherever your key pair is downloaded.)
  Paste the command in the cmd.
  
<img width="1760" height="688" alt="Screenshot 2026-02-27 231158" src="https://github.com/user-attachments/assets/a521c497-865a-40c6-aea8-fbc4afb936e0" />
<img width="1424" height="130" alt="Screenshot 2026-02-27 231221" src="https://github.com/user-attachments/assets/95802daf-6dda-478b-814c-cc2c97423944" />


4. Run the following commands to download the required packages:
   
   sudo -i
   
   apt-get update -y
   
   apt install apache2 -y
   
   apt install wget -y
   
   apt install unzip -y


<img width="471" height="66" alt="Screenshot 2026-02-27 231309" src="https://github.com/user-attachments/assets/fcf18f9b-1e79-462b-9f11-f7d65609ac9a" />
<img width="600" height="26" alt="Screenshot 2026-02-27 231327" src="https://github.com/user-attachments/assets/83261bd4-c0d2-4c90-9cb2-279a591d56c4" />
<img width="354" height="90" alt="Screenshot 2026-02-27 231451" src="https://github.com/user-attachments/assets/08989767-8341-40f3-88d1-6fa06ca87269" />


5. Adding your sites on the server, run the commands below:


   cd /var/www/html
   
   ls
   
   rm index.html
   
   mkdir site1 site2 site3
   
   cd site1
   
   wget yourwebsitelink
   
   ls
   
   mv websitename tem.zip (or any temporary name for your zip folder.)
   
   unzip tem.zip
   
   mv websitename/* /var/www/html/site1


<img width="874" height="203" alt="Screenshot 2026-02-27 231946" src="https://github.com/user-attachments/assets/b1961133-ad05-4ded-a28c-778533b68265" />
<img width="966" height="128" alt="Screenshot 2026-02-27 232106" src="https://github.com/user-attachments/assets/cf9e5ba3-9beb-49e0-bf70-a47797a5bd00" />
<img width="1191" height="90" alt="Screenshot 2026-02-27 232206" src="https://github.com/user-attachments/assets/c9eecf55-7a66-4825-83b5-c09b3da38fb9" />


6. Repeat the same steps for the other two sites and add them in the site2 and site3 directories.


7. Copy the IP address of your Instance and paste it in the browser.
   
   Make sure you run the site using http and and not https.
   
<img width="1609" height="830" alt="Screenshot 2026-02-27 232755" src="https://github.com/user-attachments/assets/4ff720a4-f4bf-48d1-b068-b0c144b19fa8" />


  Add the directory name in the end.
<img width="290" height="46" alt="Screenshot 2026-02-27 232815" src="https://github.com/user-attachments/assets/6c743484-195f-494e-9998-e666d6189391" />


  Change the directory names and run them on the browser.
<img width="1832" height="1003" alt="Screenshot 2026-02-27 232828" src="https://github.com/user-attachments/assets/580d0470-63e8-4227-ab58-1bbfe83373e6" />
<img width="1822" height="1024" alt="Screenshot 2026-02-27 232842" src="https://github.com/user-attachments/assets/61cd6825-6c8a-479c-9a36-d96122c6b14e" />
<img width="1834" height="1030" alt="Screenshot 2026-02-27 232857" src="https://github.com/user-attachments/assets/2b48efa1-b221-49f7-a32a-16075192e38b" />
