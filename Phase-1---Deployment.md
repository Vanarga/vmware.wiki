# Phase 1 - Deployment #
  
In phase 1, the script deploys the VCSA to an ESXi host. The target network needs to be on a **standard vswitch** (currently vdswitches are not supported).  
Once a VCSA is deployed, the script will wait until the VCSA has completed its firstboot configurations. This is checked by querying the VCSA to see if the '**/var/log/firstboot/succeeded**' file has been created.  

When deploying multiple VCSAs, the script parses and deploys them sequentially. This is required if all the VCSAs are part of the same SSO Domain. The first PSC needs to be up and running for the firstboot of the remaining nodes in the SSO Domain to succeeded.  
  