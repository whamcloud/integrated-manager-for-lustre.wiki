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
* [Install Cygwin package manager ](https://code.google.com/archive/p/apt-cyg/) (optional)

* Clone source
** _git clone git@github.com:intel-hpdd/intel-manager-for-lustre.git_
* Bring up HPC
** _cd intel-manager-for-lustre_
** _make ssi\_tests_

# Troubleshooting and solutions

## Free space
Ensure at least 10 GB of free space is available

## Host-only interfaces
When setting up the cluster, I had issues when using multiple host-only, Virtualbox created, network interfaces. The workaround I used was to change my other, unrelated, VMs to use the same host-only interface as the HPC cluster (10.73.10.0/24).

## VBoxManage attachstorage --comment option
This option has now been removed from the base Vagrantfile, but in version 5.1.26 of Virtualbox on Windows, the _--comment_ of the _VBoxManage attachstorage_ command is not implemented and using it throws an error.

## pdsh and dshbk on Cygwin
Have to be compiled manually … tbc