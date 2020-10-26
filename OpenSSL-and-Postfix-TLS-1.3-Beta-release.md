# Redhat
## Configure the yum repository
You must add your local repository to your RHEL/CentOS Configuration :

ZCS 8.8.15

`root@zimbra8815:~# cat > /etc/yum.repos.d/zimbra.repo <<EOF`

`[zimbra]`

`name=Zimbra RPM Repository`

`baseurl=https://repo.zimbra.com/rpm/8815-tls1_3-beta/rhel\$releasever`

`gpgcheck=1`

`enabled=1 `

`EOF`

### Upgrade packages on Proxy node for FOSS and NETWORK
* As root, first clear the yum cache and check for updates so the server sees all updated packages in the patch repository:

  `yum clean metadata`

  `yum check-update`

* Then upgrade the packages:
 
  `yum install zimbra-core-components zimbra-proxy-components`

* Restart proxy and ZCS as zimbra user:
`   su - zimbra`

   `zmproxyctl restart`

   `zmmemcachedctl restart`

   `zmcontrol restart`

### Upgrade packages on MTA node for FOSS and NETWORK

* As root, first clear the yum cache and check for updates so the server sees all updated packages in the patch repository:

  `yum clean metadata`

  `yum check-update`

* Then upgrade the packages:

  `yum install zimbra-apache-components zimbra-core-components zimbra-dnscache-components zimbra-mta-components zimbra-spell-components zimbra-store-components`

* Restart mta and ZCS as zimbra user:

  `  su - zimbra`

  `zmmtactl restart`

  `zmamavisdctl restart`

  `zmcontrol restart`

### Upgrade packages on Mailstore node for FOSS and NETWORK
* As root, first clear the yum cache and check for updates so the server sees all updated packages in the patch repository:

  `yum clean metadata`

  `yum check-update`

* Then upgrade the packages:

  `yum install zimbra-apache-components zimbra-core-components zimbra-snmp-components zimbra-spell-components zimbra-store-components`

* Restart ZCS as zimbra user:

  `  su - zimbra`

  `zmcontrol restart`
  
