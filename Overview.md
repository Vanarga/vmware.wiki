# Overview #

The new vCenter 6.5 environment is deployed via a powershell/powercli script that reads an excel file with all the configurations necessary to create a vSphere environment fully configured.

The script has three phases it could execute:
  - Deployment	- Deploys one or more VCSAs as a External PSC, vCenter Node, or Combined PSC/vCenter.
  - Certificate Creation and Replacement - Creates and replaces all relevant certificates for the specified nodes.
  - Configuration - Configure the following items: AD Domain Membership, AuthProxy, AutoDeploy, NetDumpster, TFTP, Folders, Clusters, vdswitches, vlans, Permissions, Roles, Datacenters, Host Profiles, OS Customizations, and Plugins.
  
  Each Phase can be enabled or disabled for each VCSA deployment. It is possible to run the script to do only one or two phases e.g. Deployment and Configuration or just Certificate Replacement etc.
  

## Requirements: ##

**Software:**
  - Powershell 4.0+									Available from vmware downloads
  - PowerCli 6.3+										Available from vmware downloads
  - OVFTool 4.1+										Available from vmware downloads
  - Microsoft Excel 2010+
  - Win64OpenSSL_Light-1_1_0c.exe+		Available from http://slproweb.com/products/Win32OpenSSL.html - script will download and install in not detected.

**Other Requirements:**
  - Create DNS Entries for all VCSA deployments and their reverse lookup pointers.
  - VCSA OVA 6.5
  - Any Offline Bundle zip files for autodeploy specified in the excel sheet.
  - Exported Host Profile (needed if using autodeploy).
  - Any plugin files you intend the deployment to configure for you.
  - ** The user account you are logged in with, needs permissions to mint certificates on the Certificate Authority **
  
**Remains to be tested:**
  - Deployment as one node PSC + vCenter on one node.
  - Deployment using the VMCA instead of an external CA.

**Known Issues:**
  - Authproxy currently not working. VMware is aware of this and will have a fix with their next patch/release.
  - Script triggering Alarm is currently hard coded. In future will try to load from Excel.
  - Issue with deployment of configurations without certificate replacement. Need to Troubleshoot this.

Folder Structure of Script folder location:  
**`\<folder name>\`**  
Deploy Script.ps1		- Required  
vsphere-config.xlsx		- Required  
 
**`\<folder name>\Certs`**  
Root Certificate.cer				- Downloaded if not present. Not Required if not replacing certs.  
Intermediate Certificate.cer			- Downloaded if not present. Not Required if not replacing certs.  
Intermediate Certificate2.cer			- Downloaded if not present. Not Required if not replacing certs.  
SSH Certificate to connect to VCSA Nodes	- Not Required.  

**`\<folder name>\plugin	- Not required if no plugins to install.`**  