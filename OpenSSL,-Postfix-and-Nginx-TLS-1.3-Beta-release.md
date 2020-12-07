# What's New

**NOTE**: Beta features are not supported and should not be installed on production systems. Beta modules have been provided for evaluation in lab environments only.

Upgraded 3rd Party [OpenSSL](https://www.openssl.org/news/changelog.html#openssl-111) from version 1.0.2t to 1.1.1h.

* OpenSSL 1.1.1h support for TLSv1.3

Upgraded 3rd Party [Postfix](http://www.postfix.org/announcements/postfix-3.5.6.html) from version 3.1.1 to 3.5.6.

* Postfix 3.5.6 support for TLSv1.3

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


### Upgrade packages on Proxy node for FOSS and NETWORK
* As root, first clear the yum cache and check for updates so the server sees all updated packages in the patch repository:

  `yum clean metadata`

  `yum check-update`

* Then upgrade the packages:
 
  `yum install zimbra-proxy-patch zimbra-snmp-components`

* Restart ZCS as zimbra user:

   `   su - zimbra`

   `zmcontrol restart`

### Upgrade packages on MTA node for FOSS and NETWORK

* As root, first clear the yum cache and check for updates so the server sees all updated packages in the patch repository:

  `yum clean metadata`

  `yum check-update`

* Then upgrade the packages:

  `yum install zimbra-core-components zimbra-dnscache-components zimbra-mta-components zimbra-snmp-components`

* Restart ZCS as zimbra user:

  `  su - zimbra`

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

### Upgrade packages on Proxy node for FOSS and NETWORK

* Upgrade the packages:

  `apt-get update `

  `apt-get install zimbra-proxy-patch zimbra-snmp-components`

* Restart ZCS as zimbra user:

  `   su - zimbra`

   `zmcontrol restart`

### Upgrade packages on MTA node for FOSS and NETWORK

* Upgrade the packages:

  `apt-get update `

  `apt-get install zimbra-core-components zimbra-dnscache-components zimbra-mta-components zimbra-snmp-components`

* Restart ZCS as zimbra user:

  `  su - zimbra`

  `zmcontrol restart`

### Upgrade packages on Mailstore node for FOSS and NETWORK

* Upgrade the packages:

   `apt-get update `

  `apt-get install zimbra-apache-components zimbra-core-components zimbra-snmp-components zimbra-spell-components zimbra-store-components`

* Restart ZCS as zimbra user:

  `  su - zimbra`

  `zmcontrol restart`

## ZCS 8.8.15 OpenSSL and Postfix TLS 1.3 Beta Packages for RHEL6, RHEL7, UBUNTU14, UBUNTU16, UBUNTU18

### Package Name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Version

`zimbra-openssl : 1.1.1h-1zimbra8.7b3`

`zimbra-postfix : 3.5.6-1zimbra8.7b3`

`zimbra-nginx : 1.19.0-1zimbra8.8b1`

`zimbra-mariadb : 10.1.25-1zimbra8.7b3`

`zimbra-heimdal : 1.5.3-1zimbra8.7b3`

`zimbra-curl : 7.49.1-1zimbra8.7b3`

`zimbra-perl-net-ssleay : 1.88-1zimbra8.7b2`

`zimbra-unbound : 1.11.0-1zimbra8.7b2`

`zimbra-apr-util : 1.6.1-1zimbra8.7b2`

`zimbra-perl-dbd-mysql : 4.050-1zimbra8.7b4`

`zimbra-net-snmp : 5.8-1zimbra8.7b2`

`zimbra-perl-crypt-openssl-random : 0.11-1zimbra8.7b3`

`zimbra-perl-crypt-openssl-rsa : 0.31-1zimbra8.7b2`

`zimbra-cyrus-sasl : 2.1.26-1zimbra8.7b3`

`zimbra-openldap : 2.4.49-1zimbra8.8b4`

`zimbra-opendkim : 2.10.3-1zimbra8.7b4`

`zimbra-clamav  : 0.102.2-1zimbra8.8b3`

`zimbra-perl-io-socket-ssl : 2.068-1zimbra8.7b2`

`zimbra-perl-net-http : 6.09-1zimbra8.7b3`

`zimbra-perl-libwww : 6.13-1zimbra8.7b3`

`zimbra-perl-lwp-protocol-https : 6.06-1zimbra8.7b3`

`zimbra-perl-xml-parser : 2.44-1zimbra8.7b3`

`zimbra-perl-soap-lite : 1.19-1zimbra8.7b3`

`zimbra-perl-xml-sax-expat : 0.51-1zimbra8.7b3`

`zimbra-perl-xml-simple : 2.25-1zimbra8.7b3`

`zimbra-perl-mail-dkim : 0.40-1zimbra8.7b3`

`zimbra-perl-mail-spamassassin : 3.4.4-1zimbra8.8b3`

`zimbra-spamassassin-rules : 1.0.0-1zimbra8.8b3`

`zimbra-perl-innotop : 1.9.1-1zimbra8.7b3`

`zimbra-httpd : 2.4.38-1zimbra8.7b3`

`zimbra-perl : 1.0.5-1zimbra8.7b1`

`zimbra-dnscache-components : 1.0.2-1zimbra8.7b1`

`zimbra-apache-components : 2.0.3-1zimbra8.8b1`

`zimbra-spell-components : 2.0.3-1zimbra8.8b1`

`zimbra-snmp-components : 1.0.3-1zimbra8.7b1`

`zimbra-mta-components : 1.0.10-1zimbra8.8b1`

`zimbra-core-components : 2.0.6-1zimbra8.8b1`

`zimbra-proxy-components : 1.0.6-1zimbra8.8b1`

`zimbra-store-components : 1.0.3-1zimbra8.7b1`

`zimbra-ldap-components : 1.0.6-1zimbra8.8b1`

`zimbra-proxy-patch : 8.8.15.1607238266.p17-1`

## ZCS 9.0.0 OpenSSL and Postfix TLS 1.3 Beta Packages for RHEL6, RHEL7, UBUNTU14, UBUNTU16, UBUNTU18

### Package Name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Version

`zimbra-openssl : 1.1.1h-1zimbra8.7b3`

`zimbra-postfix : 3.5.6-1zimbra8.7b3`

`zimbra-nginx : 1.19.0-1zimbra8.8b1`

`zimbra-mariadb : 10.1.25-1zimbra8.7b3`

`zimbra-heimdal : 1.5.3-1zimbra8.7b3`

`zimbra-curl : 7.49.1-1zimbra8.7b3`

`zimbra-perl-net-ssleay : 1.88-1zimbra8.7b2`

`zimbra-unbound : 1.11.0-1zimbra8.7b2`

`zimbra-apr-util : 1.6.1-1zimbra8.7b2`

`zimbra-perl-dbd-mysql : 4.050-1zimbra8.7b4`

`zimbra-net-snmp : 5.8-1zimbra8.7b2`

`zimbra-perl-crypt-openssl-random : 0.11-1zimbra8.7b3`

`zimbra-perl-crypt-openssl-rsa : 0.31-1zimbra8.7b2`

`zimbra-cyrus-sasl : 2.1.26-1zimbra8.7b3`

`zimbra-openldap : 2.4.49-1zimbra8.8b4`

`zimbra-opendkim : 2.10.3-1zimbra8.7b4`

`zimbra-clamav  : 0.102.2-1zimbra8.8b3`

`zimbra-perl-io-socket-ssl : 2.068-1zimbra8.7b2`

`zimbra-perl-net-http : 6.09-1zimbra8.7b3`

`zimbra-perl-libwww : 6.13-1zimbra8.7b3`

`zimbra-perl-lwp-protocol-https : 6.06-1zimbra8.7b3`

`zimbra-perl-xml-parser : 2.44-1zimbra8.7b3`

`zimbra-perl-soap-lite : 1.19-1zimbra8.7b3`

`zimbra-perl-xml-sax-expat : 0.51-1zimbra8.7b3`

`zimbra-perl-xml-simple : 2.25-1zimbra8.7b2`

`zimbra-perl-mail-dkim : 0.40-1zimbra8.7b3`

`zimbra-perl-mail-spamassassin : 3.4.4-1zimbra8.8b3`

`zimbra-spamassassin-rules : 1.0.0-1zimbra8.8b3`

`zimbra-perl-innotop : 1.9.1-1zimbra8.7b3`

`zimbra-httpd : 2.4.38-1zimbra8.7b3`

`zimbra-perl : 1.0.5-1zimbra8.7b1`

`zimbra-dnscache-components : 1.0.2-1zimbra8.7b1`

`zimbra-apache-components : 2.0.3-1zimbra8.8b1`

`zimbra-spell-components : 2.0.3-1zimbra8.8b1`

`zimbra-snmp-components : 1.0.3-1zimbra8.7b1`

`zimbra-mta-components : 1.0.10-1zimbra8.8b1`

`zimbra-core-components : 3.0.2-1zimbra8.8b1`

`zimbra-proxy-components : 1.0.6-1zimbra8.8b1`

`zimbra-store-components : 1.0.3-1zimbra8.7b1`

`zimbra-ldap-components : 1.0.6-1zimbra8.8b1`

`zimbra-proxy-patch : 9.0.0.1607238194.p10-1`

## ZCS 8.8.15 OpenSSL and Postfix TLS 1.3 Beta Packages for RHEL8

### Package Name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Version

`zimbra-openssl : 1.1.1h-1zimbra8.7b3`

`zimbra-postfix : 3.5.6-1zimbra8.7b3`

`zimbra-nginx : 1.19.0-1zimbra8.8b1`

`zimbra-mariadb : 10.1.25-1zimbra8.7b3`

`zimbra-heimdal : 1.5.3-1zimbra8.7b3`

`zimbra-curl : 7.49.1-1zimbra8.7b3`

`zimbra-perl-net-ssleay : 1.88-1zimbra8.7b2`

`zimbra-unbound : 1.11.0-1zimbra8.7b2`

`zimbra-apr-util : 1.6.1-1zimbra8.7b2`

`zimbra-perl-dbd-mysql : 4.050-1zimbra8.7b4`

`zimbra-net-snmp : 5.8-1zimbra8.7b3`

`zimbra-perl-crypt-openssl-random : 0.11-1zimbra8.7b3`

`zimbra-perl-crypt-openssl-rsa : 0.31-1zimbra8.7b2`

`zimbra-cyrus-sasl : 2.1.26-1zimbra8.7b3`

`zimbra-openldap : 2.4.49-1zimbra8.8b4`

`zimbra-opendkim : 2.10.3-1zimbra8.7b4`

`zimbra-clamav  : 0.102.2-1zimbra8.8b3`

`zimbra-perl-io-socket-ssl : 2.068-1zimbra8.7b3`

`zimbra-perl-net-http : 6.09-1zimbra8.7b4`

`zimbra-perl-libwww : 6.13-1zimbra8.7b4`

`zimbra-perl-lwp-protocol-https : 6.06-1zimbra8.7b4`

`zimbra-perl-xml-parser : 2.44-1zimbra8.7b4`

`zimbra-perl-soap-lite : 1.19-1zimbra8.7b4`

`zimbra-perl-xml-sax-expat : 0.51-1zimbra8.7b4`

`zimbra-perl-xml-simple : 2.25-1zimbra8.7b3`

`zimbra-perl-mail-dkim : 0.40-1zimbra8.7b3`

`zimbra-perl-mail-spamassassin : 3.4.4-1zimbra8.8b4`

`zimbra-spamassassin-rules : 1.0.0-1zimbra8.8b4`

`zimbra-perl-innotop : 1.9.1-1zimbra8.7b4`

`zimbra-httpd : 2.4.38-1zimbra8.7b3`

`zimbra-php : 7.3.1-1zimbra8.7b6`

`zimbra-perl : 1.0.6-1zimbra8.7b1`

`zimbra-dnscache-components : 1.0.2-1zimbra8.7b1`

`zimbra-apache-components : 2.0.3-1zimbra8.8b1`

`zimbra-spell-components : 2.0.3-1zimbra8.8b1`

`zimbra-snmp-components : 1.0.3-1zimbra8.7b1`

`zimbra-mta-components : 1.0.10-1zimbra8.8b1`

`zimbra-core-components : 2.0.6-1zimbra8.8b1`

`zimbra-proxy-components : 1.0.6-1zimbra8.8b1`

`zimbra-store-components : 1.0.3-1zimbra8.7b1`

`zimbra-ldap-components : 1.0.6-1zimbra8.8b1`

`zimbra-proxy-patch : 8.8.15.1607238266.p17-1`

## ZCS 9.0.0 OpenSSL and Postfix TLS 1.3 Beta Packages for RHEL8

### Package Name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Version

`zimbra-openssl : 1.1.1h-1zimbra8.7b3`

`zimbra-postfix : 3.5.6-1zimbra8.7b3`

`zimbra-nginx : 1.19.0-1zimbra8.8b1`

`zimbra-mariadb : 10.1.25-1zimbra8.7b3`

`zimbra-heimdal : 1.5.3-1zimbra8.7b3`

`zimbra-curl : 7.49.1-1zimbra8.7b3`

`zimbra-perl-net-ssleay : 1.88-1zimbra8.7b2`

`zimbra-unbound : 1.11.0-1zimbra8.7b2`

`zimbra-apr-util : 1.6.1-1zimbra8.7b2`

`zimbra-perl-dbd-mysql : 4.050-1zimbra8.7b4`

`zimbra-net-snmp : 5.8-1zimbra8.7b3`

`zimbra-perl-crypt-openssl-random : 0.11-1zimbra8.7b3`

`zimbra-perl-crypt-openssl-rsa : 0.31-1zimbra8.7b2`

`zimbra-cyrus-sasl : 2.1.26-1zimbra8.7b3`

`zimbra-openldap : 2.4.49-1zimbra8.8b4`

`zimbra-opendkim : 2.10.3-1zimbra8.7b4`

`zimbra-clamav  : 0.102.2-1zimbra8.8b3`

`zimbra-perl-io-socket-ssl : 2.068-1zimbra8.7b3`

`zimbra-perl-net-http : 6.09-1zimbra8.7b4`

`zimbra-perl-libwww : 6.13-1zimbra8.7b4`

`zimbra-perl-lwp-protocol-https : 6.06-1zimbra8.7b4`

`zimbra-perl-xml-parser : 2.44-1zimbra8.7b4`

`zimbra-perl-soap-lite : 1.19-1zimbra8.7b4`

`zimbra-perl-xml-sax-expat : 0.51-1zimbra8.7b4`

`zimbra-perl-xml-simple : 2.25-1zimbra8.7b3`

`zimbra-perl-mail-dkim : 0.40-1zimbra8.7b3`

`zimbra-perl-mail-spamassassin : 3.4.4-1zimbra8.8b4`

`zimbra-spamassassin-rules : 1.0.0-1zimbra8.8b4`

`zimbra-perl-innotop : 1.9.1-1zimbra8.7b4`

`zimbra-httpd : 2.4.38-1zimbra8.7b3`

`zimbra-php : 7.3.1-1zimbra8.7b6`

`zimbra-perl : 1.0.6-1zimbra8.7b1`

`zimbra-dnscache-components : 1.0.2-1zimbra8.7b1`

`zimbra-apache-components : 2.0.3-1zimbra8.8b1`

`zimbra-spell-components : 2.0.3-1zimbra8.8b1`

`zimbra-snmp-components : 1.0.3-1zimbra8.7b1`

`zimbra-mta-components : 1.0.10-1zimbra8.8b1`

`zimbra-core-components : 3.0.2-1zimbra8.8b1`

`zimbra-proxy-components : 1.0.6-1zimbra8.8b1`

`zimbra-store-components : 1.0.3-1zimbra8.7b1`

`zimbra-ldap-components : 1.0.6-1zimbra8.8b1`

`zimbra-proxy-patch : 9.0.0.1607238194.p10-1`

