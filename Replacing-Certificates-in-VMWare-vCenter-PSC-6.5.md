Replacing certificates in vmware 6.5 vCenter and PSC.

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
	
	- Copy the CA certs to the VCSA.
	  * chain.cer Certificate to the VCSA Node in /root/ssl/chain.cer.
	  * root64.cer Certificate to the VCSA Node in /root/ssl/root64.cer.
	  * interm64.cer Certificate to the VCSA Node in /root/ssl/interm64.cer.
	  * interm264.cer Certificate to the VCSA Node in /root/ssl/interm264.cer.
	
	- Copy the VCSA Solution Certificates to the VCSA for all VCSA types (machine and vsphere-webclient).
	  * machine.cer Certificate to the VCSA Node in /root/solutioncerts/machine.cer.
	  * machine.priv Certificate to the VCSA Node in /root/solutioncerts/machine.priv.
	  * machine.cer Certificate to the VCSA Node in /root/solutioncerts/vsphere-webclient.cer.
	  * machine.priv Certificate to the VCSA Node in /root/solutioncerts/vsphere-webclient.priv.
		
	- Copy the VCSA Solution Certificates to the VCSA for the VCSA if it is not an standalone external PSC. (vpxd and vpxd-extension).
	  * machine.cer Certificate to the VCSA Node in /root/solutioncerts/vpxd.cer.
	  * machine.priv Certificate to the VCSA Node in /root/solutioncerts/vpxd.priv.
	  * machine.cer Certificate to the VCSA Node in /root/solutioncerts/vpxd-extension.cer.
	  * machine.priv Certificate to the VCSA Node in /root/solutioncerts/vpxd-extension.priv.
	
	- Add the SSH Public Key to the authorized keys.
	   * Create the .ssh folder -												mkdir /root/.ssh
	   * Set the .ssh folder permissions -									chmod 700 /root/.ssh
	   * Apend the public certificate to the Authorized key file -	cat /root/ssl/id_vsphere.pub >> /root/.ssh/authorized_keys
	   * Change the Authorized key file permissions - 				chmod 600 /root/.ssh/authorized_keys
		
	- Use dir-cli to change the VCSA root Certificates.
	  * echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/root64.cer
	  * echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/interm64.cer
	  * echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/interm264.cer
		
	- Add the Certificate chain to the TRUSTED_ROOTS of the PSC.
	  * echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store TRUSTED_ROOTS --alias chain.cer --cert /root/ssl/chain.cer
		
	- Retrieve the current VCSA Machine Certificate and save the thumbprint to a file.
	  * /usr/lib/vmware-vmafd/bin/vecs-cli entry getcert --store MACHINE_SSL_CERT --alias __MACHINE_CERT --output /root/ssl/old_machine.crt
	  * openssl x509 -in /root/ssl/old_machine.crt -noout -sha1 -fingerprint > /root/ssl/thumbprint.txt
		
	- Replace the VCSA Machine Certificate.
	  * echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store MACHINE_SSL_CERT --alias __MACHINE_CERT
	  * /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store MACHINE_SSL_CERT --alias __MACHINE_CERT --cert /root/ssl/new_machine.cer --key /root/ssl/ssl_key.priv

	- Replace the VCSA vsphere-webclient Solution Certificate
	  * echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vsphere-webclient --alias vsphere-webclient
	  * /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vsphere-webclient --alias vsphere-webclient --cert /root/solutioncerts/vsphere-webclient.cer --key /root/solutioncerts/vsphere-webclient.priv
		
	- Note: As of vSphere 6.5, the machine Solution Certificate no longer needs to be replaced. The VCSA will use the Non-Solution machine Certificate instead.
		
	- Replace the VCSA vpxd Solution Certificate. (Only need if the VCSA is not an External PSC)
	  * echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vpxd --alias vpxd
	  * /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vpxd --alias vpxd --cert /root/solutioncerts/vpxd.cer --key /root/solutioncerts/vpxd.priv
		
	- Replace the VCSA vpxd-extension Solution Certificate. (Only need if the VCSA is not an External PSC)		
	  * echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vpxd-extension --alias vpxd-extension
	  * /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vpxd-extension --alias vpxd-extension --cert /root/solutioncerts/vpxd-extension.cer --key /root/solutioncerts/vpxd-extension.priv

	- Updating the VCSA Solution Users.
	  * Get the VCSA machine id	- 		/usr/lib/vmware-vmafd/bin/vmafd-cli get-machine-id --server-name localhost
	     + Output shoud look like - 	51269036-21f5-4f9d-af67-c9f047b71bda
	  * Get the VCSA Certificate list -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service list
	     + Output should look like - 
				1.		machine-5dfa392d-55c7-48f9-b1cc-3bc0775ac20a
				2.		vsphere-webclient-5dfa392d-55c7-48f9-b1cc-3bc0775ac20a
				3.		machine-c9cd20ec-438c-464b-bbef-2bec2fe0b7fb
				4.		vsphere-webclient-c9cd20ec-438c-464b-bbef-2bec2fe0b7fb
				5.		machine-51269036-21f5-4f9d-af67-c9f047b71bda
				6.		vsphere-webclient-51269036-21f5-4f9d-af67-c9f047b71bda
				7.		vpxd-51269036-21f5-4f9d-af67-c9f047b71bda
				8.		vpxd-extension-51269036-21f5-4f9d-af67-c9f047b71bda
				9.		machine-95c3de0e-74fc-4bac-aa56-a37b793f4d9c
				10.	vsphere-webclient-95c3de0e-74fc-4bac-aa56-a37b793f4d9c
				11.	vpxd-95c3de0e-74fc-4bac-aa56-a37b793f4d9c
				12.	vpxd-extension-95c3de0e-74fc-4bac-aa56-a37b793f4d9c
	  * Filter the returned list from step b. so that you only have the Solution Users for the local instance. e.g.
	    + Output shoud look like - 
				machine-51269036-21f5-4f9d-af67-c9f047b71bda
				vsphere-webclient-51269036-21f5-4f9d-af67-c9f047b71bda
				vpxd-51269036-21f5-4f9d-af67-c9f047b71bda
				vpxd-extension-51269036-21f5-4f9d-af67-c9f047b71bda
	  * Update the vsphere-webclient Solution User -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vsphere-webclient-51269036-21f5-4f9d-af67-c9f047b71bd --cert /root/solutioncerts/vsphere-webclient.cer
	  * Note: As of vSphere 6.5, the machine Solution Certificate no longer needs to be replaced. The VCSA will use the Non-Solution machine Certificate instead. 
	  * Update the vpxd Solution User -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vpxd-51269036-21f5-4f9d-af67-c9f047b71bda --cert /root/solutioncerts/vpxd.cer"
	  * Update the vpxd-extension Solution User -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vpxd-extension-51269036-21f5-4f9d-af67-c9f047b71bda --cert /root/solutioncerts/vpxd-extension.cer
	  * Start all services - service-control --start --all --ignore

	- Replace EAM Solution User Cert.
	  * Get the vpxd-extension Certificate -	/usr/lib/vmware-vmafd/bin/vecs-cli entry getcert --store vpxd-extension --alias vpxd-extension --output /root/solutioncerts/vpxd-extension.crt
	  * Get the vpxd-extension Certificate key -	/usr/lib/vmware-vmafd/bin/vecs-cli entry getkey --store vpxd-extension --alias vpxd-extension --output /root/solutioncerts/vpxd-extension.key
	  * Update the EAM Solution Certificate -	/usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.vim.eam -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <hostname> -u administrator@<VCSA.SSODomainName> -p <SSOAdminPassword>
	  * Stop the vmware-eam service -	/usr/bin/service-control --stop vmware-eam
	  * Start the vmware-eam service -	/usr/bin/service-control --start vmware-eam

	- Update VAMI Certs on External PSC - /usr/lib/applmgmt/support/scripts/postinstallscripts/setup-webserver.sh
	
	- Refresh Update Manager Certificates.
	  * Refresh the Update Manager Certificates - /usr/lib/vmware-updatemgr/bin/updatemgr-util refresh-certs
      * Register the VC with Update Manager -	/usr/lib/vmware-updatemgr/bin/updatemgr-util register-vc
		
	- Register new certificates with VMWare Lookup Service - KB2121701 and KB2121689 - Note: In the command below, thumbprint is what you save in /root/ssl/thumbprint.txt above (the VC thumbprint) - SHA1 Fingerprint=86:72:05:D6:4D:15:C5:31:3A:83:3A:02:A4:79:0C:5F:FB:AF:EE:7A
	  * python /usr/lib/vmidentity/tools/scripts/ls_update_certs.py --url https://<hostname>/lookupservice/sdk --fingerprint <thumbprint> --certfile /root/ssl/new_machine.crt --user administrator@<VCSA.SSODomainName> --password <SSOAdminPassword>
	
	- If the VCSA vCenter does not have an embedded PSC Register its Machine Certificate with the External PSC.
	  * SCP the new vCenter machine certificate to the external PSC and register it with the VMWare Lookup Service via SSH.
	  * Make a copy of the VC new_machine.crt and name it new_<VC_Hostname>_machine.crt.
	  * Copy new_<VC_Hostname>_machine.crt to the external PSC and place it in /root/ssl/ folder.
	  * Update the lookup service certificate for the Virtual Center -	python /usr/lib/vmidentity/tools/scripts/ls_update_certs.py --url https://<Psc_Hostname>/lookupservice/sdk --fingerprint <vc_thumbprint> --certfile /root/ssl/new_<vc_hostname>_machine.crt --user administrator@<SSODomainName> --password <SSOAdminPass>
		
