<!DOCTYPE html>
<html><body>
<h3>Hardware</h3>
<table><tr><th>Hardware</th><th>Purpose</th></tr>
<tr><td>TP-Link AX5400 WiFi 6 Router</td><td>Given the environment is not being hosted by Champlain, a router was required to be used as a default gateway. The prior gateway which had been placed on the premises was an ADTRAN 854-v6 ISP. The ADTRAN 854-v6 worked as a router but did not allow for the modularity required for this project.</td></tr>
<tr><td>Pre-owned Catalyst 2960-CX Distribution Switch:</td><td>The purpose of this switch having been added to the project is simply for logging capabilities. It can also be used for VLAN segmentation to decrease the risk of malware escaping.</td></tr>
<tr><td>Kasa Smart WIFI Plug mini:</td><td>This is used to allow remote control of the servers to decrease overconsumption of electricity. In a production environment this would not be used, however; for this project it is useful.</td></tr>
<tr><td>Refurbished Dell PowerEdge R430 Server</td><td>This 13th generation Dell server, is to be used as the main cluster Proxmox server. Its main purpose will be for holding major infrastructure which needs to be maintained. This includes any tunnels, VPNs, Scripts, et;all.</td></tr>
<tr><td>Server2</td><td>This server is too be used as a secondary Proxmox instance which has been cluster joined to the PowerEdge R430. This server will be the location in which deployments occur.
<br>--- MotherBoard Manufacturer: Gigabyte Technology Co., Ltd.
<br>--- MotherBoard Model: B365M DS3H
<br>--- MotherBoard chipset: Intel B365
</td></tr>
<tr><td>Server 3: Cisco UCS C250 M1</td><td></td></tr>
<tr><th>Tools</th><th>Purpose</th></tr>
<tr><td>CloudFlare Tunnel</td><td>Used for remote access through URL integration. This improves security as the tunnel is only available when the servers are online.</td></tr>
<tr><td>Wireguard</td><td>Used for remote access for the sole purpose of installing ISO images remotely.</td></tr>
</table>







</body></html>