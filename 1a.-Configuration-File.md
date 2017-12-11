Excel Configuration File (vsphere-config.xlsx)	- Needs to be in the script folder when the script is executed.
The vSphere config file contains the following tabs:

## Summary ##  
| Field | Valid values | Notes |
| ----- | ------------ | ----- |
| Post Completion Transcript Password Scrub | True/False | Redacts all passwords from the transcript log if set to TRUE. |

## adinfo ##  
| Field | Valid values | Notes |
| ----- | ------------ | ----- |
| AD Domain  | AD Domain Name e.g hcmny.com |
| AD Domain Join Account  | Active Directory Account with join delegation |
| AD Domain Join Password | Password between two single quotes inside double quotes e.g. "'password'" |
| AD vCenter Admins | Name of AD domain group to give SSO Admin Rights e.g. groupname |
| AD ESXi Domain Join Account | AD Account to use with vSphere Authentication Proxy to join esxi hosts to domain. |
| AD ESXi Domain Join Password | Password between two single quotes inside double quotes e.g. "'password'" |

## alarms - Currently hard coded in the script. ##  
| Field | Valid values | Notes |
| ----- | ------------ | ----- |
| Configure |
| vCenter |
| Entity |
| Name |
| Description |
| Enabled |
| GroupInfo |
| Key |
| NameInfo.Key |
| RollupType |
| metric |
| operator |
| red |
| red interval |
| type |
| yellow |
| yellow interval |
| Attribute Name |
| Operator |
| Value |

## autodeploy ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| vCenter | vCenter FQDN string. |
| RuleName | Autodeploy rule name string. |
| ProfileImport | Profile file name, Defalt location is script folder e.g. Profile.vpf |
| ProfileName | Autodeploy profile name string. e.g. Production Server Build |
| ProfileRootPassword | Sets AutoDeployed Server Root Password |
| ProfileAnnotation | Auto Deploy Profile Annotation - just a text string. |
| Datacenter | Datacenter to attach autodeploy servers to. |
| Cluster | Cluster to attach autodeploy servers to. |
| SoftwareDepot | Software Depot to Autodeploy from. |
| Pattern | Pattern to target autodeploy servers from. e.g. ipv4=10.0.0.10-10.0.0.250 |
| Activate | Enable Autodeploy rule. TRUE/False |

##  certs ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| Open SSL version  | Version of OpenSSL to install if not already install e.g. Win64OpenSSL_Light-1_1_0e.exe |
| Open SSL DIR  | Folder to install OpenSSL in. e.g. C:\OpenSSL |
| Root CA  | FQDN of root CA e.g. cert1.acme.com |
| Subordinate CA 1  | FQDN of 1st subordinate CA e.g. cert2.acme.com |
| Subordinate CA 2  | FQDN of 2nd subordinate CA e.g. cert3.acme.com |
| Common Name  | Should be set to the letters FQDN, which will be replaced during runtime by the FQDN of the Server. |
| Orginzation Name  | Company Name e.g. Acme Inc. |
| Orgizational Unit  | Name of Organization with the Company e.g. IT |
| State  | State address of company e.g. WA |
| Locality  | City address of company e.g. Seattle |
| Country  | Country address of company e.g. USA |
| Email  | E-mail address of organizaion e.g. support@acme.com |
| CA Download  | http or https for downloading the minted certificates |
| Issuing CA  | FQDN\CA Name. e.g. cert3.acme.com\issuing | CA Name is the Name of the root of the CA Console on the issuing CA. |
| VUMTemplate  | Name of Template to use for VUM. e.g. CertificateTemplate:vSphere5.5 | Not needed for vSphere 6.5 on a VCSA. |
| v6 Template  | Name of Template to use for all certificates. e.g. CertificateTemplate:vSphere6.0 |
| SubTemplate  | Name of Template to use for VCMA.| Not needed. |
| Root Renewal  | Renewal=0 | This is used to download the Root Certificate without requesting a renewal. |
| Subordinate Renewal 1  | Renewal=0 | This is used to download the 1st Intermediate Certificate without requesting a renewal. |
| Subordinate Renewal 2  | Renewal=0 | This is used to download the 2nd Intermediate Certificate without requesting a renewal. |
  