5. Configure Autodeploy and replace the solution user certificates, and update the thumbprint to the new machine ssl thumbprint - https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2000988
	- Configure Autodeploy to automatic start and start the service.
	  * Set the Autodeploy Start type -	/usr/lib/vmware-vmon/vmon-cli --update rbd --starttype AUTOMATIC
	  * Restart the Autodeploy Service -	/usr/lib/vmware-vmon/vmon-cli --restart rbd
	- Replace the solution user cert for Autodeploy.
	  * /usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.rbd -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <vc_hostname> -u administrator@<SSODomainName> -p <SSOAdminPass>
	- Configure imagebuilder and start the service.
	  * Set the Imagebuilder Start type -	/usr/lib/vmware-vmon/vmon-cli --update imagebuilder --starttype AUTOMATIC
	  * Restart the Imagebuilder Service -	/usr/lib/vmware-vmon/vmon-cli --restart imagebuilder
	- Replace the imagebuilder solution user cert.
	  * /usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.imagebuilder -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <vc_hostname> -u administrator@<SSODomainName> -p <SSOAdminPass>
	- Get the new machine cert thumbprint.
	  * openssl x509 -in /root/ssl/new_machine.crt -noout -sha1 -fingerprint
	  * Stop the autodeploy service -	/usr/bin/service-control --stop vmware-rbd-watchdog
	  * Replace the autodeploy thumbprint - autodeploy-register -R -a <vc_Hostname> -u Administrator@<SSODomainName> -w <SSOAdminPass> -s "/etc/vmware-rbd/autodeploy-setup.xml" -f -T <new_thumbprint>
	  * Start the autodeploy service - /usr/bin/service-control --start vmware-rbd-watchdog
		
