# Active Directory Helpdesk Lab Project  

This project is a complete Active Directory lab designed to simulate real enterprise helpdesk and junior sysadmin responsibilities. It includes domain controller deployment, OU design, security groups, NTFS permissions, GPOs, drive mappings, password policy enforcement, and user lifecycle management.  

All steps are documented with screenshots across 9 structured folders.

---

## Project Structure  
01-Active Directory Domain Controller Installation  
02-Active Directory OU & User Structure Setup  
03-Active Directory Security Groups & Users  
04-Shared Folder & NTFS Permission Configuration  
05-Client Domain Join & Access Control Validation  
06-Drive Mapping GPO Creation & Department Access Validation  
07-Restrict Control Panel GPO  
08-Password Policy GPO  
09-Disable User Account  

---

## Lab Environment  
- Domain: lab.local  
- Server: Windows Server 2022 (DC01)  
- Client: Windows 10  
- Virtualization: VirtualBox  
- Network: Internal  

---

## Implementation  

### 1. Domain Controller Deployment
- Installed AD DS  
- Promoted to domain controller  
- Created forest: lab.local  
- Configured DNS  

<details><summary>View screenshots</summary>

![Server Manager Dashboard](01-active-directory-domain-controller-installation-and-configuration/01-server-manager-dashboard.png)  
![Select Destination Server](01-active-directory-domain-controller-installation-and-configuration/02-select-destination-server.png)  
![Select Server Roles](01-active-directory-domain-controller-installation-and-configuration/03-select-server-roles.png)  
![Installation Progress](01-active-directory-domain-controller-installation-and-configuration/04-installation-progress.png)  
![Deployment Configuration](01-active-directory-domain-controller-installation-and-configuration/05-deployment-configuration.png)  
![Domain Controller Options](01-active-directory-domain-controller-installation-and-configuration/06-dc-options.png)     

</details>  

---

### 2. OU and User Structure  
- Created full OU structure:

    lab.local  
    ├── Corp  
    │   ├── Users  
    │   │   ├── HR  
    │   │   ├── IT  
    │   │   ├── Sales  
    │   │   └── Finance  
    │   ├── Computers  
    │   └── Groups  
    │       ├── Security  
    │       └── Distribution  
    ├── Service Accounts  
    ├── Admins  
    └── Disabled Users 
- Project validation follows HR user (jsmith)    

<details><summary>View screenshots</summary>

![Open ADUC](02-active-directory-ou-and-user-structure-setup/01-open-aduc-from-tools.png)  
![Create OU](02-active-directory-ou-and-user-structure-setup/02-create-organizational-unit.png)  
![Complete OU Structure](02-active-directory-ou-and-user-structure-setup/03-complete-ou-structure.png)  
![New User Dialog](02-active-directory-ou-and-user-structure-setup/04-new-user-dialog.png)  
![User Details](02-active-directory-ou-and-user-structure-setup/05-new-user-details.png)  
![User Password Options](02-active-directory-ou-and-user-structure-setup/06-user-password-options.png)     

</details>  

---

### 3. Security Groups  
- Created HR-SG, IT-SG, Sales-SG, Finance-SG  
- Added users to respective groups 

<details><summary>View screenshots</summary>

![New Group Menu](03-active-directory-security-groups-and-user-assignment/01-new-group-menu.png)  
![Group Details](03-active-directory-security-groups-and-user-assignment/02-new-group-details.png)  
![Add User to Group](03-active-directory-security-groups-and-user-assignment/03-add-user-to-group.png)  
![Group Membership Confirmation](03-active-directory-security-groups-and-user-assignment/04-group-membership-confirmation.png)      

</details>  

---

### 4. Shared Folders and NTFS Permissions  
- Created departmental shares  
- Set share and NTFS permissions  
- Validated access  

<details><summary>View screenshots</summary>

![Share Permissions HR](04-shared-folder-and-ntfs-permission-configuration/01-share-permissions-hr.png)  
![Security Tab Before NTFS](04-shared-folder-and-ntfs-permission-configuration/02-security-tab-before-ntfs.png)  
![Add HR SG to NTFS](04-shared-folder-and-ntfs-permission-configuration/03-add-hr-sg-to-ntfs.png)  
![NTFS Permissions HR SG](04-shared-folder-and-ntfs-permission-configuration/04-ntfs-permissions-hr-sg.png)     

</details>  

---

### 5. Client Domain Join  
- Joined Windows 10 to domain  
- Verified access allowed/denied correctly  

<details><summary>View screenshots</summary>

