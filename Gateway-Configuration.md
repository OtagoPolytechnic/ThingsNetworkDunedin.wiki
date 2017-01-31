N.B. The following material may become superfluous if you source a pre-built Gateway from TTN. This has only this semester become possible, as the project has now been granted funding for more expensive purchases.   


The Gateway build instructions are located [here](http://otagopolytechnic.github.io/ThingsNetworkDunedin/gateway.html)

To access the configuration, you can SSH to the Raspberry Pi using the static ip address set, or by directly connecting to it.

username: pi     
password: raspberry

Configuration files are located in: ~/lora/packet_forwarder/basic_pkt_fwd/    
global_config.json contains frequency settings    
local_config.json contains server/router address    

[Here](https://github.com/OtagoPolytechnic/ThingsNetworkDunedin/blob/master/global_conf.json) is a copy of global_config.json with the frequencies set for AU/NZ 900mhz

Depending what floor of D Block the gateway is located the static IP address varies and requires manual configuration when relocating it. 
Below is the 2 static IP address you can set depending on the floor.

2nd Floor: 10.118.0.140 netmask 255.255.252.0 gateway 10.118.0.1   
3rd Floor: 10.118.27.10 netmask 255.255.252.0 gateway 10.118.24.1   