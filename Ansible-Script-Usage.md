<!DOCTYPE html>
<html><head></head><body>
<br><hr><h4>-- Deployment Scripts<h4>
<h5>Singular VM deployment [localhost/connor]</h5>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/deployment/singularVM-Deployment.yaml</pre>
<br><hr><h4>-- Integrity Scripts<h4>
<h5>VM Hash integrity [localhost/connor]</h5>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/integrity/baseVMs-Sha256Collection.yaml</pre>
<br><hr><h4>-- Reconnaissance scripts </h4>
<h5>IP Collection Script [all hosts]</h5>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/IP_collect.yaml</pre>
<h5>Qemu Agent Check [all hosts]</h5>
<pre>ansible-playbook -i hosts ../playbooks/proxHost/recon/QemuAgent_online.yaml</pre>





</body></html>