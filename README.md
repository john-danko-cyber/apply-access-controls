# Apply Access Controls

A CompTIA Security+ course lab (4.4.13 Applied Live Lab: Apply Access Controls) completed in a provided simulated environment. I reviewed how role-based access control is built in Active Directory, set up a write-only drop box folder for contractors, audited and fixed the permissions on an HR folder, and restricted contractor logons by time of day and by computer.

## Summary

The lab network is a fictional company called Structureality (the structureality domain). It has a Windows domain controller, a file server called MS, and several client machines. The scenario was that third-party contractors would work on projects, so shared folders and contractor accounts needed to follow least privilege. Windows leans on a discretionary access control model where an administrator can change permissions at any time, so the lab uses groups to get closer to role-based access control instead.

The lab started with three guided parts before the scored tasks.

**Demo: review the groups.** On the ADMIN machine I opened Active Directory Users and Computers and looked at how the domain follows the AGDLP pattern: accounts go into Global groups that describe a role, Global groups go into Domain Local groups that describe an access level on one resource, and the Domain Local group gets the permission on the folder. The Nonadmins OU held the role groups such as `sec-glo-sales` and `sec-glo-hr`. The Admins OU held the Domain Local groups for read-only and read-write access to each share. I checked a few memberships. `sec-dlc-share-sales-rw` contains both `sec-glo-sales` and `sec-glo-hr`, and because permissions add up, that gives sales staff modify rights. That looked like it might be a design mistake, but reviewing was all I was asked to do, so I left it alone.

**Demo: apply it to the SUPPORT share.** I added the two contractor groups to `sec-dlc-share-support-ro`. On the MS server I set the share permission to Full Control and let the NTFS permissions do the restricting. I turned off inheritance, removed the Users entries, and added the read-only group with Read and execute and the read-write group with Modify. Then I signed in to the CONTRACTOR machine as ContractorA, browsed to `\\MS\SUPPORT`, and confirmed I could read files but not change them.

**Demo: audit effective access.** On the SUPPORT folder I used the Effective Access tab to check what ContractorA can really do (read only), then added the local Administrators group to see the difference (full control).

**Task 1: write-only drop box for COMPLIANCE.** Contractors needed to be able to copy files into `C:\COMPLIANCE` without being able to open, change, or delete them afterward. I created a Domain Local group, `sec-dlc-share-compliance-write`, in the Admins OU and added both contractor groups to it. On the MS server I turned off inheritance on `C:\COMPLIANCE` and removed the Users and CREATOR OWNER entries. I then gave the new group only six advanced permissions: traverse folder, list folder, create files, create folders, write attributes, and write extended attributes, applied to this folder, subfolders, and files, and replaced the child permissions. As ContractorA I copied a file from SUPPORT into COMPLIANCE, and then opening or deleting it was denied.

**Task 2: audit and fix C:\HR.** The report said two people had the wrong access. The rule was that the HR group gets read and write but not full control, and nobody else gets anything. Effective Access showed that Rene had Full control because `sec-dlc-share-hr-rw` was set to Full control, and that Angel could read and list the folder through an Everyone entry with Read and execute. I removed the Everyone entry and changed `sec-dlc-share-hr-rw` from Full control to Modify, with the child permissions replaced. I ran Effective Access again: Rene now has Modify (no Full control, Change permissions, or Take ownership) and Angel has no access at all.

**Task 3: restrict contractor logons.** The rule was that contractors can only log on to the CONTRACTOR machine, and only during one continuous six hour block each day. I set Logon Hours and Log On To on the contractor accounts in the Contractors OU. The VM clock was about 6 PM, so I first picked 3 PM to 9 PM. The logon hours part of the check did not pass with that block (see Troubleshooting), so I redid it as 6 PM to 12 AM on each contractor account. I limited the accounts to the CONTRACTOR computer, which passed. Then I signed in as ContractorA on CONTRACTOR, which worked, and tried ContractorA and ContractorB on the PC machine, which both got blocked.

## My Role

I completed this hands-on in CompTIA's lab on December 10, 2026. I did every task myself on the ADMIN, MS, CONTRACTOR, and PC virtual machines, working as the lab's domain administrator account. Structureality, the host names, and all of the user and group names in this write-up are part of the course lab, not a real workplace or my own network. The write-up is my own.

## Results

| Task | Score |
|---|---|
| Task 1: Create file share with role-based permissions | Pending |
| Task 2: Audit effective permissions on HR | Pending |
| Task 3: Restrict logons | Pending |

## Evidence

### Demo: role groups in the Nonadmins OU

The Nonadmins OU holds the user accounts and the Global security groups that describe roles, such as `sec-glo-sales` and `sec-glo-hr`.

![Active Directory Users and Computers with the Nonadmins OU selected, showing users and Global security groups](screenshots/01-nonadmins-ou-global-groups.png)

### Demo: access level groups in the Admins OU

The Admins OU holds the Domain Local groups that stand for access levels on a resource, such as read-only and read-write on a share.