![Join Domain System Properties](05-client-domain-join-and-access-control-validation/01-join-domain-system-properties.png)  
![Domain Credentials Prompt](05-client-domain-join-and-access-control-validation/02-domain-credentials-prompt.png)  
![Welcome to Domain](05-client-domain-join-and-access-control-validation/03-welcome-to-domain.png)  
![Domain User Login Screen](05-client-domain-join-and-access-control-validation/04-domain-user-login-screen.png)  
![Access HR Share Run Box](05-client-domain-join-and-access-control-validation/05-access-hr-share-run-box.png)  
![HR Share Opened](05-client-domain-join-and-access-control-validation/06-hr-share-opened.png)  
![Access Denied Finance](05-client-domain-join-and-access-control-validation/07-access-denied-finance.png)   

</details>  

---

### 6. Drive Mapping GPO
- Created Dept Drive Mappings GPO  
- Added H:, S:, I:, F: drives  
- Used item‑level targeting 

<details><summary>View screenshots</summary>

![Create New GPO](06-drive-mapping-gpo-creation-and-department-access-validation/01-create-new-gpo.png)  
![Edit Drive Mapping GPO](06-drive-mapping-gpo-creation-and-department-access-validation/02-edit-dept-drive-mappings-gpo.png)  
![New Mapped Drive](06-drive-mapping-gpo-creation-and-department-access-validation/03-new-mapped-drive.png)  
![Drive Properties](06-drive-mapping-gpo-creation-and-department-access-validation/04-new-drive-properties-general.png)  
![Enable Item Level Targeting](06-drive-mapping-gpo-creation-and-department-access-validation/05-enable-item-level-targeting.png)  
![Select Group Targeting](06-drive-mapping-gpo-creation-and-department-access-validation/06-targeting-editor-select-group.png)  
![Final Drive List](06-drive-mapping-gpo-creation-and-department-access-validation/07-drive-maps-final-list.png)  
![Link Existing GPO](06-drive-mapping-gpo-creation-and-department-access-validation/08-link-existing-gpo.png)  
![Select Drive Mapping GPO](06-drive-mapping-gpo-creation-and-department-access-validation/09-select-dept-drive-mappings-gpo.png)  
![GPUpdate Force](06-drive-mapping-gpo-creation-and-department-access-validation/10-gpupdate-force.png)  
![HR Drive Mapped](06-drive-mapping-gpo-creation-and-department-access-validation/11-hr-drive-mapped.png)     

</details>  

---

### 7. Control Panel Restriction  
- Blocked Control Panel access  

<details><summary>View screenshots</summary>

![Create Restrict Control Panel GPO](07-restrict-control-panel-gpo/01-create-restrict-control-panel-gpo.png)  
![Navigate to Control Panel Policy](07-restrict-control-panel-gpo/02-navigate-to-control-panel-policy.png)  
![Enable Prohibit Control Panel](07-restrict-control-panel-gpo/03-enable-prohibit-control-panel.png)  
![Link GPO to Users OU](07-restrict-control-panel-gpo/04-link-gpo-to-users-ou.png)  
![Select Restrict Control Panel GPO](07-restrict-control-panel-gpo/05-select-restrict-control-panel-gpo.png)  
![Control Panel Restriction Confirmed](07-restrict-control-panel-gpo/06-control-panel-restriction-confirmed.png)    

</details>  

---

### 8. Password Policy GPO  
- Enforced complexity  
- Enforced length  
- Enforced password history  

<details><summary>View screenshots</summary>

![Edit Default Domain Policy](08-password-policy-gpo/01-edit-default-domain-policy.png)  
![Password Policy Path](08-password-policy-gpo/02-password-policy-path.png)  
![Set Maximum Password Age](08-password-policy-gpo/03-set-maximum-password-age.png)  
![Password Policy Final Overview](08-password-policy-gpo/04-password-policy-final-overview.png)  
![Reset Password Weak](08-password-policy-gpo/05-reset-password-weak.png)  
![Password Policy Error](08-password-policy-gpo/06-password-policy-error.png)  
![Reset Password Strong](08-password-policy-gpo/07-reset-password-strong.png)  
![Password Change Confirmation](08-password-policy-gpo/08-password-change-confirmation.png)   

</details>  

---

### 9. Disable User Account
- Disabled jsmith  
- Verified login blocked  

<details><summary>View screenshots</summary>

![Disable Account Menu](09-disable-user-account/01-disable-account-menu.png)  
![Account Disabled Confirmation](09-disable-user-account/02-account-disabled-confirmation.png)  
![Login Disabled Message](09-disable-user-account/03-login-disabled-message.png)     

</details>  

---

## Skills Demonstrated  
- Active Directory Domain Services  
- Group Policy Management  
- NTFS and Share Permissions  
- User and Group Administration  
- Access Control and Troubleshooting  

---

## Contact  
Created by Ella — Aspiring IT Helpdesk / IT Support Professional.  