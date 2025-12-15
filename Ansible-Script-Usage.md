<!DOCTYPE html>
<html><head></head><body>
<br><hr><h2>-- Deployment Scripts<h2>
<h3>Singular VM deployment [localhost/connor]</h3>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/deployment/singularVM-Deployment.yaml</pre>
<br><hr><h2>-- Integrity Scripts<h2>
<h3>VM Hash integrity [localhost/connor]</h3>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/integrity/baseVMs-Sha256Collection.yaml</pre>
<br><hr><h2>-- Reconnaissance scripts </h2>
<h3>IP Collection Script [all hosts]</h3>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/IP_collect.yaml</pre>
<h3>Qemu Agent Check [all hosts]</h3>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/QemuAgent_online.yaml</pre>





</body></html>