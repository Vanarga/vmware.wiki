1. Create the VCSA Machine Certificate.
	- Create the VCSA Machine Certificate CSR.
	- Mint the VCSA Machine Certificate.
	- Create the Certificate files PEM File.

2. Create the VCSA VMDIR Certificate.
    - Create the VCSA VMDIR Certificate CSR.
    - Mint the VCSA VMDIR Certificate.
    - Create the Certificate PEM File.
	
3. Create the VCSA Solution User Certificates.
	- Create the VCSA Solution User vpxd Certificate CSR.
	- Create the VCSA Solution User vpxd-extension Certificate CSR.
	- Create the VCSA Solution User machine Certificate CSR.
	- Create the VCSA Solution User vsphere-webclient Certificate CSR.
	- Mint the VCSA Solution User vpxd Certificate.
	- Mint the VCSA Solution User vpxd-extension Certificate.
	- Mint the VCSA Solution User machine Certificate.
	- Mint the VCSA Solution User vsphere-webclient Certificate.
	- Create the VCSA Solution User vpxd Certificate PEM File.
	- Create the VCSA Solution User vpxd-extension Certificate PEM File.
	- Create the VCSA Solution User machine Certificate PEM File.
	- Create the VCSA Solution User vsphere-webclient Certificate PEM File.
	
4. Transfer the Certificates to the VCSA Node.
	- Copy the SSH public key Certificate to the VCSA Node in /root/ssl/id_vsphere.pub.
	- Copy the VCSA new_machine.cer to the VCSA Node in /root/ssl/new_machine.cer.
	- Copy the VCSA ssl_key.priv to the VCSA Node in /root/ssl/ssl_key.priv. (machine certificate private key)
	
	- Stop all services -	service-control --stop --all
	- Start vmafdd,vmdird, and vmca services.
	  * service-control --start vmafdd
	  * service-control --start vmdird
	  * service-control --start vmca