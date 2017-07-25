# Phase 3 - Configuration #
The configuration phase takes care of the following tasks:  
  
  - Join a Node (PSC/vCenter) to the Windows Domain.
  - If Node is the first node in the SSO Domain:
    * Add AD domain as Native Identity Source.
    * Add AD vCenter Admins to Component Administrators SSO Group.
    * Add AD vCenter Admins to License Administrators SSO Group.
    * Add AD vCenter Admins to Administrators SSO Group.
    * Add AD vCenter Admins to Certificate Authority Administrators SSO Group.
    * Add AD vCenter Admins to Users SSO Group.
    * Add AD vCenter Admins to System Configuration Administrators SSO Group.

**vCenter Only**
  - Creates Datacenters.
  - Creates Folders.
  - Creates Roles.
  - Assigns Permissions.
  - Adds OS Customizations.
  - Creates Clusters.
  - Creates vdswitches.
  - Creates Portgroups on vdswitches.
  - Sets up multi-nic vmotion.
  - Adds and assigns licenses for vCenters.
  - Adds VMHost licenses and assigns bulk licensing.
  - Configures Auth Proxy. [currently not fuctional due to vmware bug.]
  - Configures Auo Deploy.
  - Configures Network Dump Collector.
  - Configures TFTP.
  - Can load and install plugins or run additional commands.
  - Adds Alarm Script Action to the build cluster. - [This is hard coded and not optional at the moment.]