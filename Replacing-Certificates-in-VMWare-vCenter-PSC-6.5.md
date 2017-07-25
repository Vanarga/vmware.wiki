1. Create the VCSA Machine Certificate.
   * Create the VCSA Machine Certificate CSR.
   * Mint the VCSA Machine Certificate.
   * Create the Certificate files PEM File.


II. Create the VCSA VMDIR Certificate.
	1.	Create the VCSA VMDIR Certificate CSR.
	2.	Mint the VCSA VMDIR Certificate.
	3.	Create the Certificate PEM File.
	
III. Create the VCSA Solution User Certificates.
	1.	Create the VCSA Solution User vpxd Certificate CSR.
	2.	Create the VCSA Solution User vpxd-extension Certificate CSR.
	3.	Create the VCSA Solution User machine Certificate CSR.
	4.	Create the VCSA Solution User vsphere-webclient Certificate CSR.
	5.	Mint the VCSA Solution User vpxd Certificate.
	6.	Mint the VCSA Solution User vpxd-extension Certificate.
	7.	Mint the VCSA Solution User machine Certificate.
	8.	Mint the VCSA Solution User vsphere-webclient Certificate.
	9.	Create the VCSA Solution User vpxd Certificate PEM File.
	10.	Create the VCSA Solution User vpxd-extension Certificate PEM File.
	11.	Create the VCSA Solution User machine Certificate PEM File.
	12.	Create the VCSA Solution User vsphere-webclient Certificate PEM File.
	
