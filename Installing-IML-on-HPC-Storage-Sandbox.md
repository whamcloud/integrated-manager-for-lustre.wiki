## Prerequisites:
Please refer to https://github.com/intel-hpdd/vagrantfiles on how to create a virtual HPC storage cluster with vagrant before attempting to install IML.

## Notes:
- You will be logging into your vagrant box as the vagrant user, which has the ability to run with root privilege. When running as root, you will need to specify the vargrant user's password. The password is `vagrant`. 

## Installing IML:
1. Verify the following vagrant plugins are installed:
```
vagrant plugin install vagrant-vbguest
vagrant plugin install vagrant-shell-commander
```

2. Obtain the desired build from http://jenkins.lotus.hpdd.lab.intel.com/
3. Install epel-release and configure necessary repos on each virtual machine:

```
vagrant sh -c '\
sudo yum -y install epel-release && \
sudo yum-config-manager --add-repo https://copr.fedorainfracloud.org/coprs/managerforlustre/manager-for-lustre/repo/epel-7/managerforlustre-manager-for-lustre-epel-7.repo && \
sudo yum-config-manager --add-repo http://mirror.centos.org/centos/7/extras/x86_64/ && \
sudo ed <<EOF /etc/yum.repos.d/mirror.centos.org_centos_7_extras_x86_64_.repo
/enabled/a
gpgcheck=1
gpgkey=http://mirror.centos.org/centos/RPM-GPG-KEY-CentOS-7
.
wq
EOF
'
```
4. Exit from the vagrant box and scp the build to the /tmp directory in your admin node. For example, if your admin node is running on port 2200 (you can verify this with `vagrant ssh-config`) and the build is in your Downloads folder:
```
scp -P 2200 ~/Downloads/ee-3.1.1.0.tar.gz vagrant@127.0.0.1:/tmp
# password is "vagrant"
```
5. ssh into the admin box and install the build:
```
vagrant ssh
[vagrant@ct7-adm ~]$ su -
[vagrant@ct7-adm ~]$ cd /tmp
[vagrant@ct7-adm ~]$ tar xvf <buildname>.tar.gz
[vagrant@ct7-adm ~]$ cd <build folder>
[vagrant@ct7-adm ~]$ ./install --no-dbspace-check
```
6. Update the /etc/hosts file on your computer to include the following line:
```
127.0.0.1 ct7-adm.lfs.local
```
7. Finally, test that a connection can be made to IML by going to the following link in your browser:
https://ct7-adm.lfs.local:8443
