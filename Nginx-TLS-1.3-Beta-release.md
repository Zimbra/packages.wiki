# What's New

**NOTE**: Beta features are not supported and should not be installed on production systems. Beta modules have been provided for evaluation in lab environments only.

Upgraded 3rd Party [Nginx](http://nginx.org/en/CHANGES) from version 1.7.1 to 1.19.0

* Nginx 1.19.0 support for TLSv1.3

# Redhat
## Configure the yum repository
You must add your local repository to your RHEL/CentOS Configuration :

**ZCS 8.8.15**

RHEL6

`root@zimbra8815:~# cat > /etc/yum.repos.d/zimbra.repo <<EOF`

`[zimbra]`

`name=Zimbra RPM Repository`

`baseurl=https://repo.zimbra.com/rpm/8815-tls1_3-beta/rhel6`

`gpgcheck=1`

`enabled=1 `

`EOF`

RHEL7

`root@zimbra8815:~# cat > /etc/yum.repos.d/zimbra.repo <<EOF`

`[zimbra]`

`name=Zimbra RPM Repository`

`baseurl=https://repo.zimbra.com/rpm/8815-tls1_3-beta/rhel7`

`gpgcheck=1`

`enabled=1 `

`EOF`

RHEL8

`root@zimbra8815:~# cat > /etc/yum.repos.d/zimbra.repo <<EOF`

`[zimbra]`

`name=Zimbra RPM Repository`

`baseurl=https://repo.zimbra.com/rpm/8815-tls1_3-beta/rhel8`

`gpgcheck=1`

`enabled=1 `

`EOF`

**ZCS 9.0.0**

RHEL6

`root@zimbra90:~# cat > /etc/yum.repos.d/zimbra.repo <<EOF`

`[zimbra]`

`name=Zimbra RPM Repository`

`baseurl=https://repo.zimbra.com/rpm/90-tls1_3-beta/rhel6`

`gpgcheck=1`

`enabled=1 `

`EOF`

RHEL7

`root@zimbra90:~# cat > /etc/yum.repos.d/zimbra.repo <<EOF`

`[zimbra]`

`name=Zimbra RPM Repository`

`baseurl=https://repo.zimbra.com/rpm/90-tls1_3-beta/rhel7`

`gpgcheck=1`

`enabled=1 `

`EOF`

RHEL8

`root@zimbra90:~# cat > /etc/yum.repos.d/zimbra.repo <<EOF`

`[zimbra]`

`name=Zimbra RPM Repository`

`baseurl=https://repo.zimbra.com/rpm/90-tls1_3-beta/rhel8`

`gpgcheck=1`

`enabled=1 `

`EOF`

## Installing Zimbra packages with system package upgrades
* As root, first clear the yum cache and check for updates so the server sees all updated packages in the repository:

  `yum clean metadata`

  `yum check-update`

* Then ask yum to update available packages:

  `yum update`

* Restart ZCS as `zimbra` user:

   `   su - zimbra`

   `zmcontrol restart`

## Installing Zimbra packages individually

### Upgrade packages on Proxy node for FOSS and NETWORK
* As root, first clear the yum cache and check for updates so the server sees all updated packages in the repository:

  `yum clean metadata`

  `yum check-update`

* Then upgrade the packages:
 
  `yum install zimbra-proxy-patch`

* Restart ZCS as `zimbra` user:

   `   su - zimbra`

   `zmcontrol restart`

# Ubuntu

## Configure the sources list

**ZCS 8.8.15**

UBUNTU14

`root@zimbra8815:~/# cat > /etc/apt/sources.list.d/zimbra.list << EOF`

`deb     [arch=amd64] https://repo.zimbra.com/apt/8815-tls1_3-beta trusty zimbra`

`deb-src [arch=amd64] https://repo.zimbra.com/apt/8815-tls1_3-beta trusty zimbra`

`EOF`

UBUNTU16

`root@zimbra8815:~/# cat > /etc/apt/sources.list.d/zimbra.list << EOF`

`deb     [arch=amd64] https://repo.zimbra.com/apt/8815-tls1_3-beta xenial zimbra`

`deb-src [arch=amd64] https://repo.zimbra.com/apt/8815-tls1_3-beta xenial zimbra`

`EOF`

UBUNTU18

`root@zimbra8815:~/# cat > /etc/apt/sources.list.d/zimbra.list << EOF`

`deb     [arch=amd64] https://repo.zimbra.com/apt/8815-tls1_3-beta bionic zimbra`

`deb-src [arch=amd64] https://repo.zimbra.com/apt/8815-tls1_3-beta bionic zimbra`

`EOF`

**ZCS 9.0.0**

UBUNTU14

`root@zimbra90:~/# cat > /etc/apt/sources.list.d/zimbra.list << EOF`

`deb     [arch=amd64] https://repo.zimbra.com/apt/90-tls1_3-beta trusty zimbra`

`deb-src [arch=amd64] https://repo.zimbra.com/apt/90-tls1_3-beta trusty zimbra`

`EOF`

UBUNTU16

`root@zimbra90:~/# cat > /etc/apt/sources.list.d/zimbra.list << EOF`

`deb     [arch=amd64] https://repo.zimbra.com/apt/90-tls1_3-beta xenial zimbra`

`deb-src [arch=amd64] https://repo.zimbra.com/apt/90-tls1_3-beta xenial zimbra`

`EOF`

UBUNTU18

`root@zimbra90:~/# cat > /etc/apt/sources.list.d/zimbra.list << EOF`

`deb     [arch=amd64] https://repo.zimbra.com/apt/90-tls1_3-beta bionic zimbra`

`deb-src [arch=amd64] https://repo.zimbra.com/apt/90-tls1_3-beta bionic zimbra`

`EOF`

## Installing zimbra packages with system package upgrades

* As `root`, check for updates so the so the server sees all updated packages in the repository:

  `apt-get update`

* Then update available packages:

  `apt-get upgrade`

* Restart ZCS as `zimbra` user:

   `   su - zimbra`

   `zmcontrol restart`


## Installing zimbra packages individually

### Upgrade packages on Proxy node for FOSS and NETWORK

* Upgrade the packages:

  `apt-get update `

  `apt-get install zimbra-proxy-patch`

* Restart ZCS as zimbra user:

  `   su - zimbra`

   `zmcontrol restart`

## ZCS 8.8.15 OpenSSL and Postfix TLS 1.3 Beta Packages for RHEL6, RHEL7, RHEL8, UBUNTU14, UBUNTU16, UBUNTU18

### Package Name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Version

`zimbra-nginx : 1.19.0-1zimbra8.8b1`

`zimbra-proxy-components : 1.0.6-1zimbra8.8b1`


## ZCS 9.0.0 OpenSSL and Postfix TLS 1.3 Beta Packages for RHEL6, RHEL7, RHEL8, UBUNTU14, UBUNTU16, UBUNTU18

### Package Name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Version

`zimbra-nginx : 1.19.0-1zimbra8.8b1`

`zimbra-proxy-components : 1.0.6-1zimbra8.8b1`
