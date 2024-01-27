Non root users can use the Xposed JustTrustMe module to capture packets, supporting Android 14. I have tested that most of them can be captured.  

### Step 1: Download Fuxi, which allows the application to load the Xposed module already installed on the local machine

URL：https://www.die.lu/  
download svxp64_xx.apk  
Github Download: https://github.com/Katana-Official/SPatch-Update/releases  
Netdisk download(Code 2035): https://url38.ctfile.com/d/15037138-28988502-8fce96  

After installing the application, it is Fuxi x64

<img src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/38361039-1c63-4d2f-bf8a-f68e9dc5da1c" height="400px"/>

### Step 2: Install the JustTrustMe module. You must use Fuxi to install it from the file manager.
JustTrustMe is an Xposed module that disables SSL certificate checking

Giuhub: https://github.com/Fuzion24/JustTrustMe/releases  
Netdisk download(Code 8902): https://url37.ctfile.com/f/50805637-984778183-a2b7a3?p=8902

Open the Fuxi app, click on the menu bar in the lower right corner, select Install from File Manager, and select the downloaded JustTrustMe.apk from the folder.

<img src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/17ce5caf-145f-484f-b624-bbe488708483" height="550px" />

After successful installation, you can see it from the module role manager

<img src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/4781ce0d-b4d2-44cd-8627-5e25bf267999" height="350px" />

### Step 3: Clone the application to capture packets
From the Fuxi application, click the menu bar in the lower right corner and select Add (Install) Cloning Software
Select the software to capture packets, click 1 in the lower right corner, and select the number of clones to complete.

<img src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/2b05c6d3-c9e1-41d4-a387-2e1cbae2aa97" height="520px" />

### Finally started capturing packets

Open the packet capture software ProxyPin, and then open the cloned application from Fuxi to start capturing packets. I tested that most of them can be captured. If some domain names all fail the SSL handshake, in order not to affect the use of the application, you can capture the packets in ProxyPin Add domain name to domain name blacklist

<img src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/2f365a86-7730-4517-8b23-179b47c2c89c" height="820px" />
