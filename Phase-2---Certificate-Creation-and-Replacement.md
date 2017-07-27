# Phase 2 - Certificate Creation and Replacement #
  
In phase 2, the script generates and replaces all the certificates for all the Nodes in the SSO domain. The process it goes through is detailed below. The Script automates everything starting at Creating the CSR. You still need to create the template manually.
  
**All Certificates must be base-64 encoded. It should only contain the certificate, not a full chain.**
Submit a certificate request by using a base-64-encoded CMC or PKCS #10 file, or submit a renewal request by using a base-64-encoded PKCS #7 file.
  
## Certificates: ##
  - Root64 - Root CA certificate
  - Interm64 - 1st Intermediate CA certificate (only required if it exists)
  - Interm264 - 2nd Intermediate CA certificate (only required if it exists)
  - Chain - Chain certificate. (only required if you have intermediate CAs.)
  - machine certificate - all nodes
  - VMDIR certificate - all nodes  
### Solution certificates ###
  - machine - no longer needed on vSphere 6.5 (now uses the machine certificate above)
  - vsphere-webclient - all nodes
  - vpxd - vcenter only
  - vpxd-extention - vcenter only

## Certificate Template ##

**vSphere 6.0 Certificate Template**

**Machine SSL and Solution User Certificates**

  - Login to your issuing CA and launch the Certificate Authority MMC snap-in.
  - Locate the Certificate Templates folder, right click, and select Manage.
  - Locate the “Web Server” template, right click, and duplicate it.
  - Click on the General tab and name it “vSphere6.0”.
  - Click on the Extension tab, click on Application Policies, then Edit. Remove Server Authentication and click OK.
  - Select Key Usage, then click on Edit. Check the box next to nonrepudiation and click OK.
  - Click on Subject name tab. Ensure that “Supply in the request” is selected.
  - Click on the Compatibility tab and ensure the Windows server 2003 is selected for both options. Even if you are running a newer CA, don’t select later CA options.
  - Close the Certificate Templates console window, right click on Certificate Templates, select New, then Certificate Template to Issue. Find the vSphere6.0 template and select it. Click OK

## Downloading the Root Certificates ##
  - Open a blank MMC, then add the Certificates snap-in for the Computer account.
  - Navigate to the “Intermediate Certification Authorities” folder and open the Certificates folder. If you don’t see your CAs there, poke around in the other folders until you find them.
  - Find the certificate authorities for your environment. Right click on each one, and export as a base-64 encoded x.509 certificate. Save the root certificate as **C:\certs\root64.cer**. 
    * Save the first subordinate certificate (if applicable) as **C:\certs\interm64.cer**.
    * If you have a second subordinate, save that certificate as **C:\certs\interm264.cer**.

## Create the Chain Certificate ##
Open notepad and paste in the certificates in the following order.
  1. 2nd Intermediate Root certificate. \<if it exists, otherwise skip to step 2\>
  1. 1st Intermediate Root certificate. \<if it exists, otherwise skip to step 3\>
  1. Root CA certificate.

## Create the CSR ##

[ req ]  
default_md = sha512  
default_bits = 2048  
default_keyfile = rui.key  
distinguished_name = req_distinguished_name  
encrypt_key = no  
prompt = no  
string_mask = nombstr  
req_extensions = v3_req  
  
[ v3_req ]  
basicConstraints = CA:FALSE  
keyUsage = digitalSignature, keyEncipherment, nonRepudiation  
subjectAltName = IP:\<Node IP\>,DNS:\<FQDN\>,DNS:\<Hostname not FQDN\>  
  
[ req_distinguished_name ]  
countryName = US  
stateOrProvinceName = WA  
localityName = Seattle  
0.organizationName = \<Company Name\>  
organizationalUnitName = \<Department Name\>  
commonName = \<Node FQDN\> or \<Solution Cert e.g. machine + Node FQDN\>  
  