## clusters ##  
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| cluster name  | Cluster name string. |
| datacenter  | Datacenter you want that cluster to appear in. Valid values are 'all' or datacenter name. | Multiple DCs can be entered comma separated. |
| vCenter  | vCenter you want the cluster to appear in. Valid values are 'all' or vCenter FQDN. | Multiple VCs can be entered comma separated. |
  
## folders ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| Name  | Folder name string. |
| Location  | Valid values include string names of existing folders or  name of datcenter, cluster, host, vApp, ResourcePool, vm. |
| Type  | Valid values: folder, datcenter, cluster, host, vApp, ResourcePool, vm |
| Datacenter  | All or datacenter name string you want the folder to appear in. | Multiple DCs can be entered comma separated.  |
| vCenter  | All or vCenter name string you want the folder to appear in. | Multiple VCs can be entered comma separated.  |
| Tier  | Values start at 1 for first layer in heirarchy, and incremeant by 1 for each level down. |
  
## licenses ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| vCenter | FQDN of vCenter you want to add the license to. |
| License Key | License key string. |
| Apply To | vCenter FQDN or Datacenter you want the License to apply to (needed for bulk licensing). | multiple DCs can be indicated by comma separation. |
| Type | Type of object you are applying the license to. DC = Datacenter, VC = Virtual Center. | Values can be separated by commas for multiple Apply to values. e.g. DC,DC,DC |
  
## permissions ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| Entity | Name string of entity to put the permission. |
| Principal | Domain\Name string of account to apply permission to. |
| Propagate | TRUE/FALSE to propogate permission to child objects. |
| Role | vCenter Role to apply permission to. |
| vCenter | All or FQDN of vCenter to apply permission. | Multiple VCs can be entered comma separated.  |
  
## roles ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| Name | Role name string. |
| Privilege | Valid vsphere privilege string e.g. Global.CancelTask. |
| vCenter | All or FQDN of vCenter.| Multiple VCs can be entered comma separated. |
  
## services ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| vCenter | All or FQDN of vCenter. |
| service | AuthProxy, AutoDeploy, NetDumpster, TFTP |
  
## sites ##
| Field | Valid values | Notes  |
| ----- | -------------- | ------ |
| Datacenter Name | Datacenter name string.| Multiple DCs can be entered comma separated.  |
| 1st Octet (oct1) | Valid ipv4 octet.| This value will replace oct1 in the network part of a vlan name, see vlan tab. |
| 2nd Octet (oct2) | Valid ipv4 octet.| This value will replace oct2 in the network part of a vlan name, see vlan tab. |
| 3rd Octet (oct3) | Valid ipv4 octet.|  This value will replace oct3 in the network part of a vlan name, see vlan tab. |
| vCenter | FQDN of vCenter.|
  
## vcsa ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| Deploy? | first or deploy or null | Only use first for the first PSC in the environment. Can be used multiple times if separate environments are being deployed. |
| Config? | TRUE/FALSE| Configure this node? |
| Certs? | TRUE/FALSE| Replace Certificates? |
| vm name | Name string of node in vCenter. |
| hostname | Hostname string of node. |
| vcsa root password | String of root password to be set for node. |
| network mode | static/dynamic| dynamic has not been tested. |
| network family | ipv4/ipv6| ipv6 has not been tested. |
| network prefix | valid prefix e.g. 24 |
| jumbo frames | valid values TRUE/False |
| ip | valid ipv4 address for node. |
| gateway | valid ipv4 address of gateway. |
| dns | valid ipv4 address of dns server. |
| ntp | valid ipv4 address of ntp server. |
| enable ssh | True/False |
| diskmode | Valid diskmode see OVFTool 4.1 documentation. |
| deployment | Valid deployment type see OVFTool 4.1 documentation. |
| esxi host | esxi hostname or ipv4 address. |
| esxi network | Needs to be the portgroup name of a standard vswitch not vdswitch. |
| esxi datastore | Valid datastore name string. |
| esxi root user | esxi root username. e.g. root |
| esxi root password | esxi root userpassword string. |
| associated psc | null or fqdn name string of valid PSC. |
| sso domain name | Valid SSO domain name string. |
| sso site name | Valid SSO Site name string. |
| sso admin password | SSO Admin password string to set for node or used to connect to node. |
| ova name | Name string of the ova file to deploy the vcsa. |
  
