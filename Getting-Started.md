##Prerequisites 
OS: Windows Server 2008 R2/Windows 7 or greater
Powershell: v3.0 or greater
Box: Application setup in the development portal and Enterprise Management

##Windows Registry Keys
The Box Powershell SDKv2 stores token, refresh token, timestamps and other information in the Windows Server registry HKLM:\Software hive. Creating the required registry keys requires administrative privileges on the server. Accessing the keys will also require administrative privileges unless permissions are changed to the account that runs the SDK.

##Initialization
