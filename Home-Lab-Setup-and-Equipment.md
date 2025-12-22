<!DOCTYPE html>
<html><body>
<h3><b><i>Project Description</i></b></h3>
<span>This project encompasses a college capstone for better moderation and deployments of a ProxMox based environment. The plan is for the creation of an enterprise level virtualization environment in which scripts can be natively run to make deployments simpler, manage traffic, and fix environmental issues [Such as malware distribution on the network]. Ansible will be used for both the PVE host's and VM's alike. This project was created following Broadcoms aquisition of Vcenter, subsequently increasing the costs for colleges all over the world. ProxMox, being a free open-source alteernative, seemed to be an adequate replacement and as such we want to make it simpler for the user. </span>
<br><h4>Scope</h4><ul>
<li>Enterprise virtualization setup using openwrt, pihole, zeek, cape, browmal, ansible, nmap, and other free/opensource tools.</li>
<li>Malware artifact collection and documentation</li>
<li>Ansibilization of deployment scripts, network fixes, and other major service checks</li>
<li>Fog server creation and golden image hash integrity checks.</li>
<li>More if Applicable.</li>
<br><hr>
<h3><b><i>Current Equipment</i></b></h3>
<table><tr><td><ol>
<li><b>Router</b>: TP-Link AX5400 WiFi 6 Router</li>
<li><b>Distribution Switch</b>: Pre-owned Catalyst 2960-CX</li>
<li><b>Server 1</b>: Refurbished Dell PowerEdge R430</li>
<li><b>Server 2</b>: Cisco USC 250 M1</li>
<li><b>Plug</b>: Kasa Smart Wifi Plug Mini</li>
<li><b></b>:</li>
<li><b></b>:</li>
<li><b>Tunnel</b>: CloudFlare based tunnel with self owned DNS</li>
</ol></td></tr></table>
<hr>
<img width="999" height="751" alt="image" src="https://github.com/user-attachments/assets/bf29d420-5c6d-485f-b4e9-0998f208d88e" />
<br>
<hr>
<h3><b><i>TP-Link Router Setup</i></b></h3>
<span>After having issues with the original Adtran 854-v6 router which was used prior to lab setup, it was decided to swap over to a TP-link router. See the "Current Equipment" section for the specs. In order to setup this router I unplugged the previous router from the modem and went through the basic setup. The major points to note on the setup section are; manual setup of dhcp occured, MAC address copying was applied at the hardware level, DNS was setup manually, et;all. Outside of that the new mac address needed to get added to the ISP routing database for proper network connectivity.</span>
<br><hr>
<h3><b><i>Catalyst 2960 Factory Reset</i></b></h3>
<span>Two switches were donated for this project by a third party as the switches had reached their end of life sequence. For this project That meant the Switches needed to be factory reset to remove any and all left over stored data. The boot menu had to be paused and the flash disk had to be replaced. Below are the steps used to do this. </span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Hold the mode button, during startup, until the flashing yellow light turns green.</span><br><br>
<span><b><i>Step 2</i></b>: On your laptop, download a terminal emulator such as Tera Tera.</span><br><br>
<span><b><i>Step 3</i></b>: Use a Console to USB cable, connected via the terminal port on the switch, between the laptop and the Server.</span><br><br>
<span><b><i>Step 4</i></b>: On your Laptop check which port the COM system is being used by going to the device manager.</span><br><br>
<span><b><i>Step 5</i></b>: When Tera Term is open a popup asking for TCP/IP or Serial will appear. Click the radio box next to Serial and input the Com port used via the console cable.</span><br><br>
<span><b><i>Step 6</i></b>: On the Rommos Terminal use the command “format flash:”</span><br><br>
<span><b><i>Step 7</i></b>: On the terminal use the “dir flash” command.</span><br><br>
<span><b><i>Step 8</i></b>: Create a Cisco account and download the current .bin file for your switch. You can find the one for my system located [here](https://software.cisco.com/download/home/286282780/type/280805680/release/15.2.7E10).</span><br><br>
<span><b><i>Step 9</i></b>: In the ROMMON use the command “set BAUD 115200” and do the same for Tera Term then use the “reset” command to restart the switch to its new configuration</span><br><br>
<span><b><i>Step 10</i></b>: Once ROMMON has restarted use the command “copy xmodem: flash:<Insert-Bin-File>”</span><br><br>
<span><b><i>Step 11</i></b>: Next go to File > Transfer > XMODEM > and select the bin file downloaded to your system.</span><br><br>
<span><b><i>Step 12</i></b>: Once the download has finished, Step 13: Use the command “boot flash:<Bin-File-Name>.bin” and hit enter. Your Switch should now be reset to default.</span>
</td></tr></table><hr>
<h3><b><i>IDRAC Password Reset</i></b></h3>
<span>The document housing the IDRAC password was unable to be found as such it was needed to use the bios to reset the password. Below arereset the BAUD rate to 9600 and use the “reset” command.</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Go to Bios by hitting F2 on boot.</span><br><br>
<span><b><i>Step 2</i></b>: Select IDRAC Settings</span><br><br>
<span><b><i>Step 3</i></b>: Wait for loading to complete and select “User Configuration”.</span><br><br>
<span><b><i>Step 4</i></b>: On your Laptop check which port the COM system is being used by going to the device manager.</span><br><br>
<span><b><i>Step 5</i></b>: Locate “Change password” and insert the new password you wish to use.</span><br><br>
<span><b><i>Step 6</i></b>: Restart the server</span><br><br>
</td></tr></table><hr>
<h3><b><i>ProxMox Installation</i></b></h3>
<span>Below is the installation steps taken, on the DellR430 Server, to install proxmox onto the bare metal server</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Access IDRAC portal</span><br><br>
<span><b><i>Step 2</i></b>: Enter virtualized terminal [Requires Java installation]</span><br><br>
<span><b><i>Step 3</i></b>: Enter the “LifeCycle Controller”.</span><br><br>
<span><b><i>Step 4</i></b>: Select “Virtual Media” > “Connect ISO”; </span><br><br>
<span><b><i>Step 5</i></b>: Select “Virtual Media” > “Map CD/DVD”</span><br><br>
<span><b><i>Step 6</i></b>: Select Browse, locate the downloaded ISO file, Select “Map Device”</span><br><br>
<span><b><i>Step 7</i></b>: Select “Next Boot” > “Virtual CD/DVD/ISO”</span><br><br>
<span><b><i>Step 8</i></b>: Select “Power” > “Cold Boot”</span><br><br>
<span><b><i>Step 9</i></b>: Go through the setup of Proxmox and log in using the “root” account and your preset password</span><br><br>
</td></tr></table><hr>
<h3><b><i>Server Networking Fix</i></b></h3>
<span>Upon the completion of the server setup, It was realized that a incorrect network had been assigned. The network being that of 192.168.100.X where the actual network should have been 192.168.40.X; this consequently had the effect of the team being unable to access the Proxmox portal from any internally connect device. Below are the steps used to fix the issue.</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Log into your Proxmox Server using the root account;</span><br><br>
<span><b><i>Step 2</i></b>: Use the following command: “vi /etc/network/interfaces”;</span><br><br>
<span><b><i>Step 3</i></b>: Use insert mode to change the “IP”, “Subnet” & “Gateway”.</span><br><br>
<span><b><i>Step 4</i></b>: Write to the interface document; then use “vi /etc/hosts”</span><br><br>
<span><b><i>Step 5</i></b>: Change the IP address of the host equal to the IP set in the interfaces document.</span><br><br>
</td></tr></table><hr>

<h3><b><i>General Maintenance</i></b></h3>
<span>This section is for all of the general edits used which are not 100% necessary for the environment to function. This is a minor sect however, it can be quite useful to complete.</span><br><br>
<table><tr><td>
<span><b><i>General PMI</i></b>: Disable enterprise license and install the non-instruction version. Go to “[server-instance] > updates > repositories” Disable “pve-enterprise” from the drop down. Select “Add” Select “no subscription” from the repositories section and hit add.</span><br><br>
<span><b><i>General 2</i></b>: Go to “Datacenter > Pools” and select Create. From here create any and all necessary pools. These will be used for box organization and as such I have labeled them according to box type [IE: “Linux”, “Windows”, “Firewalls”, “Etc”].</span><br><br>
<span><b><i>General 3</i></b>: Download ISO’s from the following location:</span><br><br>
<ul><li><a href="https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025">Windows Server 2019</a></li>
<li><a href="https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers#installation"></a>Windows Virtio Drivers</li>
<li><a href="https://www.microsoft.com/en-us/software-download/"></a>Windows instance 11 or 10</li>
<li><a href="https://www.centos.org/download/"></a>Centos Linux</li>
<li><a href="https://ubuntu.com/download"></a>Ubuntu Linux</li>
<li><a href="http://vyos.net/get/nightly-builds/"></a>Vyos</li>
<li><a href="https://downloads.openwrt.org/releases/24.10.1/targets/x86/64/"></a>OpenWrt</li>
</ul>
<span><b><i>Step 4</i></b>: </span><br><br>
<span><b><i>Step 5</i></b>: </span><br><br>
</td></tr></table><hr>

<h3><b><i>Network Creation Proxmox</i></b></h3>
<table><tr><td>
<span><b><i>Step 1</i></b>: Select “[Proxmox-Instance] > Shell” and use the command “ vi /etc/network/interfaces”</span><br><br>
<span><b><i>Step 2</i></b>: Insert the following code underneath your main networks section [VMBR0] using insert mode.</span><br><br>
</td></tr><tr><td>
<i><pre>
auto vmbr1 
iface vmbr1 inet static 
         address 10.10.10.1 
         netmask 255.255.255.0 
         bridge_ports none 
         bridge_stp off
         bridge_fd 0 

</pre></i>
</td></tr><tr><td>
<span><b><i>Step 3</i></b>: Save the document by hitting the ESC key and typing “:wq”</span><br><br>
<span><b><i>Step 4</i></b>: Create a VM and assign the Newly created network adapter.</span><br><br>
</td></tr></table><hr>

<h3><b><i>Proxmox Clustering</i></b></h3>
<span>Following the receival of server 2 a requirement for this project was to install proxmox on it and cluster join it so it can be used in this project.</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: On your main server Navigate to "Datacenter > Cluster" and select "Create Cluster"</span>
<i><pre>
— Inside of the Create Cluster content select the name of what you want the cluster to be called.
</pre></i>
<span><b><i>Step 2</i></b>: Following the cluster creation; select "Join information" and copy the "Join information"</span><br>
<span><b><i>Step 3</i></b>: Open your secondary server and navigate to "Datacenter > Cluster" and select "Join Cluster"</span>
<i><pre>
— Copy the join information from server 1 to server 2 inside of the "information" section of the Cluster Join. and select "join cluster".
</pre></i><br>
</td></tr></table>
<img src="https://github.com/user-attachments/assets/eeb7f902-45f8-498c-91b1-45b76591bd8d" /><hr><br><br>


<h3><b><i>ISO Implementation</i></b></h3>
<span>This section goes through the process for installing ISO images to Proxmox. ISOs, a system copy/archival file, are necessary for the creation of any VM in Proxmox. Specific ISO’s relate to the manufacturer [Windows, Linux, Mac, et;all]</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Under datacenter select“ [server-instance] > local([server-instance])”.</span><br><br>
<span><b><i>Step 2</i></b>: Under “local” locate the button labeled “ISO images” and select “upload”.</span><br><br>
<span><b><i>Step 3</i></b>: On the popup labeled “upload” select the file path to the ISO you wish to transfer.</span><br><br>
<span><b><i>Step 4</i></b>: Wait for the upload to complete before continuing this process until all the iso’s have been downloaded to the server.</span><br><br>
</td></tr></table><hr>
<br>
<h3><b><i>NFS Storage Setup</i></b></h3>
<span>This setup is required for proper functionality of ansible based deployments. All template VM's will be stored on a NFS storage connected device. The purpose is for centralization and allows for each server to have access to base images.</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Insert 4TB drive into server and attach storage to motherboard and power</span><br><br>
<span><b><i>Step 2</i></b>: Locate storage on proxmox host with the command</span><br><br>
<i><pre>- lsblk</pre></i>
<span><b><i>Step 3</i></b>: Run the following commands to empty the drive and map it to a target storage location.</span><br><br>
<i><pre>- mkdir -p /mnt/shared-storage
- mount [Insert storage location from lsblk] /mnt/shared-storage
- blkid /dev/sda
- echo "UUID=YOUR-UUID-HERE /mnt/shared-storage ext4 defaults 0 2" >> /etc/fstab</pre></i>
<span><b><i>Step 4</i></b>: Install the NFS server</span><br><br>
<i><pre>
- apt install nfs-kernel-server -y
- echo "/mnt/shared-storage [Insert-Host-Network](rw,sync,no_subtree_check,no_root_squash)" >> /etc/exports
- exportfs -a
- systemctl restart nfs-kernel-server.service
- systemctl enable nfs-kernel-server.service
</pre></i>
<span><b><i>Step 5</i></b>: Attach storage to proxnodes</span><br><br>

</td></tr></table>



<h3><b><i>OpenWRT Installation</i></b></h3>
<span>OpenWRT is a customizable open source linux distribution used in devices such as routers. OpenWRT allows for full writability and management which means it allows the user to tailor their devices to their needs. Below are the steps required to install the image on your Proxmox Server</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Download openwrt-24.10.1-x86-64-generic-ext4-combined-efi.img.gz</span><br><br>
<span><b><i>Step 2</i></b>: SCP the file from your device to your proxmox server.</span>
<pre><i>scp openwrt-24.10.1-x86-64-generic-ext4-combined-efi.img.gz root@[IP of PVE]:/var/lib/vz/template</i></pre>
<span><b><i>Step 3</i></b>: From the proxmox terminal run the following commands</pre>
<pre><i>--- “cd /var/lib/vz/template/”
--- gunzip openwrt-24.10.1-x86-65-generic-ext4-combined-efi.img.gz”
--- ““qemu-img convert -f raw -O qcow2 gunzip openwrt-24.10.1-x86-65-generic-ext4-combined-efi.img openwrt-24.10.1”
--- “qm importdisk 104 openwrt-24.10.1.qcow2 local-lvm –format qcow2”
</i></pre>
<span><b><i>Step 4</i></b>: Select your VM located at VM-ID 104 and go to the hardware tab. The next step is to attach the newly made drive and select the drive in the boot loader.</span><br><br></td></tr></table><hr>

<h3><b><i>AD Intergration</i></b></h3>
<span>Active Directory Implementation comes in three sections. First is the setup of the Realm itself. Then the synchronization of the AD environment.</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: On Proxmox go to “Datacenter > Realms”</span><br><br>
<span><b><i>Step 2</i></b>: Select “Add” located in the top left hand corner</span><br><br>
<span><b><i>Step 3</i></b>: On the “general” page set the following:</span>
<i><pre>
— Realm: “east”
— Domain: “east.local”
— Server: “192.168.100.3”
— Fallback Server: [insert secondary AD IP]
</pre></i>
<span><b><i>Step 4</i></b>: On the page “sync options” set the following:</span>
<i><pre>
— Bind User: “CN=proxmoxsync,CN=Users,DC=east,DC=local”
— Password: “[Insert User Password]”
— Scope: “Users and Groups”
</pre></i>
<span><b><i>Step 5</i></b>: Select “Add” in the bottom right-hand corner</span><br><br>
<span><b><i>Step 6</i></b>: Your new Realm should have been added. Select it and hit the Sync Button</span><br><br>
</td></tr></table>
<h3><b><i>AD Group Policy</i></b></h3>
<span>This section serves for documentation on user permissions and environmental variables relating to AD user integration on my proxmox based server. This will include content such as the streamlining of background images & security integration.</span>
<table>
<tr><td>Setting up a background image</td>
<td><ul>
<li>Step 1: Create a folder called “background-image” and save your image to it. Take note of the file path.</li>
<li>Step 2: Open “Group Policy Management > Domains > east.local” and create a new GPU. [I named it “userpolicy”]</li>
<li>Step 3: right click on the newly made GPO and select edit.</li>
<li>Step 4: Navigate to the following “User Configuration > Policies > Administrative Templates > Desktop > Desktop” Double click “Desktop Wallpaper”.</li>
<li>Step 5: On the page labeled “Desktop Wallpaper” set configuration to “enabled”</li>
<li>Step 6: On the page labeled “Desktop Wallpaper” set Wallpaper name to the filepath of your background image</li>
</ul></td></tr>
<tr><td>Group Policy ~~ Preventing Wallpaper Edits</td>
<td><ul>
<li>Step 1: Under the “userpolicy” GPO navigate to “User Configuration > Administrative Templates > ControlPanel > Personalization”</li>
<li>Step 2: Double Select “Prevent changing desktop background” and set it to enabled.</li>
<li>Step 3: Select Apply and then select OK</li>
<li>Step 2: Run the following command from the terminal:<span><br> — gpupdate /force</span></li>

</ul></td></tr>
<br><br></td></tr></table>
<h3><b><i>AD Fix</i></b></h3>
<span>Given we for the project are not using a licensed Active Directory Virtual machine, the removal of the required key is paramount. below are the steps taken for this. </span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Download Sysinternals</span><br><br>
<span><b><i>Step 2</i></b>: run a priviledged CMD instance</span><br><br>
<span><b><i>Step 3</i></b>: From the CMD instance run the following command</span>
<i><pre>
— Command: “psexec64.exe -i -d -s cmd.exe”
</pre></i>
<span><b><i>Step 4</i></b>: run the following command: </span>
<i><pre>
— sc delete WLMS
</pre></i>
<span><b><i>Step 5</i></b>: Restart the VM and rebooting should no longer be an issue.</span><br><br>
</td></tr></table>
<hr>
<h3><b><i>Pi-Hole Installation</i></b></h3>
<span>The purpose of a pihole device is for use as a DNS sinkhole. Essentially it takes known malicious domains and only allows specific activity to enter the network. To begin I created a Kali linux VM located on the 192.168.100.X/24 Network. Originally this box was going to be rocky linux and was planned to be domain joined; however, due to an impromptu network issue I decided to scrap that in favor of Kali Linux. The first necessary step on this box was to add the newest kali GPG keys to the system as I was running an older ISO version; below are the steps used.</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>:  Open command prompt and run the following commands to fix apt installer issues. Required prior to Pihole Installation starting on Step 2.</span>
<i><pre>
— curl -fsSL https://archive.kali.org/archive-key.asc -o kali-archive-key.asc
— sudo gpg --dearmor < kali-archive-key.asc | sudo tee /etc/apt/trusted.gpg.d/kali-archive-keyring.gpg > /dev/null
— sudo apt clean
— sudo apt update & sudo apt upgrade
</pre></i>
<span><b><i>Step 2</i></b>: Once the packages have been updated run the following commands:</span>
<i><pre>curl -sSL https://install.pi-hole.net | bash</pre></i>
<span><b><i>Step 3</i></b>: Continue through general setup steps [Assign DNS to your firewall]</span><br><br>
<span><b><i>Step 4</i></b>: Reset your Pi-Hole password using the following command:</span>
<i><pre>— sudo pihole setpassword ‘[Insert_Password]’</pre></i>
<span><b><i>Step 5</i></b>: Access the Web Terminal [http://192.168.100.2:80/admin]</span><br><br>
<span><b><i>Step 6</i></b>: Disable Query Logging at “GUI > settings > system”</span><br><br>
</td></tr></table>
<h3><b><i>Ansible && N8N Integration</i></b></h3>
<span>This box will be the main box on which we install our N8N and Ansible instances for management of the PVE nodes available. This box was created under a Ubuntu Server AMD
</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Create the VM using a Ubuntu Server ISO;</span><br>
<span><b><i>Step 2</i></b>: Remove BloatWear:</span><br>
<i><pre>
— sudo apt purge cloud-init
— sudo apt purge landscape-client landscape-common
— sudo systemctl disable ModemManager.service motd-news.timer,
</pre></i><br>
<span><b><i>Step 3</i></b>: Install Ansible</span><br>
<i><pre>
— sudo apt install software-properties-common
— sudo apt-add-repository –yes –update ppa:ansible/ansible
— sudo apt install ansible
— ansible –version [returned: Core 2.18.9]
</pre></i><br>
<span><b><i>Step 4</i></b>:  Installing N8N [192.168.100.133:5678]</span><br>
<i><pre>
— curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
— sudo apt install nodejs
— sudo apt install npm
— sudo npm install -g n8n
— which n8n [/usr/local/bin/n8n]
</pre></i><br>
<span><b><i>Step 5</i></b>: Create the Ansible Host File:</span><br>
<i><pre>
— cd ~/ansible/inventory
— nano hosts
— [Insert the servers and a specified port range]
— ansible ProxmoxHosts -m ping
</pre></i><br>
<span><b><i>Step 6</i></b>: Firewall Port-Forwarding</span><br>
<i><pre>
— Navigate to "https://192.168.100.1".
— Navigate to "Network > Firewall > Port Forwards".
— Insert a port forward name, protocol, external zone/port, internal zone/port, and the ip of the proxmox host.
— Click Add > Save & Apply
</pre></i><br>
<span><b><i>Step 7</i></b>: Script Confirmation Testing</span><br>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/f44c6155-9ed0-4636-8b67-ce9282e73090" />
</td></tr></table><hr>



<h3><b><i>Installing & implementing Git</i></b></h3>
<span>This sector will go over the installation process of git. This will simply be used for pushing and pulling script to the "code" section of the capstone page
</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Installing git.</span><br>
<i><pre>
— sudo apt install git
— ssh-keygen -t ed25519 -C "[MyEmail.Connor]"
— cat ~/.ssh/id_rsa.pub
</pre></i><br>
<span><b><i>Step 2</i></b>: Implementing git key</span><br>
<i><pre>
— [Github > Profile > Settings > SSH and GPG Keys]
— Select "New SSH key"
— Add a title, the authentication type, and copy your public key into the Key sector.
</pre></i><br>
<span><b><i>Step 3</i></b>: Installing Github Connection</span><br>
<i><pre>
— git clone git@github.com:<i>[User]</i>/<i>[Container]</i>
— git pull [used to pull updates]
— git push [used to push updates]
</pre></i></table><br>

<h3><b><i>Cape Server Creation</i></b></h3>
<span>This sector will be discussing the installation and use cases of a CAPE [configuration and Payload Extraction] server. This will be used to analyze malware samples prior to the installation of the malware used in each deployment. This will be downloaded on an Ubuntu VM
</span><br><br>
<table><tr><td>
<span><b><i>Step 1</i></b>: Install the base Requirements</span><br>
<i><pre>
— sudo apt update && sudo apt upgrade -y
— sudo apt install git
— git clone https://github.com/kevoreilly/CAPEv2.git
— cd CAPEv2
— sudo ./installer/cape2.sh all
— sudo ./installer/kvm-qemu.sh administrator
</pre></i><br>
<span><b><i>Step 2</i></b>: Prerequisites</span><br>
<i><pre>
— wget [location of windows 10 ISO]
— sudo apt install virt-manager
— systemctl start libvirtd [required for virt-manager functionality]
</pre></i><br>
<span><b><i>Step 2</i></b>: Windows Virtual Machine</span><br>
<i><pre>
— sudo virt-manager
— [file > add connection] host: Qemu/KVM > connect
— [file > New Virtual Machine > local install media > browse [win10 iso] > Forward]
— 
— 
</pre></i><br>
<span><b><i>Step 3</i></b>: Enable the Cape Service</span><br>
<i><pre>
— poetry run python utils/community.py -waf
— poetry run python cuckoo.py
</pre></i><br>


</body></html>