## vdswitches ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| Number | Starting at 1.0 and incrementing by 0.1, allows for 100 distributed switches. | Make sure to use a single quote for any number ending in zero (0) e.g. '1.0 |
| vDS Name | Name string of vdswitch |
| Datacenter | All or Name string of Datacenter. | Multiple DCs can be entered comma separated. |
| vCenter | All or FQDN of vCenter. | Multiple VCs can be entered comma separated. |
| Version | Any major vSphere release version e.g. 5.5.0, 6.0.0, 6.5.0 |
  
## vlans ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| number | first two numbers from left represent vdswitch, next two numbers are the portgroup e.g. 1.0.0.0 = vdswitch 1.0 portgroup 0.0 |
| vlan | vl ####, vx ####, Trunk  (vlan <number>, vxlan <number>, Trunk) |
| network | subnet/network prefix where oct1,2,3 represent octet replaced by that value from the site tab to reduce number of entries when multiple sites have the same vdswitch. |
| vlan  name | Name string of vlan which is combined with number and network to produce the name. e.g. 1.0.0.0 - vl 100 - 10.0.0.10/24 - vdi production |
| datacenter | Datacenter you want that cluster to appear in. Valid values are 'all' or datacenter name. | Multiple DCs can be entered comma separated. |
| vCenter | All or FQDN of vCenter. | Multiple VCs can be entered comma separated. |
  
## OS ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| OSType | Windows/Linux |
| Server | FQDN of vCenter. |
| Name | OS customization name string. |
| Type | NonPersistent/Persistent |
| DnsServer | ipv4 of DNS server. | Not Required. |
| DnsSuffix | DNS suffix name string. | Not Required. |
| Domain | Domain name string. |
| NamingScheme | Custom, Fixed, Prefix, VM | Not Required. |
| NamingPrefix | if using Prefix Naming Scheme. | Not Required. |
| Description | Description string. | Not Required. |
| Spec | Name string of existing OS Customization Spec. | Not Required. |
| FullName | Name string. |
| OrgName | Company name string. |
| ChangeSid | TRUE/FALSE| Windows Only. |
| DeleteAccounts | TRUE/FALSE| Delete user accounts. |
| GuiRunonce | List of commands to run once.| Not tested. |
| AdminPassword | Specify a new OS administrator's password. |
| TimeZone | Specify the name or ID of the time zone for the OS. The following time zones are available e.g. 035 or Eastern (U.S. and Canada) |
| AutoLogonCount | number - Specify the number of times the virtual machine automatically logs in as administrator without prompting for user credentials. |
| Workgroup | String  - 	Specify a workgroup. |
| DomainUsername | String - Specify the user name you want to use for domain authentication. |
| DomainPassword | String - Specify the password you want to use for domain authentication. |
| ProductKey | String - Specify the MS product key. If the guest OS version is earlier than Vista, this parameter is required in order to make the customization unattended. For Vista or later, the OS customization is unattended no matter if the ProductKey parameter is set |
| LicenseMode | Specify the license mode of the Windows 2000/2003 guest operating system. The valid values are Perseat, Perserver, and Notspecified. If Perserver is set, use the -LicenseMaxConnection parameter to define the maximum number of connections. |
| LicenseMaxConnections | Specify the maximum connections for server license mode. Use this parameter only if the -LicenseMode parameter is set to Perserver. |
  
## plugins ##
| Field | Valid values | Notes |
| ----- | -------------- | ------ |
| Server | FQDN of Node.| Multiple Servers can be entered comma separated. |
| Source Folder | Specify file(s) source folder string.  \subfolder under scripthome\subfolder e.g. \onyx |
| Destination Folder | Specify file(s) destination folder string. /root/.ssh |
| Source File(s) | either a filename or wildcard * |
| Command | command to run on the vcsa e.g. chmod 400 /root/.ssh/cert.crt | One command per line, cannot be on a line for a file copy. |