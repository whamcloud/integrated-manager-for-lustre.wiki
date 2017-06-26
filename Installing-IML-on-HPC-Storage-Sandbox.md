## Prerequisites:
Please refer to https://github.com/intel-hpdd/vagrantfiles on how to create a virtual HPC storage cluster with vagrant before attempting to install IML.

## Instructions:
1. Verify the following vagrant plugins are installed:
```
vagrant plugin install vagrant-vbguest
```

2. Obtain the desired build from http://jenkins.lotus.hpdd.lab.intel.com/
3. Run the following commands on the admin box:

```
yum install epel-release
yum-config-manager --add-repo https://copr.fedorainfracloud.org/coprs/managerforlustre/manager-for-lustre/repo/epel-7/managerforlustre-manager-for-lustre-epel-7.repo
yum-config-manager --add-repo http://mirror.centos.org/centos/7/extras/x86_64/
```
4. Add the following to /etc/yum.repos.d/mirror.centos.org_centos_7_extras_x86_64_.repo:
   * gpgcheck=1
   * gpgkey=http://mirror.centos.org/centos/RPM-GPG-KEY-CentOS-7

5. scp the build to the `adm` node and copy into the /tmp directory.
```
scp -P 2200 ~/Downloads/ee-3.1.1.0.tar.gz vagrant@127.0.0.1:/tmp
```
6. Install the build:
```
su -
cd /tmp
tar xvf <buildname>.tar.gz
cd <build folder>
./install --no-dbspace-check
```