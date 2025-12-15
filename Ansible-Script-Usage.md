<!DOCTYPE html>
<html><head></head><body>
<br><hr><h3>-- Deployment Scripts<h3>
<h4>Singular VM deployment [localhost/connor]</h4>
<p>The following command runs a script which clones a singular vm. The box which is cloned is chosen based off of the VMID of the template vm. This is currently hard coded into the script.</p>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/deployment/singularVM-Deployment.yaml</pre>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/f1fd95f9-0467-44f5-80da-6bcef8127bff" />

<br><hr><h3>-- Integrity Scripts<h3>
<h4>VM Hash integrity [localhost/connor]</h4>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/integrity/baseVMs-Sha256Collection.yaml</pre>
<br><hr><h3>-- Reconnaissance scripts </h3>
<h4>IP Collection Script [all hosts]</h4>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/IP_collect.yaml</pre>
<h4>Qemu Agent Check [all hosts]</h4>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/QemuAgent_online.yaml</pre>





</body></html>