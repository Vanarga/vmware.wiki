# Welcome to the vSphere 6.5 Deployment wiki! #

**7-25-2017**: Finally had some time to update the wiki, which explains in some detail what this project does. The Phase 2 page, details how the script replaces all the vCenter Certificates with a Microsoft Certificate Authority without using the VMCA or the Certificate utility on the VCSA (my only complaint about the on board Certificate utility is that it does not accept command line parameters).

***

**Important Note: A couple of the methods I use to configure the PSC/vCenter are not supported by VMWare. Please take this in to account if you are going to use this for a Production Deployment.**

***

### Functionality: ###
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
	  
### To be done: ###
- Create a usable test vsphere-config.xlsx file.
- Resolve correctly closing Excel so that it does not stay in memory.
- Reconfigure different types of vdswitch creation for full flexibility.
- Test and add functionality for multi part certificate replacement.
- Create certificates for Load Balancers.
- Test VMCA certificate deployment.
- Test various other configurations of deployment.
- Add prompt for credentials instead of reading from Excel?
- Fix Change Root Password on VMHost Profile - currently not working.

### Completed ###
- Test Autodeploy that is configured by the script. - Successfully tested!
- Add ability to load add-ons in to vcenter and register them, e.g. Onyx. - Successful.