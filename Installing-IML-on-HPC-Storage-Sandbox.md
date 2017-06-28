## Prerequisites:
Please refer to https://github.com/intel-hpdd/vagrantfiles on how to create a virtual HPC storage cluster with vagrant before attempting to install IML.

## Notes:
- You will be logging into your vagrant box as the vagrant user, which has the ability to run with root privilege. When running as root, you will need to specify the vargrant user's password. The password is `vagrant`. 

## Enabling synced folders
The vagrant file under ~/vagrant-projects/vhpc will setup a cluster that will allow us to install IML and quickly be able to add servers. If you would like to run this as a development environment, you will need to map your repos folder on your local machine to some location on the `adm` virtual machine. As it turns out, creating such a mapping is very easy. Open your vagrant file under ~/vagrant-projects/vhpc and add the following line under the `Create an admin server for the cluster` section:
```
adm.vm.synced_folder "/Users/uname/repos/", "/repos", type: "rsync"
```
In the example above, this will map `/Users/uname/repos/` on your local machine to `/repos` on the virtual machine. Modify the path such that it matches where your repos exist. If you already started your vagrant cluster you will need to reload it with:
```
vagrant reload
```
Now, ssh into the `adm` virtual machine and run `ls /repos`. You should now see your repos on your virtual machine.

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
scp -P 2200 ~/Downloads/ee-3.1.1.0.tar.gz vagrant@127.0.0.1:~
# password is "vagrant"
```
5. ssh into the admin box and install the build:
```
vagrant ssh
[vagrant@ct7-adm ~]$ sudo chown root ee-3.1.1.0.tar.gz
[vagrant@ct7-adm ~]$ sudo chgrp root ee-3.1.1.0.tar.gz
[vagrant@ct7-adm ~]$ mv ~/<buildname>.tar.gz /tmp
[vagrant@ct7-adm ~]$ su - # password is `vagrant`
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

## Adding Servers
You should now be able to see IML when navigating to https://ct7-adm.lfs.local:8443. Click on the login link at the top right and log in as the admin. Next, go to the server configuration page and add the following servers:
```
ct7-mds[1,2].lfs.local,ct7-oss[1,2].lfs.local
```
This will take some time (around 20 to 30 minutes) but all four servers should add successfully.

## Configuring Interfaces
Once all servers have been added, each server will need to know which interface should be assigned the lustre network. Navigate to each server detail page by clicking on the server link. Scroll to the bottom of the server detail page where you will see a list of network interfaces. Click on the `Configure` button and you will be given the option to change the network driver and the network for each interface. 

The vagrant file indicates that the lustre network will run on 10.73.20.x. If `Lustre Network 0` is specified for a different IP address, you will need to change its interface to `Not Lustre Network` and update the network for 10.73.20.x to use `Lustre Network 0`. It is very important that Lustre Network 0 is specified on the correct interface; otherwise, creating a filesystem will fail. Make sure that all servers have been updated where appropriate.