![Active Directory Users and Computers with the Admins OU selected, showing Domain Local security groups](screenshots/02-admins-ou-domain-local-groups.png)

### Demo: group membership

The read-only sales group contains only the sales role group.

![Properties of sec-dlc-share-sales-ro showing one member, sec-glo-sales](screenshots/03-sales-ro-members.png)

The sales role group contains six users.

![Properties of sec-glo-sales listing its member user accounts](screenshots/04-sec-glo-sales-members.png)

The read-write sales group contains both the sales and HR role groups.

![Properties of sec-dlc-share-sales-rw showing sec-glo-sales and sec-glo-hr as members](screenshots/05-sales-rw-members.png)

### Demo: contractor groups added to the SUPPORT read-only group

I added `sec-glo-contractors-admin` and `sec-glo-contractors-nonadmin` to `sec-dlc-share-support-ro` and the directory confirmed the add.

![Active Directory Users and Computers showing the Add to Group operation completed for the two contractor groups](screenshots/06-contractors-added-to-support-ro.png)

### Demo: SUPPORT share and NTFS permissions

The share level permission is wide open on purpose so the NTFS permissions on the folder do the restricting.

![Share permissions for SUPPORT with Full Control allowed](screenshots/07-support-share-permissions.png)

After I disabled inheritance and removed the Users entries, the folder listed Administrators, SYSTEM, CREATOR OWNER, the read-only group with Read and execute, and the read-write group with Modify.

![Advanced Security Settings for SUPPORT showing the NTFS permission entries](screenshots/08-support-ntfs-permissions.png)

### Demo: ContractorA on the SUPPORT share

Signed in as ContractorA on the CONTRACTOR machine, I could browse and read `\\MS\SUPPORT`.

![File Explorer on CONTRACTOR showing the contents of the SUPPORT share](screenshots/09-contractora-browses-support.png)

Trying to change a file gave File Access Denied, which is the read-only result the group setup is meant to produce.

![File Access Denied dialog when ContractorA tries to change a file in SUPPORT](screenshots/10-contractora-access-denied.png)

### Demo: effective access on SUPPORT

For ContractorA, only the read type permissions have green checks.

![Effective Access list for ContractorA on C:\SUPPORT with only read permissions allowed](screenshots/11-effective-access-contractora.png)

After adding the MS Administrators group, everything is allowed.

![Effective Access list for MS Administrators on C:\SUPPORT with all permissions allowed](screenshots/12-effective-access-with-administrators.png)

### Task 1: the compliance write group

The new Domain Local group `sec-dlc-share-compliance-write` contains both contractor groups from the Contractors OU.

![Properties of sec-dlc-share-compliance-write with the two contractor groups as members](screenshots/13-compliance-write-group-members.png)

### Task 1: the six write-only permissions

The permission entry for the new group on `C:\COMPLIANCE` has only traverse folder, list folder, create files, create folders, write attributes, and write extended attributes ticked.

![Permission entry for COMPLIANCE with the six advanced permissions selected for the compliance write group](screenshots/14-compliance-write-advanced-permissions.png)

### Task 1: final permission list

Users and CREATOR OWNER are gone, the compliance write group shows as Special, and the replace child permissions box is checked.

![Advanced Security Settings for COMPLIANCE showing Administrators, Jaime, SYSTEM, and the compliance write group](screenshots/15-compliance-final-acl.png)

### Task 1: the drop box test

ContractorA could paste a file copied from SUPPORT into `\\MS\COMPLIANCE`.

