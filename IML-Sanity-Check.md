Test Cycle:

[IML 4.0.0 GA](https://jama4.intel.com/perspective.req?docId=19356810&amp;projectId=276)

Test Group

Test Case:

[Sanity Check](https://jama4.intel.com/perspective.req?docId=19355947&amp;projectId=276)

Description:

Steps:

| # | Action | Expected Result | Notes | Status | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | Create a Virtual HPC Storage Cluster with Vagrant as outlined in https://github.com/intel-hpdd/vagrantfiles | The vagrant nodes listed below with the current machine states: adm                    running mds1                   running mds2                   running oss1                    running oss2                    running c1                        running c2                        running  |   | Passed |   |
| 2 | Install IML on HPC Storage Sandbox as outlined in [https://github.com/intel-hpdd/intel-manager-for-lustre/wiki/Installing-IML-on-HPC-Storage-Sandbox](https://github.com/intel-hpdd/intel-manager-for-lustre/wiki/Installing-IML-on-HPC-Storage-Sandbox)  | IML is installed successfully. |   | Passed |   |
| 3 | Load IML on the browser using this link: https://adm.lfs.local:8443. Try using Chrome and Firefox. | IML is loaded successfully on both browsers and the user is able to login and navigate through the menu options. |   | Passed |   |
| 4 | Using the GUI add 4 servers. Click on the &quot;Servers&quot; tab and add the following servers: mds[1,2].lfs.local,oss[1,2].lfs.local with a managed storage server profile.  Configure interfaces on each node as explained in [https://github.com/intel-hpdd/intel-manager-for-lustre/wiki/Installing-IML-on-HPC-Storage-Sandbox](https://github.com/intel-hpdd/intel-manager-for-lustre/wiki/Installing-IML-on-HPC-Storage-Sandbox) | fence-agents-vbox installs without any errors. fake\_ipmi\_vbox.py completes without any errors. | fake\_ipmi\_vbox.py still hangs on the first attempt. Need to run fake\_ipmi\_vbox in the background and kill the process manually | Passed |   |
| 5 |  Configure Power Control using the following steps: vagrant sh -c &quot;sudo yum install -y fence-agents-vbox&quot; adm oss1 oss2 mds1 mds2vagrant ssh adm sudo -s cd /usr/share/chroma-manager python./scripts/fake\_ipmi\_vbox.py #Enter the IP Address of your VM Host: 10.0.2.2 and your system user/password | GUI processes the changes and does not raise an error. |   | Passed |   |
| 6 | Add the power control information for the servers. Click on the &quot;Power Control&quot; tab Add a BMC for mds1, mds2, oss1, and oss2. Wait one minute and refresh the page. | All &quot;outlets&quot; show green on the power control page. |   | Passed |   |
| 7 | Create a new filesystem (Instructions on Creating Filesystem at https://github.com/intel-hpdd/intel-manager-for-lustre/wiki/Installing-IML-on-HPC-Storage-Sandbox) using the volumes such that the MGT and MDT are on mds1.lfs.local and mds2.lfs.local as a secondary server, and 1 OSTs are on oss1.lfs.local. Do not use the remaining server yet. The server assignments will come. | Filesystem creation command completes green. |   | Passed |   |
| 8 | Install lustre-client on ct7-c1.lfs.local and mount the lustre filesystem using the following steps:vagrant ssh c1sudo -syum-config-manager --add-repo [https://downloads.hpdd.intel.com/public/lustre/lustre-2.10.1/el7/client/](https://downloads.hpdd.intel.com/public/lustre/lustre-2.10.1/el7/client/)echo &#39;gpgcheck=0&#39; &gt;&gt; /etc/yum.repos.d/downloads.hpdd.intel.com\_public\_lustre\_lustre-2.10.1\_el7\_client\_.repo yum -y install lustre-client mkdir -p /mnt/fs/ #Use the mount command from the Filesystem Detail -&gt; View Client Mount Information to mount the client on the filesystem. | File system is created and mounted without any errors. Command &quot;lsmod | grep lustre&quot; on the client node will show: lustre                826285  4  lmv                   217543  2 lustre mdc                   187938  2 lustre lov                   300850  4 lustre ptlrpc               1339614  8 fid,fld,lmv,mdc,lov,mgc,osc,lustre obdclass             1722699  12 fid,fld,lmv,mdc,lov,mgc,osc,lustre,ptlrpc lnet                  483926  6 mgc,osc,lustre,obdclass,ptlrpc,ksocklnd libcfs                411704  12 fid,fld,lmv,mdc,lov,mgc,osc,lnet,lustre,obdclass,ptlrpc,ksocklnd |   | Passed |   |
| 9 | Configure Lustre file striping (file systems has the ability to stripe data over multiple OSTs) by running the following command on the client node: lfs setstripe -c -1 /mnt//  Configure the Jobstats by running the following command on the mgs node (usually mds1): lctl conf\_param .sys.jobid\_var=procname\_uid | Command completes without erro |   | Passed |   |
| 10 | Write a file to the filesystem to make sure all stats data gets populated using the following commands on the client node: dd if=/dev/urandom of=/mnt//testfile1.txt bs=1G count=1 cp /mnt/fs/testfile1.txt /mnt//testfile2.txt; lfs df -h | Command completes without error. UUID                       bytes        Used   Available Use% Mounted on fs-MDT0000\_UUID             1.7G       25.8M        1.5G   2% /mnt/fs[MDT:0] fs-OST0000\_UUID             2.8G      132.2M        2.4G   5% /mnt/fs[OST:0] fs-OST0001\_UUID             2.8G      132.6M        2.4G   5% /mnt/fs[OST:1] filesystem\_summary:         5.6G      264.8M        4.8G   5% /mnt/fs |   | Passed |   |
| 11 | Open the IML Dashboard and verify data begins appearing in the graphs.  On the OST Balance charts, verify that the data is distributed between all the storage targets. Verify that Jobstarts is enabled and displays jobstats by clicking on Jobstats on the main menu or on the Read/Write Heat Map on the Dashboard.  | Graphs display data write activity. Data is distributed between all storage targets Jobstats is enabled and can be displayed |   | Passed |   |
| 12 | Stop each target individually, in this order, waiting for it to complete between each: MGT, MDT, each OST. | The commands to stop the targets complete successfully (Green). |   | Passed |   |
| 13 | In the upper-left of the page, click Actions; Start and wait for the filesystem to start. | The command to start the filesystem completes successfully (Green). All targets are started on their respective primary servers. All alerts and warnings clear. |   | Passed |   |
| 14 | In the upper-left of the page, click Actions -&gt; Stop and wait for the filesystem to stop. | The command to stop the filesystem completes successfully (Green). |   | Passed |   |
| 15 | In the upper-left of the page, click Actions -&gt; Start and wait for the filesystem to start to get the system back to a normal state | The command to start the filesystem completes successfully (Green). All targets are started on their respective primary servers. |   | Passed |   |
| 16 | Go to Configuration -&gt; Servers and select &quot;Stop LNet&quot; for the metadata (mds) server | The command to Stop LNet completes successfully (Green) The targets running on the mds are all stopped. |   | Passed |   |
| 17 | Go to Configuration -&gt; Servers and select &quot;Start LNet&quot; for the metadata (mds) server. Go to the filesystem and select Start from the dropdown o the stopped target. | The command to Start LNet completes successfully (Green) The targets running on the mds are all starts successfully |   | Passed |   |
| 18 | Open the Status page, click the Common Searches dropdown and click Search commands. | System status is green. Verify that all commands are green, the text messages end with &quot;successful&quot; and all fields have values filled-in. |   | Passed |   |
| 19 | Verify that failover and failback work by rebooting a server (mds1 for example) all the targets that use the server as the primary server should failover to the secondary server | Target should failover to the secondary server with no issues. WarningTargetFailoverAlert is present |   | Passed |   |
| 20 | Once the target is on the failover server, test failback from dropdown menu from the GUI for that target | Target should failback to the primary server with no issue. Warning TargetFailoverAlert is cleared |   | Passed |   |
| 21 | Verify the help page for IML GUI Click on help for various tabs | The page will open and display information corresponds to the open tab in the IML GUI |   | Passed |   |

Assigned to:

Yahia Hamidi

Modified Date:

11/01/2017

Status:

Passed

Project:

IML