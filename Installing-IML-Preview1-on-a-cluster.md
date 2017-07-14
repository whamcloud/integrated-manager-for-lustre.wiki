
IML preview 1 requires repo files to be setup on each node prior to use. Different nodes have different repo requirements, they are as follows:

### Manager node

```
yum-config-manager --enable addon-epel$(rpm --eval %rhel)-x86_64
yum -y install epel-release

yum-config-manager --add-repo https://copr.fedorainfracloud.org/coprs/managerforlustre/manager-for-lustre/repo/epel-7/managerforlustre-manager-for-lustre-epel-7.repo

yum-config-manager --add-repo http://mirror.centos.org/centos/7/extras/x86_64/
ed <<EOF /etc/yum.repos.d/mirror.centos.org_centos_7_extras_x86_64_.repo
/enabled/a
gpgcheck=1
gpgkey=http://mirror.centos.org/centos/RPM-GPG-KEY-CentOS-7
.
wq
EOF
```

### Storage node

```
yum-config-manager --enable addon-epel$(rpm --eval %rhel)-x86_64
yum -y install epel-release

yum-config-manager --add-repo https://copr.fedorainfracloud.org/coprs/managerforlustre/manager-for-lustre/repo/epel-7/managerforlustre-manager-for-lustre-epel-7.repo

yum-config-manager --add-repo http://mirror.centos.org/centos/7/extras/x86_64/
ed <<EOF /etc/yum.repos.d/mirror.centos.org_centos_7_extras_x86_64_.repo
/enabled/a
gpgcheck=1
gpgkey=http://mirror.centos.org/centos/RPM-GPG-KEY-CentOS-7
.
wq
EOF

yum-config-manager --add-repo https://downloads.hpdd.intel.com/public/lustre/lustre-2.10.0/el7.3.1611/server/

yum-config-manager --add-repo https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el7/
```

### Client node

```
yum-config-manager --enable addon-epel$(rpm --eval %rhel)-x86_64
yum -y install epel-release

yum-config-manager --add-repo https://copr.fedorainfracloud.org/coprs/managerforlustre/manager-for-lustre/repo/epel-7/managerforlustre-manager-for-lustre-epel-7.repo

yum-config-manager --add-repo http://mirror.centos.org/centos/7/extras/x86_64/
ed <<EOF /etc/yum.repos.d/mirror.centos.org_centos_7_extras_x86_64_.repo
/enabled/a
gpgcheck=1
gpgkey=http://mirror.centos.org/centos/RPM-GPG-KEY-CentOS-7
.
wq
EOF

yum-config-manager --add-repo https://downloads.hpdd.intel.com/public/lustre/lustre-2.10.0/el7.3.1611/client/

yum-config-manager --add-repo https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el7/
```