Test Cycle:

[IML 4.0.0 GA]

Test Case:

[IML Email Notification Check]

Description:

Steps:

| # | Action | Expected Result | Notes | Status | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | Prerequisites: IML installed on HPC Storage Sandbox as outlined in https://github.com/intel-hpdd/intel-manager-for-lustre/wiki/Installing-IML-on-HPC-Storage-Sandbox |   |   | Passed |   |
| 2 | Optional: Manually test Postfix using the following command on the IML adm (adm.lfs.local) node: echo &quot;Test mail from postfix&quot; | mail -s &quot;Test Postfix From Command Line&quot; YOUR\_EMAIL | Email received. |   | Passed |   |
| 3 | Don&#39;t restart chroma until any host additions are complete...  Setup IML to send email notifications: On the IML node (vagrant ssh adm; sudo –s), create /usr/share/chroma-manager/local\_settings.py and add the following values as two separate lines: EMAIL\_SENDER = &quot;YOUR\_EMAIL&quot;EMAIL\_HOST = &quot;localhost&quot; Save the file. Restart IML for changes to take effect using the following command: chroma-config restart | IML stopped and restarted without errors. |   | Passed |   |
| 4 | Login to the IML web interface as &quot;user/passwrd&quot;. Click the &quot;Account&quot; link in the upper right corner.Verify that the email for the user goes to an email address you have access to. If not, change it to one you do. | In the Details tab, Email, First name, and Last name are set correctly |   | Passed |   |
| 5 | Click the &quot;Email Notifications&quot; tab. Check &quot;Clear All&quot;. Check &quot;Host contact alert&quot; and click &quot;Save Selections&quot;. | Dialog closed and no errors occurred. |   | Passed |   |
| 6 | If power control has not been added and is not green, setup power control before proceeding. Otherwise after running the next step you will either have to get someone to restart your node, reboot the server hosting your cluster, or re-provision your cluster. This is because the next step will shut down a server and if shutdown is run without having power control configured, you will not be able to bring the server back into a usable state without intervention. |   |   | Passed |   |
| 7 | Open the Alerts section of the Notifications panel and dismiss all alerts. Shutdown a server that has been added to IML. Open the Alerts section of the Notifications panel and wait for the Host contact alert to appear. Note that the Shutdown command is used because the speed at which reboot operations occur on dev clusters is too short to guarantee that a &quot;lost contact&quot; state will occur with the host. | Expected alert appeared. |   | Passed |   |
| 8 | Check for a new email for the alert at the email address attached to the user. Note: It could take ~5 mins to show up | Email received:  New Chroma Alerts: 2017-11-05 20:39:39.364474+00:00 Command Reboot(mds1.lfs.local) failed  |   | Passed |   |

Modified Date:

11/06/2017

Status:

Passed
