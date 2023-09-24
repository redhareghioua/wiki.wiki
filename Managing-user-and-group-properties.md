Part of an Azure administrator's task is to understand what can be done from a user and group perspective within Azure AD. Let's take a look at what we can configure for an Azure AD user account:

> * Profile: This is where you can view and update information such as the name, user type, job information, and more.
> * Assigned roles: This setting is where you can view all of the role assignments for that specific account; assignments can be in the form of eligible, active, or expired assignments.
> * Administrative units: This setting displays the AUs that the user is part of.
> * Groups: This setting displays the AD groups that the user is part of.
> * Applications: This setting displays the application assignments.
> * Licenses: This setting displays what licenses are currently assigned to the user account.
> * Devices: This setting shows what devices are associated with the user account, including the join type such as Azure AD joined.
> * Azure role assignments: This setting displays the resources on a subscription level to which the account has access.
> * Authentication methods: This setting displays the authentication contact information, such as the phone number and email address for MFA. From here, you can also set the account to reregister for MFA or revoke current MFA sessions.


Now that we have reviewed all the user properties, let's take a look at the group settings.

Azure AD groups have the following settings available:

> > * Overview: This displays the membership type, the source directory, the object ID, the creation date, and more.
> > * Properties: This setting displays the general settings for the group, such as the group name, the description, the group type, and the membership type, which can be changed here.
> > * Members: This setting displays all of the current members of the group; bulk operations can also be performed from here.
> > * Owners: This setting displays the owners of the group who can modify the group and the members within it.
> > * Administrative units: This setting displays the AUs that the group is part of.
> > * Group memberships: This setting displays all of the security groups that the group belongs to (nested grouping).
> > * Applications: This setting displays the application assignments.
> > * Licenses: This setting displays the licenses that are assigned to the group, which group members will inherit automatically.
> > * Azure role assignments: This setting displays the resources of a subscription level to which the group members have access.
> > * Dynamic membership rules: This setting displays the configuration rules; for dynamic groups, this is where you can change the configuration rules, which will affect the members of the group.


## Managing device settings
Azure AD offers the ability to ensure that users are accessing Azure resources from devices that meet corporate security and compliance standards. Device management is the foundation of device-based conditional access, where you can ensure that access to the resources in your environment is only possible from managed devices.

Device settings can be managed from the Azure portal. To manage your device settings, your device needs to be registered or joined to Azure AD.

To manage the device settings from the Azure portal, you have to perform the following steps:

1. Navigate to the Azure portal by opening https://portal.azure.com/.
2. In the left-hand menu, select Azure Active Directory.
3. In the Azure AD Overview blade, under Manage, select Devices, as follows:

![image](https://github.com/redhareghioua/wiki/assets/7487373/6f5443e9-541c-40a7-8576-758920f1cc77)


The device management blade will open. Here, you can configure your device management settings, locate your devices, perform device management tasks, and review the device management-related audit logs.


4.  To configure the device settings, select Device settings from the left-hand menu. From here, you can configure the following settings, which are shown in the following screenshot:
Users may join devices to Azure AD: Here, you can set which users can join their devices to Azure AD. This setting is only applicable to Azure AD join on Windows 10.
> * Users may register their devices with Azure AD: This setting needs to be configured to allow devices to be registered with Azure AD. There are two options here: None, that is, devices are not allowed to register when they are not Azure AD joined or hybrid Azure AD joined, and All, that is, all devices are allowed to register. Enrollment with Microsoft Intune or MDM for Office 365 requires registration. If you have configured either of these services, All is selected and None is not available.
> * Require Multi-Factor Authentication to register or join devices with Azure AD: Here, you can request that the user is required to perform MFA when registering a device. Before you can enable this setting, MFA needs to be configured for the users who register their devices.
> * Maximum number of devices per user: This setting allows you to select the maximum number of devices that a user can have in Azure AD.
> * Manage Additional local administrators on all Azure AD joined devices: This setting allows you to add additional local administrators for Azure AD joined devices.
> * Manage Enterprise State Roaming settings: This setting provides users with a unified experience across all of their Windows devices and reduces the turnaround time when configuring new devices:


![image](https://github.com/redhareghioua/wiki/assets/7487373/11d17d04-7623-4486-90bb-717b4513f263)

5- To locate your devices, under Manage, select All devices. In this overview, you will see all the joined and registered devices, as follows:

![image](https://github.com/redhareghioua/wiki/assets/7487373/6024b4f3-c8ef-4633-b776-ab9a4021a264)


6- Additionally, you can select the different devices from the list to get more detailed information about the device. From here, global administrators and cloud device administrators can disable or delete the device, as follows:

![image](https://github.com/redhareghioua/wiki/assets/7487373/1b8bac8f-5fcb-4038-bfbe-5180b75eda83)


7- To audit logs, under Activity, select Audit logs. From here, you can view and download the different log files. Additionally, you can create filters to search through the logs, as follows:

![image](https://github.com/redhareghioua/wiki/assets/7487373/180f72df-f16c-4db8-bf0f-8d58a0cd0c9a)

This concludes our section on how to manage your device settings via the Azure portal.