IV. Transfer the Certificates to the VCSA Node.
	1.	Copy the SSH public key Certificate to the VCSA Node in /root/ssl/id_vsphere.pub.
	2.	Copy the VCSA new_machine.cer to the VCSA Node in /root/ssl/new_machine.cer.
	3.	Copy the VCSA ssl_key.priv to the VCSA Node in /root/ssl/ssl_key.priv. (machine certificate private key)
	
	4. 	Stop all services -	service-control --stop --all
	5.	Start vmafdd,vmdird, and vmca services.
		a.	service-control --start vmafdd
		b.	service-control --start vmdird
		c.	service-control --start vmca
	
	6.	Copy the CA certs to the VCSA.
		a.	chain.cer Certificate to the VCSA Node in /root/ssl/chain.cer.
		b.	root64.cer Certificate to the VCSA Node in /root/ssl/root64.cer.
		c.	interm64.cer Certificate to the VCSA Node in /root/ssl/interm64.cer.
		d.	interm264.cer Certificate to the VCSA Node in /root/ssl/interm264.cer.
	
	7.	Copy the VCSA Solution Certificates to the VCSA for all VCSA types (machine and vsphere-webclient).
		a.	machine.cer Certificate to the VCSA Node in /root/solutioncerts/machine.cer.
		b.	machine.priv Certificate to the VCSA Node in /root/solutioncerts/machine.priv.
		c.	machine.cer Certificate to the VCSA Node in /root/solutioncerts/vsphere-webclient.cer.
		d.	machine.priv Certificate to the VCSA Node in /root/solutioncerts/vsphere-webclient.priv.
		
	8.	Copy the VCSA Solution Certificates to the VCSA for the VCSA if it is not an standalone external PSC. (vpxd and vpxd-extension).
		a.	machine.cer Certificate to the VCSA Node in /root/solutioncerts/vpxd.cer.
		b.	machine.priv Certificate to the VCSA Node in /root/solutioncerts/vpxd.priv.
		c.	machine.cer Certificate to the VCSA Node in /root/solutioncerts/vpxd-extension.cer.
		d.	machine.priv Certificate to the VCSA Node in /root/solutioncerts/vpxd-extension.priv.
	
	9.	Add the SSH Public Key to the authorized keys.
		a.	Create the .ssh folder -												mkdir /root/.ssh
		b.	Set the .ssh folder permissions -									chmod 700 /root/.ssh
		c.	Apend the public certificate to the Authorized key file -	cat /root/ssl/id_vsphere.pub >> /root/.ssh/authorized_keys
		d.	Change the Authorized key file permissions - 					chmod 600 /root/.ssh/authorized_keys
		
	10.	Use dir-cli to change the VCSA root Certificates.
		a.	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/root64.cer
		b.	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/interm64.cer
		c.	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/interm264.cer
		
	11. Add the Certificate chain to the TRUSTED_ROOTS of the PSC.
		a.	echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store TRUSTED_ROOTS --alias chain.cer --cert /root/ssl/chain.cer
		
	12. Retrieve the current VCSA Machine Certificate and save the thumbprint to a file.
		a. /usr/lib/vmware-vmafd/bin/vecs-cli entry getcert --store MACHINE_SSL_CERT --alias __MACHINE_CERT --output /root/ssl/old_machine.crt
		b.	openssl x509 -in /root/ssl/old_machine.crt -noout -sha1 -fingerprint > /root/ssl/thumbprint.txt
		
	13. Replace the VCSA Machine Certificate.
		a.	echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store MACHINE_SSL_CERT --alias __MACHINE_CERT
		b. /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store MACHINE_SSL_CERT --alias __MACHINE_CERT --cert /root/ssl/new_machine.cer --key /root/ssl/ssl_key.priv

	14.	Replace the VCSA vsphere-webclient Solution Certificate
		a.	echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vsphere-webclient --alias vsphere-webclient
		b. /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vsphere-webclient --alias vsphere-webclient --cert /root/solutioncerts/vsphere-webclient.cer --key /root/solutioncerts/vsphere-webclient.priv
		
	15.	Note: As of vSphere 6.5, the machine Solution Certificate no longer needs to be replaced. The VCSA will use the Non-Solution machine Certificate instead.
		
	16.	Replace the VCSA vpxd Solution Certificate. (Only need if the VCSA is not an External PSC)
		a.	echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vpxd --alias vpxd
		b.	/usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vpxd --alias vpxd --cert /root/solutioncerts/vpxd.cer --key /root/solutioncerts/vpxd.priv
		
	17.	Replace the VCSA vpxd-extension Solution Certificate. (Only need if the VCSA is not an External PSC)		
		a.	echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vpxd-extension --alias vpxd-extension
		b.	/usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vpxd-extension --alias vpxd-extension --cert /root/solutioncerts/vpxd-extension.cer --key /root/solutioncerts/vpxd-extension.priv

	18.	Updating the VCSA Solution Users.
		a.	Get the VCSA machine id	- 		/usr/lib/vmware-vmafd/bin/vmafd-cli get-machine-id --server-name localhost
			i. Output shoud look like - 	51269036-21f5-4f9d-af67-c9f047b71bda
		b.	Get the VCSA Certificate list -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service list
			i. Output should look like - 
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
		c.	Filter the returned list from step b. so that you only have the Solution Users for the local instance. e.g.
			i. Output shoud look like - 
				machine-51269036-21f5-4f9d-af67-c9f047b71bda
				vsphere-webclient-51269036-21f5-4f9d-af67-c9f047b71bda
				vpxd-51269036-21f5-4f9d-af67-c9f047b71bda
				vpxd-extension-51269036-21f5-4f9d-af67-c9f047b71bda
		d. Update the vsphere-webclient Solution User -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vsphere-webclient-51269036-21f5-4f9d-af67-c9f047b71bd --cert /root/solutioncerts/vsphere-webclient.cer
		e. Note: As of vSphere 6.5, the machine Solution Certificate no longer needs to be replaced. The VCSA will use the Non-Solution machine Certificate instead. 
		f.	Update the vpxd Solution User -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vpxd-51269036-21f5-4f9d-af67-c9f047b71bda --cert /root/solutioncerts/vpxd.cer"
		g.	Update the vpxd-extension Solution User -	echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vpxd-extension-51269036-21f5-4f9d-af67-c9f047b71bda --cert /root/solutioncerts/vpxd-extension.cer
		h. Start all services - service-control --start --all --ignore

	19.	Replace EAM Solution User Cert.
		a. Get the vpxd-extension Certificate -	/usr/lib/vmware-vmafd/bin/vecs-cli entry getcert --store vpxd-extension --alias vpxd-extension --output /root/solutioncerts/vpxd-extension.crt
		b.	Get the vpxd-extension Certificate key -	/usr/lib/vmware-vmafd/bin/vecs-cli entry getkey --store vpxd-extension --alias vpxd-extension --output /root/solutioncerts/vpxd-extension.key
		c.	Update the EAM Solution Certificate -	/usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.vim.eam -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <hostname> -u administrator@<VCSA.SSODomainName> -p <SSOAdminPassword>
		d.	Stop the vmware-eam service -	/usr/bin/service-control --stop vmware-eam
		e.	Start the vmware-eam service -	/usr/bin/service-control --start vmware-eam

	20. Update VAMI Certs on External PSC - /usr/lib/applmgmt/support/scripts/postinstallscripts/setup-webserver.sh
	
	21. Refresh Update Manager Certificates.
		a.	Refresh the Update Manager Certificates - /usr/lib/vmware-updatemgr/bin/updatemgr-util refresh-certs
    	b.	Register the VC with Update Manager -	/usr/lib/vmware-updatemgr/bin/updatemgr-util register-vc
		
	22.	Register new certificates with VMWare Lookup Service - KB2121701 and KB2121689 - Note: In the command below, thumbprint is what you save in /root/ssl/thumbprint.txt above (the VC thumbprint) - SHA1 Fingerprint=86:72:05:D6:4D:15:C5:31:3A:83:3A:02:A4:79:0C:5F:FB:AF:EE:7A
		a.	python /usr/lib/vmidentity/tools/scripts/ls_update_certs.py --url https://<hostname>/lookupservice/sdk --fingerprint <thumbprint> --certfile /root/ssl/new_machine.crt --user administrator@<VCSA.SSODomainName> --password <SSOAdminPassword>
	
	23.	If the VCSA vCenter does not have an embedded PSC Register its Machine Certificate with the External PSC.
		a. SCP the new vCenter machine certificate to the external PSC and register it with the VMWare Lookup Service via SSH.
		b.	Make a copy of the VC new_machine.crt and name it new_<VC_Hostname>_machine.crt.
		c.	Copy new_<VC_Hostname>_machine.crt to the external PSC and place it in /root/ssl/ folder.
		D.	Update the lookup service certificate for the Virtual Center -	python /usr/lib/vmidentity/tools/scripts/ls_update_certs.py --url https://<Psc_Hostname>/lookupservice/sdk --fingerprint <vc_thumbprint> --certfile /root/ssl/new_<vc_hostname>_machine.crt --user administrator@<SSODomainName> --password <SSOAdminPass>
		
