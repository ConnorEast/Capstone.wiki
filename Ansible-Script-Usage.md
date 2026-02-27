<!DOCTYPE html>
<html><head></head><body>
<br><hr><h3>-- Deployment Scripts<h3>
<h4>Deployment 2 script [localhost/connor]</h4>
<p>The following command runs a script which clones an environment for deployment 2 specifically. It pulls users and IP scopes from a roaster list and then actively creates vms for each user, puts them into a pool.</p>
<img width="1065" height="578" alt="image" src="https://github.com/user-attachments/assets/3e634bba-5d20-4d42-8ded-f89d110e3d89" />
<pre>ansible-playbook -i hosts ../playbooks/proxHost/deployment/deployment2/deployment2.yaml</pre>
<h4>Network Configuration script</h4>
<p>The following command runs a script which assigns ip's within a specified schema to each vm on a specific network. In this case 192.168.10.1/24</p>
<img width="861" height="219" alt="image" src="https://github.com/user-attachments/assets/d30e6ea4-77d3-40af-8ba1-e6a4e3e6b133" />
<pre>ansible-playbook -i hosts ../playbooks/proxHost/ip-set/proxmox_eth5_assign.yaml</pre>
<br><hr><h3>-- Integrity Scripts<h3>
<h4>VM Hash integrity [localhost/connor]</h4>
<h4>The following script collects the sha256 hash of each BaseVM. This will be used for integrity verification. by having the sha256 hash of each base VM you will be able to check the hash prior to deployments. this will confirm the base VMs haven't been modified prior to application. </h4>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/integrity/baseVMs-Sha256Collection.yaml</pre>
<br><hr><h3>-- Reconnaissance scripts </h3>
<h4>IP Collection Script [all hosts]</h4>
<p>This script collects the IPs of all active VMs on all hosts and centralizes them into a central temporary document. This will be used for both network mapping. The script requires the qemu agent to be installed on all VMs.</p>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/IP_collect.yaml</pre>
<h4>Qemu Agent Check [all hosts]</h4>
<p>This script sets all VM's on all hosts as active QEMU agent hosts. It does not install QEMU on each VM, it simply sets the flag required for the qm agent to function.</p>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/QemuAgent_online.yaml</pre>





</body></html>