![ContractorA's File Explorer showing a file pasted into the COMPLIANCE share](screenshots/16-contractora-pastes-into-compliance.png)

Deleting that file was denied.

![File Access Denied dialog when ContractorA tries to delete the pasted file in COMPLIANCE](screenshots/17-contractora-delete-denied.png)

### Task 2: HR before the fix

Effective Access for Rene on `C:\HR` showed Full control and the whole list green.

![Effective Access for Rene on C:\HR starting with Full control allowed](screenshots/18-hr-rene-before-effective-access.png)

![Scrolled Effective Access list for Rene on C:\HR with every permission allowed](screenshots/19-hr-rene-before-full-control.png)

Angel, who should have no access to HR at all, could traverse, list, and read.

![Effective Access for Angel on C:\HR](screenshots/20-hr-angel-before-effective-access.png)

![Scrolled Effective Access list for Angel on C:\HR with read type permissions allowed](screenshots/21-hr-angel-before-read-access.png)

The permission list showed why: `sec-dlc-share-hr-rw` had Full control and an Everyone entry had Read and execute.

![Advanced Security Settings for HR before the fix, with the hr-rw group on Full control and Everyone on Read and execute](screenshots/22-hr-acl-before.png)

### Task 2: HR after the fix

The Everyone entry is removed, `sec-dlc-share-hr-rw` is on Modify, and the replace child permissions box is checked.

![Advanced Security Settings for HR after the fix, with the hr-rw group on Modify and no Everyone entry](screenshots/23-hr-acl-after.png)

Rene now has Modify. Full control, Change permissions, and Take ownership are red. Delete subfolders and files shows red too, which is normal for Modify.

![Effective Access for Rene on C:\HR after the fix](screenshots/24-hr-rene-after-effective-access.png)

![Scrolled Effective Access list for Rene on C:\HR showing Modify level access](screenshots/25-hr-rene-after-modify.png)

Angel now has no access.

![Effective Access for Angel on C:\HR after the fix](screenshots/26-hr-angel-after-effective-access.png)

![Scrolled Effective Access list for Angel on C:\HR with every permission denied](screenshots/27-hr-angel-after-no-access.png)

### Task 3: first logon hours attempt

My first attempt was 3 PM to 9 PM every day, with the VM clock at about 6 PM. This is the setting that did not pass the logon hours check.

![Logon Hours dialog showing Sunday through Saturday from 3:00 PM to 9:00 PM permitted](screenshots/28-logon-hours-3pm-9pm-first-attempt.png)

### Task 3: logon hours after the fix

I redid the block as 6 PM to 12 AM every day, one contractor account at a time. The line under the grid names the cell the cursor is sitting on, not the block, so ignore it.

![Logon Hours dialog for ContractorA Admin with 6 PM to 12 AM permitted every day](screenshots/29-logon-hours-6pm-12am-contractora.png)

![Logon Hours dialog for ContractorB User with 6 PM to 12 AM permitted every day](screenshots/30-logon-hours-6pm-12am-contractorb.png)

### Task 3: limit logons to the CONTRACTOR computer

In Log On To, the only computer on the list is CONTRACTOR.

![Logon Workstations dialog set to The following computers with CONTRACTOR listed](screenshots/31-log-on-to-contractor-only.png)

### Task 3: testing the restrictions

ContractorA signed in on the CONTRACTOR machine, inside the allowed hours.

![ContractorA's desktop on the CONTRACTOR machine after signing in](screenshots/32-contractora-signed-in-on-contractor.png)

On the PC machine, ContractorA was blocked.

![Sign-in screen on the PC machine with ContractorA typed in](screenshots/33-contractora-signin-on-pc.png)

![Message saying the account is configured to prevent you from using this PC, after ContractorA tried to sign in](screenshots/34-contractora-blocked-on-pc.png)

ContractorB got the same message.

![Message saying the account is configured to prevent you from using this PC, after ContractorB tried to sign in](screenshots/35-contractorb-blocked-on-pc.png)

## Troubleshooting and Lessons Learned

- **Logon hours and time zones.** Windows stores logon hours in UTC, not in the local time shown in the dialog. The VM clock seemed to be about six hours behind UTC, so my 3 PM to 9 PM local block would have been saved as 9 PM to 3 AM UTC, which crosses midnight. The lab did not tell me this, so it is my best explanation for why the logon hours part failed while the computer restriction passed. I changed the block to 6 PM to 12 AM local, which ends exactly at midnight, and set it on each contractor account separately. The lesson is that a logon window that crosses midnight, or a time zone offset I did not account for, can change what a "continuous block" really is.
- **Block length.** My first drag on the logon hours grid covered 2 PM to 9 PM, which is seven hours. The caption under the grid shows the exact range, so I fixed it by clearing the 2 PM column and checking the caption again.
- **Saving permission changes.** In the SUPPORT demo, the first check said the Users permissions were still present because my NTFS change had not saved. I opened Advanced again, made the change, and clicked Apply, and then it passed.
- **Elevation prompt after removing Everyone.** Once I removed the Everyone entry on HR, the Effective Access tab asked me to click Continue. That is a UAC elevation prompt. Jaime had been reading the folder only through the Everyone entry, and after it was removed his access came only through the Administrators group, which needs elevation to view.
- **Modify versus Full control.** Modify is enough for people who need to read, write, and delete files. Full control also lets them change permissions and take ownership, which is more than the HR group needs.

## Skills Demonstrated

- Reading an AGDLP role-based access control design in Active Directory Users and Computers
- Creating a Domain Local security group and adding Global groups to it
- Setting NTFS permissions, including disabling inheritance and replacing child permissions
- Building a write-only drop box folder with a small set of advanced permissions
- Using the Effective Access tab to audit what a user or group can really do
- Correcting over-broad permissions (Everyone and Full control) to least privilege
- Restricting logon hours and logon workstations on user accounts, and testing the result from two machines

## Tools Used

- Active Directory Users and Computers
- Windows file and folder Security properties, Advanced Security Settings, and Effective Access
- File Explorer and network shares
- ADMIN, MS, CONTRACTOR, and PC lab virtual machines

## Disclaimer

This is a CompTIA Security+ course lab in a provided simulated environment. ADMIN, MS, CONTRACTOR, PC, Structureality, and the Structureality host, group, and user names are part of the training lab. The screenshots and write-up document my own work in that lab; they do not represent a real production network or employer.
