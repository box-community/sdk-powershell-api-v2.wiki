##syncADgroups.ps1 
[Source](https://github.com/box-community/box-powershell-sdk-v2/blob/master/samples/syncADgroups.ps1)

This sample will sync the groups and memberships from Active Directory to Box.  Using this sample requires a Box developer account and the ability to read groups and membership in Active Directory - specifically all the groups in the AD group BoxSyncedGroups.  All memberships and groups will be pushed to Box, so _any groups that exist in Box and not in AD will be deleted!_

##SetQuota.ps1 
[Source](https://github.com/box-community/box-powershell-sdk-v2/blob/master/samples/SetQuota.ps1)

This sample will change the quota for all users to the amount specified in the $quota variable. The default value of the variable is -1, which will set all users quota to Unlimited.
