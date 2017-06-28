Welcome to the vmware wiki!

I don't have a lot of time right now but I'll summarize what this project does.
The script will deploy an entire vSphere 6.0 or 6.5 installation which includes:

***

**Important Note: A couple of the methods I use to configure the PSC/vCenter are not supported by VMWare. Please take this in to account if you are going to use this for a Production Deployment.**

***

Functionality:
   - Deploy multiple vcsa from ovf.
     * Deployments can be any supported e.g. PSC, vCenter, Stand alone, Combined, etc.
     * Can be deployed to different networks and different hosts.
     * Supports different disk modes e.g. thin, thick, thick eager zero.
   - Configurations
   * Join to a windows domain.
   * Set windows domain as primary identity source.
   * Add windows group as Administrative group to PSC.
   * Create Datacenters.
   * Create Folders.
   * Create Roles.
   * Create Permissions.
   * Create vdSwitches.
   * Create Port Groups/VLANs
   * Create OS customizations.
   * Create and Replace Certs from an external windows CA for:
     * VCSA Machine Cert.
     * vmdir Cert.
     * Solution User Certs.
     * VAMI Cert.
   * Configure Services for Autodeploy, Network Dump, and TFTP.
   * Add licenses and assign licenses.
   * Import VMHost Profile.
   * Configure Autodeploy Rules.
	  
To be done:
- Create a usable test vsphere-config.xlsx file.
- Resolve correctly closing Excel so that it does not stay in memory.
- Reconfigure different types of vdswitch creation for full flexibility.
- Test and add functionality for multi part certificate replacement.
- Create certificates for Load Balancers.
- Test VMCA certificate deployment.
- Test various other configurations of deployment.
- Add prompt for credentials instead of reading from Excel?
- Test Autodeploy that is configured by the script. - Successfully tested!
- Fix Change Root Password on VMHost Profile - currently not working.
- Add ability to load add-ons in to vcenter and register them, e.g. Onyx. - Successful.

Requirements
Programs:
- Win64 OpenSSL v1.1.0c Light - C:\OpenSSL-Win64 - http://slproweb.com/products/Win32OpenSSL.html
- Ovftool 4.2
- Excel 2010+
- Powershell 3+
- PowerCli 5.8+ (PowerCli 6.5 is required for vSphere 6.5 deployment).
		
Other:
- The Certificate templates for VMWare must be created on the Windows CA before running the script.
- vsphere-config.xlsx file. <NOTE: This file is currently just a dummy file. I have not yet tested it on the script>
- vmware-vcsa file from the vcsa iso.
- DNS entries for the vcsas must be added before running the script.
- An exported profile or the profile I've added to the repository. (only needed if you want to configure autodeploy).

vdswitches in the Excel Sheet.
The switches are labeled 1.0 - 9.9, however it is possible to use 0.0 - 9.9 which would allow for 100 vdswitches using this numbering scheme per vCenter.
on the vlan tab the number column's first two numbers from the left represent the vdswitch and the last two numbers the portgroup for that vdswitch. For example vlan number 1.0.2.1 would represent vdswitch 1.0 port group 2.1 allowing for 100 port groups per vdswitch per vcenter. This is not a limitation of the script of vCenter, its just a scheme I came up with that I thought would be useful to share.