V.	Configure Autodeploy and replace the solution user certificates, and update the thumbprint to the new machine ssl thumbprint - https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2000988
	1.	Configure Autodeploy to automatic start and start the service.
		a.	Set the Autodeploy Start type -	/usr/lib/vmware-vmon/vmon-cli --update rbd --starttype AUTOMATIC
		b.	Restart the Autodeploy Service -	/usr/lib/vmware-vmon/vmon-cli --restart rbd
	2.	Replace the solution user cert for Autodeploy.
		a.	/usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.rbd -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <vc_hostname> -u administrator@<SSODomainName> -p <SSOAdminPass>
	3.	Configure imagebuilder and start the service.
		a.	Set the Imagebuilder Start type -	/usr/lib/vmware-vmon/vmon-cli --update imagebuilder --starttype AUTOMATIC
		b.	Restart the Imagebuilder Service -	/usr/lib/vmware-vmon/vmon-cli --restart imagebuilder
	4.	Replace the imagebuilder solution user cert.
		a. /usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.imagebuilder -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <vc_hostname> -u administrator@<SSODomainName> -p <SSOAdminPass>
	5.	Get the new machine cert thumbprint.
		a.	openssl x509 -in /root/ssl/new_machine.crt -noout -sha1 -fingerprint
		b.	Stop the autodeploy service -	/usr/bin/service-control --stop vmware-rbd-watchdog
		c.	Replace the autodeploy thumbprint - autodeploy-register -R -a <vc_Hostname> -u Administrator@<SSODomainName> -w <SSOAdminPass> -s "/etc/vmware-rbd/autodeploy-setup.xml" -f -T <new_thumbprint>
		d. Start the autodeploy service - /usr/bin/service-control --start vmware-rbd-watchdog
		
VI.	Replace VCSA Authorization Proxy Server Certificates
	1.	Create the VCSA Authorization Proxy Certificate CSR.
	2.	Mint the VCSA Authorization Proxy Certificate.
	3.	Copy the autproxy.crt to the VCSA in /var/lib/vmware/vmcam/ssl/authproxy.crt.
	4.	Copy the authproxy.priv private key to /var/lib/vmware/vmcam/ssl/authproxy.key.
	5.	Set the Authorization Proxy service starttype to Automatic - /usr/lib/vmware-vmon/vmon-cli --update vmcam --starttype AUTOMATIC
	6.	Restart the Authorization Proxy service - /usr/lib/vmware-vmon/vmon-cli --restart vmcam
	7.	Unregister the Authorization Proxy Server - /usr/lib/vmware-vmcam/bin/camregister --unregister -a <vc_hostname> -u Administrator@<SSODomainName> -p <SSOAdminPass>
	8.	Stop the Authorization Proxy Service -	/usr/bin/service-control --stop vmcam
	9.	Backup the old Authorization Proxy Service Certificate -	mv /var/lib/vmware/vmcam/ssl/rui.crt /var/lib/vmware/vmcam/ssl/rui.crt.bak
	10.	Backup the old Authorization Proxy Service Certificate Key -	mv /var/lib/vmware/vmcam/ssl/rui.key /var/lib/vmware/vmcam/ssl/rui.key.bak
	11.	Rename the new Certificate for the Authorization Proxy -	mv /var/lib/vmware/vmcam/ssl/authproxy.crt /var/lib/vmware/vmcam/ssl/rui.crt
	12.	Rename the new Certificate key for the Authorization Proxy -	mv /var/lib/vmware/vmcam/ssl/authproxy.key /var/lib/vmware/vmcam/ssl/rui.key
	13.	Change the Authorization Proxy Certificate Permissions -	chmod 600 /var/lib/vmware/vmcam/ssl/rui.cr
	14.	Change the Authorization Proxy Certificate key Permissions -	chmod 600 /var/lib/vmware/vmcam/ssl/rui.key
	15.	Restart the Authorization Proxy service - /usr/lib/vmware-vmon/vmon-cli --restart vmcam
	16.	Register the VC with the Authorization Proxy Service - /usr/lib/vmware-vmcam/bin/camregister --register -a <vc_hostname> -u Administrator@<SSODomainName> -p <SSOAdminPass> -c /var/lib/vmware/vmcam/ssl/rui.crt -k /var/lib/vmware/vmcam/ssl/rui.key