6.	Replace VCSA Authorization Proxy Server Certificates
	* Create the VCSA Authorization Proxy Certificate CSR.
	* Mint the VCSA Authorization Proxy Certificate.
	* Copy the autproxy.crt to the VCSA in /var/lib/vmware/vmcam/ssl/authproxy.crt.
	* Copy the authproxy.priv private key to /var/lib/vmware/vmcam/ssl/authproxy.key.
	* Set the Authorization Proxy service starttype to Automatic - /usr/lib/vmware-vmon/vmon-cli --update vmcam --starttype AUTOMATIC
	* Restart the Authorization Proxy service - /usr/lib/vmware-vmon/vmon-cli --restart vmcam
	* Unregister the Authorization Proxy Server - /usr/lib/vmware-vmcam/bin/camregister --unregister -a <vc_hostname> -u Administrator@<SSODomainName> -p <SSOAdminPass>
	* Stop the Authorization Proxy Service -	/usr/bin/service-control --stop vmcam
	* Backup the old Authorization Proxy Service Certificate -	mv /var/lib/vmware/vmcam/ssl/rui.crt /var/lib/vmware/vmcam/ssl/rui.crt.bak
	* Backup the old Authorization Proxy Service Certificate Key -	mv /var/lib/vmware/vmcam/ssl/rui.key /var/lib/vmware/vmcam/ssl/rui.key.bak
	* Rename the new Certificate for the Authorization Proxy -	mv /var/lib/vmware/vmcam/ssl/authproxy.crt /var/lib/vmware/vmcam/ssl/rui.crt
	* Rename the new Certificate key for the Authorization Proxy -	mv /var/lib/vmware/vmcam/ssl/authproxy.key /var/lib/vmware/vmcam/ssl/rui.key
	* Change the Authorization Proxy Certificate Permissions -	chmod 600 /var/lib/vmware/vmcam/ssl/rui.cr
	* Change the Authorization Proxy Certificate key Permissions -	chmod 600 /var/lib/vmware/vmcam/ssl/rui.key
	* Restart the Authorization Proxy service - /usr/lib/vmware-vmon/vmon-cli --restart vmcam
	* Register the VC with the Authorization Proxy Service - /usr/lib/vmware-vmcam/bin/camregister --register -a <vc_hostname> -u Administrator@<SSODomainName> -p <SSOAdminPass> -c /var/lib/vmware/vmcam/ssl/rui.crt -k /var/lib/vmware/vmcam/ssl/rui.key