## Mint the Certificate ##
`certreq.exe -submit -attrib CertificateTemplate:vSphere6.0 -config <fqdn of issuing certificate authority>\<Certification Authority Name> -f <CSR File Path> <Certificate File Path>`

## Create the PEM File ##
open notepad and paste the entire contents of the .crt file in to it.  
paste the entire contents of the chain certificate file under it and save it as .cer  

## Copying the certificates to the node. ##

**Copy the following certificates to the node.**  
 
Destination on node for following files: **/root/ssl/**  
  - Root64.cer
  - Interm64.cer
  - Interm264.cer
  - chain.cer
 
Destination on node for following files: **/root/solutioncerts/**  
  - new_machine.cer
  - new_machine.priv
  - vsphere-webclient.cer
  - vsphere-webclient.priv
  - vpxd.cer
  - vpxd.priv
  - vpxd-extension.cer
  - vpxd-extension.priv
  - VMDir.cer
  - VMDir.priv
  
## Create a putty public/private key pair and copy it to the node. ##
  - Open PuttyGen.
  - Under parameters select SSH-2 RSA.
  - Change the Number of bits generated key to 2048.
  - Click Generate.
  - Wiggle the mouse until it finishes.
  - Click Save private key.
  - Click yes when saving the private key without a passphrase.
  - Save the file as **id_private.ppk**
  - Select all the characters in the Public key for pasting into OpenSSH authorized_keys file box.
  - Copy and save that in to a blank text document.
  - Save it as **id_vsphere.pub**  

Copy the id_vsphere.pub file to the node.  
  - Add the SSH Public Key to the authorized keys.
    * Create the .ssh folder. `mkdir /root/.ssh`
    * Set the .ssh folder permissions. `chmod 700 /root/.ssh`
    * Append the public certificate to the Authorized key file. 
      + `cat /root/ssl/id_vsphere.pub >> /root/.ssh/authorized_keys`
    * Change the Authorized key file permissions.
      + `chmod 600 /root/.ssh/authorized_keys`

**Stop all services**  
`service-control --stop --all`  
  
**Start vmafdd, vmdird, and vmca services.**  
  
`service-control --start vmafdd`  
`service-control --start vmdird`  
`service-control --start vmca`  
  
**Add your Trusted Root and all intermediate Certificates to the node.**  
  - Use dir-cli to change the VCSA root Certificates.
    * `echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/root64.cer`
    * `echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/interm64.cer`
    * `echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli trustedcert publish --cert /root/ssl/interm264.cer`

  - Add certificate chain to TRUSTED_ROOTS of the PSC for ESXi Cert Replacement.  
    * `echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry create --store TRUSTED_ROOTS --alias chain.cer --cert /root/ssl/chain.cer`
  
  - Retrieve the current VCSA Machine Certificate and save the thumbprint to a file.
    * `/usr/lib/vmware-vmafd/bin/vecs-cli entry getcert --store MACHINE_SSL_CERT --alias __MACHINE_CERT --output /root/ssl/old_machine.crt`
    * `openssl x509 -in /root/ssl/old_machine.crt -noout -sha1 -fingerprint > /root/ssl/thumbprint.txt`
  
  - Replace the machine cert with the CA Minted machine cert.  
	  * `echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store MACHINE_SSL_CERT --alias __MACHINE_CERT`
	  * `/usr/lib/vmware-vmafd/bin/vecs-cli entry create --store MACHINE_SSL_CERT --alias __MACHINE_CERT --cert /root/ssl/new_machine.cer --key /root/ssl/ssl_key.priv`
  
  - Replace the vsphere-webclient solution certificate.  
	  * `echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vsphere-webclient --alias vsphere-webclient`
	  * `/usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vsphere-webclient --alias vsphere-webclient --cert /root/solutioncerts/vsphere-webclient.cer --key /root/solutioncerts/vsphere-webclient.priv`

	- **Note:** As of vSphere 6.5, the machine Solution Certificate no longer needs to be replaced. The VCSA will use the Non-Solution machine Certificate instead.
		
  - Replace the vpxd solution certificate. - Not needed on external PSC.  
	  * `echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vpxd --alias vpxd`
	  * `/usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vpxd --alias vpxd --cert /root/solutioncerts/vpxd.cer --key /root/solutioncerts/vpxd.priv`
	  
  - Replace the vpxd-extention solution certificate. - Not needed on external PSC.  
	  * `echo Y | /usr/lib/vmware-vmafd/bin/vecs-cli entry delete --store vpxd-extension --alias vpxd-extension`
	  * `/usr/lib/vmware-vmafd/bin/vecs-cli entry create --store vpxd-extension --alias vpxd-extension --cert /root/solutioncerts/vpxd-extension.cer --key /root/solutioncerts/vpxd-extension.priv`
 
## Updating the VCSA Solution Users. ##  
### Retrieve unique key list relevant to the server ###
   - **Get the machine id for the node:**  
      * `/usr/lib/vmware-vmafd/bin/vmafd-cli get-machine-id --server-name localhost`   
        + **d00f3abf-27f7-433b-96fb-ab7bba26273a**
  	
   - **Get the certificate list for the node:**  
      * `/usr/lib/vmware-vmafd/bin/dir-cli service list`
         + **machine-74e4fdb8-b9cc-4c14-b755-8a88cb1f5950**
         + **vsphere-webclient-74e4fdb8-b9cc-4c14-b755-8a88cb1f5950**
         + **machine-0e5c88d1-d418-4db6-9497-395fbb371b46**
         + **vsphere-webclient-0e5c88d1-d418-4db6-9497-395fbb371b46**
         + **machine-d00f3abf-27f7-433b-96fb-ab7bba26273a**
         + **vsphere-webclient-d00f3abf-27f7-433b-96fb-ab7bba26273a**
         + **vpxd-d00f3abf-27f7-433b-96fb-ab7bba26273a**
         + **vpxd-extension-d00f3abf-27f7-433b-96fb-ab7bba26273a**
         + **machine-1359447f-3884-44b8-87fe-f4467077edb5**
         + **vsphere-webclient-1359447f-3884-44b8-87fe-f4467077edb5**
         + **vpxd-1359447f-3884-44b8-87fe-f4467077edb5**
         + **vpxd-extension-1359447f-3884-44b8-87fe-f4467077edb5**
  
	  * Filter the returned list from the previous step, so that you only have the Solution Users for the local instance. e.g.
	    + Output should look like: 
		   - **machine-d00f3abf-27f7-433b-96fb-ab7bba26273a**
		   - **vsphere-webclient-d00f3abf-27f7-433b-96fb-ab7bba26273a**
		   - **vpxd-d00f3abf-27f7-433b-96fb-ab7bba26273a**
		   - **vpxd-extension-d00f3abf-27f7-433b-96fb-ab7bba26273a**
		
	  * Update the vsphere-webclient Solution User Certificate
	     + `echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vsphere-webclient-51269036-21f5-4f9d-af67-c9f047b71bd --cert /root/solutioncerts/vsphere-webclient.cer`
	  * **Note:** As of vSphere 6.5, the machine Solution Certificate no longer needs to be replaced. The VCSA will use the Non-Solution machine Certificate instead. 
	  * Update the vpxd Solution User Certificate  
	     + `echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vpxd-51269036-21f5-4f9d-af67-c9f047b71bda --cert /root/solutioncerts/vpxd.cer`
	  * Update the vpxd-extension Solution User Certificate
	     + `echo <SSOAdminPassword> | /usr/lib/vmware-vmafd/bin/dir-cli service update --name vpxd-extension-51269036-21f5-4f9d-af67-c9f047b71bda --cert /root/solutioncerts/vpxd-extension.cer`
	  * Start all services - `service-control --start --all --ignore`
  
## Replace EAM Solution User Cert - Only if not an external PSC. ##
  - Get the vpxd-extension Certificate
       * `/usr/lib/vmware-vmafd/bin/vecs-cli entry getcert --store vpxd-extension --alias vpxd-extension --output /root/solutioncerts/vpxd-extension.crt`
  - Get the vpxd-extension Certificate key
       * `/usr/lib/vmware-vmafd/bin/vecs-cli entry getkey --store vpxd-extension --alias vpxd-extension --output /root/solutioncerts/vpxd-extension.key`
  - Update the EAM Solution Certificate
       * `/usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.vim.eam -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <hostname> -u administrator@<SSODomainName> -p <SSOAdminPassword>`
  - Stop the vmware-eam service
       * `/usr/bin/service-control --stop vmware-eam`
  - Start the vmware-eam service
       * `/usr/bin/service-control --start vmware-eam`

  - Update VAMI Certs on External PSC
	  * `/usr/lib/applmgmt/support/scripts/postinstallscripts/setup-webserver.sh`
	
  - Refresh Update Manager Certificates.
	  * Refresh the Update Manager Certificates.
	     + `/usr/lib/vmware-updatemgr/bin/updatemgr-util refresh-certs`
      * Register the VC with Update Manager.
	     + `/usr/lib/vmware-updatemgr/bin/updatemgr-util register-vc`
	  
  - Register new certificates with VMWare Lookup Service - KB2121701 and KB2121689  
	  **Note:** In the command below, thumbprint is the bold text part of what you save in /root/ssl/thumbprint.txt above (the VC thumbprint).    
          If the output is
          `SHA1 Fingerprint=86:72:05:D6:4D:15:C5:31:3A:83:3A:02:A4:79:0C:5F:FB:AF:EE:7A`    
          Then the thumbprint is: **86:72:05:D6:4D:15:C5:31:3A:83:3A:02:A4:79:0C:5F:FB:AF:EE:7A**  
    * `python /usr/lib/vmidentity/tools/scripts/ls_update_certs.py --url https://<hostname>/lookupservice/sdk --fingerprint <thumbprint> --certfile /root/ssl/new_machine.crt --user administrator@<SSODomainName> --password <SSOAdminPassword>`
	
	- If the VCSA vCenter does not have an embedded PSC Register its Machine Certificate with the External PSC.
	  * SCP the new vCenter machine certificate to the external PSC and register it with the VMWare Lookup Service via SSH.
	  * Make a copy of the VC new_machine.crt and name it new_<VC_Hostname>_machine.crt.
	  * Copy new_<VC_Hostname>_machine.crt to the external PSC and place it in **/root/ssl/** folder.
	  * Update the lookup service certificate for the Virtual Center  
	    + `python /usr/lib/vmidentity/tools/scripts/ls_update_certs.py --url https://<Psc_Hostname>/lookupservice/sdk --fingerprint <vc_thumbprint> --certfile /root/ssl/new_<vc_hostname>_machine.crt --user administrator@<SSODomainName> --password <SSOAdminPass>`
	  
5. Configure Autodeploy and replace the solution user certificates, and update the thumbprint to the new machine ssl thumbprint  
    https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2000988  
	- Configure Autodeploy to automatic start and start the service.
	  * Set the Autodeploy Start type.
	     + `/usr/lib/vmware-vmon/vmon-cli --update rbd --starttype AUTOMATIC`
	  * Restart the Autodeploy Service.
	     + `/usr/lib/vmware-vmon/vmon-cli --restart rbd`
	- Replace the solution user cert for Autodeploy.
	  * `/usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.rbd -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <vc_hostname> -u administrator@<SSODomainName> -p <SSOAdminPass>`
	- Configure imagebuilder and start the service.
	  * Set the Imagebuilder Start type.
	     + `/usr/lib/vmware-vmon/vmon-cli --update imagebuilder --starttype AUTOMATIC`
	  * Restart the Imagebuilder Service.
	     + `/usr/lib/vmware-vmon/vmon-cli --restart imagebuilder`
	- Replace the imagebuilder solution user cert.
	  * `/usr/bin/python /usr/lib/vmware-vpx/scripts/updateExtensionCertInVC.py -e com.vmware.imagebuilder -c /root/solutioncerts/vpxd-extension.crt -k /root/solutioncerts/vpxd-extension.key -s <vc_hostname> -u administrator@<SSODomainName> -p <SSOAdminPass>`
	- Get the new machine cert thumbprint.
	  * `openssl x509 -in /root/ssl/new_machine.crt -noout -sha1 -fingerprint`
	- Stop the autodeploy service  
      * `/usr/bin/service-control --stop vmware-rbd-watchdog`
	- Replace the autodeploy thumbprint  
      * `autodeploy-register -R -a <vc_Hostname> -u Administrator@<SSODomainName> -w <SSOAdminPass> -s "/etc/vmware-rbd/autodeploy-setup.xml" -f -T <new_thumbprint>`
	- Start the autodeploy service  
      * `/usr/bin/service-control --start vmware-rbd-watchdog`
		
6.	Replace VCSA Authorization Proxy Server Certificates
	- Create the VCSA Authorization Proxy Certificate CSR.
	- Mint the VCSA Authorization Proxy Certificate.
	- Copy the autproxy.crt to the VCSA in **/var/lib/vmware/vmcam/ssl/authproxy.crt**.
	- Copy the authproxy.priv private key to **/var/lib/vmware/vmcam/ssl/authproxy.key**.
	- Set the Authorization Proxy service starttype to Automatic  
       * `/usr/lib/vmware-vmon/vmon-cli --update vmcam --starttype AUTOMATIC`
	- Restart the Authorization Proxy service  
       * `/usr/lib/vmware-vmon/vmon-cli --restart vmcam`
	- Unregister the Authorization Proxy Server  
       * `/usr/lib/vmware-vmcam/bin/camregister --unregister -a <vc_hostname> -u Administrator@<SSODomainName> -p <SSOAdminPass>`
	- Stop the Authorization Proxy Service  
       * `/usr/bin/service-control --stop vmcam`
	- Backup the old Authorization Proxy Service Certificate  
       * `mv /var/lib/vmware/vmcam/ssl/rui.crt /var/lib/vmware/vmcam/ssl/rui.crt.bak`
	- Backup the old Authorization Proxy Service Certificate Key  
       * `mv /var/lib/vmware/vmcam/ssl/rui.key /var/lib/vmware/vmcam/ssl/rui.key.bak`
	- Rename the new Certificate for the Authorization Proxy  
       * `mv /var/lib/vmware/vmcam/ssl/authproxy.crt /var/lib/vmware/vmcam/ssl/rui.crt`
	- Rename the new Certificate key for the Authorization Proxy  
       * `mv /var/lib/vmware/vmcam/ssl/authproxy.key /var/lib/vmware/vmcam/ssl/rui.key`
	- Change the Authorization Proxy Certificate Permissions  
       * `chmod 600 /var/lib/vmware/vmcam/ssl/rui.cr`
	- Change the Authorization Proxy Certificate key Permissions  
       * `chmod 600 /var/lib/vmware/vmcam/ssl/rui.key`
	- Restart the Authorization Proxy service  
       * `/usr/lib/vmware-vmon/vmon-cli --restart vmcam`
	- Register the VC with the Authorization Proxy Service  
       * `/usr/lib/vmware-vmcam/bin/camregister --register -a <vc_hostname> -u Administrator@<SSODomainName> -p <SSOAdminPass> -c /var/lib/vmware/vmcam/ssl/rui.crt -k /var/lib/vmware/vmcam/ssl/rui.key`