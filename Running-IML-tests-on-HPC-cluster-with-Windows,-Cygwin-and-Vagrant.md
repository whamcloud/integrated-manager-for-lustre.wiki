# Description

Using Cygwin (*nix like interface on Windows), Vagrant and Virtualbox installed on Windows, run the IML source Makefile 'ssi_tests' target.

This will, in turn, first destroy any existing HPC cluster created by the makefile, then run the base Vagrantfile _intel-manager-for-lustre/Vagrantfile_ (with command _vagrant up_) to bring up a functional HPC cluster, before proceeding to run the tests.

# Windows environment

Specifications of my setup are as follows:
* Windows 8.1 Enterprise
* VirtualBox 5.1.26
* Vagrant 1.9.7
* Cygwin 2.8.2(0.313/5/3) x86_64

To setup, install the following packages:

* [Install Virtualbox](https://www.virtualbox.org/wiki/Downloads)
* [Install Vagrant](https://www.vagrantup.com/downloads.html) and then add Vagrant bin directory to system path
* [Install Cygwin](https://cygwin.com/install.html), selecting make, bash, git and vim packages and perform the relevant configuration of openssh network access (including proxies if needed)
* [Install Cygwin package manager](https://code.google.com/archive/p/apt-cyg/) (optional)

* Clone source
_git clone git@github.com:intel-hpdd/intel-manager-for-lustre.git_

* Bring up HPC
_cd intel-manager-for-lustre_
_make ssi\_tests_

# Troubleshooting and solutions

## Free space
Ensure at least 10 GB of free space is available

## Host-only interfaces
When setting up the cluster, I had issues when using multiple host-only, Virtualbox created, network interfaces. The workaround I used was to change my other, unrelated, VMs to use the same host-only interface as the HPC cluster (10.73.10.0/24).

## VBoxManage attachstorage --comment option
This option has now been removed from the base Vagrantfile, but in version 5.1.26 of Virtualbox on Windows, the _--comment_ of the _VBoxManage attachstorage_ command is not implemented and using it throws an error.

## Compiling pdsh (including dshbak) on Cygwin
Have to be compiled manually …

### install automake, libetool, autoconf
### [download pdsh source](https://sourceforge.net/projects/pdsh/?source=typ_redirect)
### _./configure_ command gives cannot guess build type so ...
http://git.savannah.gnu.org/gitweb/?p=config.git;a=blob_plain;f=config.sub;hb=HEAD
http://git.savannah.gnu.org/gitweb/?p=config.git;a=blob_plain;f=config.guess;hb=HEAD
config.guess needs to be updated in package configure dir, copy from above locations into pdsh-2.26/configure/
### install gcc-{core,g++} libgcc1 gdb make
_./configure_ should then complete
### after _make && make install_
$ /usr/local/bin/pdsh
pdsh@tanabarr-MOBL1: module path "/usr/local/lib/pdsh" insecure.
pdsh@tanabarr-MOBL1: "/usr/local/lib": Owner not root, current uid, or pdsh executable owner
pdsh@tanabarr-MOBL1: Couldn't load any pdsh modules

attempted to install into a different path using --prefix= .. when configuring
not successful, problem with not being to change permissions of core cygwin dirs
https://github.com/hilmiller/pdsh/issues/16
link suggests removing checks, not a good idea but might be a necessary workaround:
comment out call to "_path_permissions_ok()" in src/pdsh/mod.c

because pdsh usually runs with rsh, not ssh, and we don't have that on Cygwin (and we don't want to have to), configure --with-ssh.

Forum reports that people have had trouble compiling pdsh with dynamic modules (meaning Libs?)

could try with --prefix=/home/tanabarr which might mean we can avoid the security risk by patching 

./configure --with-ssh --enable-static-modules --prefix=/home/`username`
make && make install

(when retrying install remove /usr/local/{lib,bin}/pdsh*)

when successful, instead of errors to do with pdsh modules, get "no remote hosts specified" or similar

because we have installed in home dir, need to add /home/`username`/bin to system path

Netcat (nc) needs to be installed

## Working around "stdout is not a tty" error when using vagrant cli
downgrade from vagrant 1.9.7->1.9.6
https://github.com/mitchellh/vagrant/issues/8780
https://github.com/mitchellh/vagrant/issues/8833
https://github.com/mitchellh/vagrant/issues/8764
various commands failing within Makefile due to inability to parse output of vagrant cli calls
this is a bug and workaround is to use version 1.9.6 rather than the most recent 1.9.7

## Work around missing getaddrinfo in Cygwin
https://cygwin.com/ml/cygwin/2006-02/msg00531.html
http://pdplab.it.uom.gr/teaching/gcc_manuals/gnulib.html
...
nc now failing with vm3: nc: read failed (0/4): Broken pipe
tbc
...

# References
* https://stackoverflow.com/questions/4810996/how-to-resolve-configure-guessing-build-type-failure
* http://web.cecs.pdx.edu/~pkwong/ECE103_files/Resources/Compiler/C_GNU/GCC_Installation/How_to_Install_Cygwin+GCC.htm
* https://sourceforge.net/p/pdsh/mailman/message/290492/