Welcome to the vmware wiki!

I don't have a lot of time right now but I'll summarize what this project does.
The script will deploy an entire vSphere 6.0 installation which includes:
Functionality:
   1. Deploy multiple vcsa from ovf.
	  a. Deployments can be any supported e.g. PSC, vCenter, Stand alone, Combined, etc.
	  b. Can be deployed to different networks and different hosts.
	  c. Supports different disk modes e.g. thin, thick, thick eager zero.
   2. Configurations
	  a. Join to a windows domain.
	  b. Set windows domain as primary identity source.
	  c. Add windows group as Administrative group to PSC.
	  d. Create Datacenters.
	  e. Create Folders.
	  f. Create Roles.
	  g. Create Permissions.
	  h. Create vdSwitches.
	  i. Create Port Groups/VLANs
	  j. Create OS customizations.
	  k. Create and Replace Certs from an external windows CA for:
		 i.   VCSA Machine Cert.
		 ii.  vmdir Cert.
		 iii. Solution User Certs.
	  i. Configure Services for Autdeploy, Network Dump, and TFTP.
	  j. Add licenses and assign licenses.
	  k. Import VMHost Profile.
	  l. Configure Autodeploy Rules.
	  
	To be done:
	1. Resolve correctly closing Excel so that it does not stay in memory.
	2. Reconfigure different types of vdswitch creation for full flexibility.
	3. Test and add functionality for multi part certificate replacement.
	4. Create certificates for Load Balancers.
	5. Test VMCA certificate deployment.
	6. Test various other configurations of deployment.
	7. Add prompt for credentials instead of reading from Excel?
        8. Test Autodeploy that is configured by the script.

Requirements
	Programs:
		1. OpenSSL 1.0.2h x64 - C:\OpenSSL-Win64
		2. Ovftool 4.0.1
		3. Excel 2010+
		4. Powershell 3+
		5. PowerCli 5.8+
		
	Other:
		1. The Certificate templates for VMWare must be created on the Windows CA before running the script.
		2. vsphere-config.xlsx file.
		3. vmware-vcsa file from the vcsa iso.
		4. DNS entries for the vcsas must be added before runing the script.
                5. An exported profile or the profile I've added to the repository. (only needed if you want to configure autodeploy).

