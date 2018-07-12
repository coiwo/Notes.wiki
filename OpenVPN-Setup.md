Welcome to the Notes wiki!
This section is for OpenVPN setup:

## Procedure:
Have a server, and a client machine.

## On server:
### 1.	Download openvpn with version 2.1.4 from http://build.openvpn.net/downloads/releases/
Note, the latest version did not work due to openssl was removed from openvpn installer package…
### 2.	Install openvpn-2.1.4-install.exe
### 3.	Setup your own CA and generating certificates and keys for an openvpn server and clients.
From C:\Program Files (x86)\OpenVPN\easy-rsa:
1)Run init-config
2)Find vars.bat, edit it to have valid KEY_COUNTRY, KEY_PROVINCE, KEY_CITY, KEY_ORG,
3)Run vars.bat
4)Run clean-all.bat
5)Run build-cat.bat, give a proper Common Name. (I used OpenVPN-CA)
6)Generate certificate & key for server: 
Build-key-server server
Note: put proper common name, I put server
7)Generate certificate & key for clients
Build-key client1
Note: put proper command name, I put cilent1
You can generate certs and keys for multiple clients.
### 4.	Generate Diffie Hellman parameters:
Build-dh
### 5.	Create configuration files for server and clients
Use config files under C:\Program Files (x86)\OpenVPN\sample-config
1)For server: server.ovpn
Edit the ca, cert, key, and dh parameters to point to the files you generated in the PKI section above.
        Other settings refer to the link in reference.
2)For client: client.ovpn
Edit the ca, cert, key  parameters to point to the files you generated in the PKI section above.
Edit the remote IP address and port of the openvpn server
Other settings refer to the link in reference.
### 6.Start the server: 
Openvpn server.ovpn

## On client:
### 1.	Start the client:
1)	On the client machine, download and install openvpn desktop client
2)	Copy the client.ovpn and its related key onto the client machine.
3)	Modify the client config file client.ovpn with updated key/certs etc directory info.
4)	Add OpenVPN Configuration file to the desktop Client
5)	Login with the user/password you setup the client key 
6)	Upon successful connection, I saw window like below:
 

So now, server assigned ip: 10.8.0.1, client assigned ip 10.8.0.6
And server and client were able to connect via the secure network and can ping each other.

Reference:
https://openvpn.net/index.php/open-source/documentation/howto.html#pki
http://help.unotelly.com/support/solutions/articles/184301-openvpn-desktop-client-setup-windows
