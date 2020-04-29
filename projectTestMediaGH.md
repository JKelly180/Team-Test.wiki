Mapped drives

12 December 2018

17:11

 

![This is not right. HKEY shows physically mounted devices. Network
mapped drives are located in HKCU\\Network The letters under Network are
the drive letters. Patrick Burnett 16 Sign in Proposed as answer by
doctorcb Thursday, September 24 2015 4:58 PM Wednesday, October 10, 2012
7:35 PM ](ProjectTestMediaGH/media/image1.png)

Finding it in regsitry

 

Can't use get-itemproperty $RegPath/Childitem as it gives the wrong
path.

 

You can however pass the $regPath/Childitem through the pipe to it like
so:

 

$mappedDrive | Get-ItemProperty

Get the current user hive:
<http://www.tomshardware.co.uk/forum/53707-45-load-hive-script-line>

 

Get-childitem of C:\\users\\ and then pull the name.

 

Do if statement with regex matching to see if it is something DOT
something

 

Or Get-ChildItem C:\\Users\\\*.\*

Or Get-ChildItem C:\\Users\\ | where {$\_.Name -like "\*.\*"}

 

 

 

Input into array like so:

$testusers = Get-ChildItem C:\\Users\\\*.\* | select -ExpandProperty
name

Can't use $mappedDrive.name as this provides the path for the key.

 

Use this instead: $mappedDrive.PSChildName

 

So with v1.3 I am shadow copying the NTUSER file to the C:\\ drive in
case the user is currently logged on (speaking of, I could do a test and
see what the currently logged on user is and then only shadow copy that
ntuser (should still copy the rest in case and it makes cleaning up the
temp files much easier), this would speed up the process massively).
With this I need to get the acl of the original file otherwise the acl
will show as the builtin\\administrators

 

Need to clean the created mapped drives folder after each user

 

Another way of doing this would be to just get the SID of the user and
search HKEY\_Users for it

Can pull the full domain\\username from AD/POSH by searching across all
3 domains.

$domains = "uhsm.nhs.uk", "xcmmc.nhs.uk", "xtrafford.nhs.uk"

Foreach $domain in $domains{  
 

If($adUserinfo = (Get-ADUser -Server $domain -Identity $user -Properties
msds-principalname).{msds-principalname}){

 

$aduserInfo  
}

$regSid = (\[Microsoft.Win32.RegistryKey\]::OpenRemoteBaseKey("users",
"pc34483")).opensub

key("S-1-5-21-1241122235-1374125306-1540833222-414073", $true)

 

I can view remote reg entries with this. I could use $regSid =
(\[Microsoft.Win32.RegistryKey\]::OpenRemoteBaseKey("users", "pc34483"))
and then use the .getsubkeynames() method and pipe that into an array
and call it in a foreach loop. Then get the subkeynames of that but load
up subkey SID\\Network.

 

E.G:

$regSIDNetwork =
(\[Microsoft.Win32.RegistryKey\]::OpenRemoteBaseKey("users",
"pc34483")).opensubkey("S-1-5-21-1241122235-1374125306-1540833222-414073\\Network",
$true)

 

$regSIDNetwork.getsubkeynames()

 

 

 

 

 

 

 

 

 

 

 

 

Packaging BAHA

01 March 2019

10:03

 

<https://itsupport.mft.nhs.uk/WorkOrder.do?woMode=viewWO&woID=648745&&fromListView=true>

[\\\\fs02\\Chris.Drop\\BAHA](file://fs02/Chris.Drop/BAHA)

PC31783

 

 

 

Migrating DB groups

11 March 2019

17:47

Do the server team have a list of servers that have been migrated and
what theyhave been migrated to?

1.  > Get list of all CMMC groups (and SID)
    
    1.  > Get all descriptions/info

<!-- end list -->

1.  > Get list of all CARE groups (and SID)

2.  > Join together on csv or in powershell object

3.  > Make new AD group in CARE, populate fields in PS object

4.  > Populate description, info in CARE AD group

>  
> 
>  
> 
>  

1.  > Migrate over the group policy for it
    
    1.  > Get an xml of the current shortcuts, filter out the lines that
        > don't have a DB group
    
    2.  > Pull the access version
    
    3.  > Replace the DB name, search for the line that has the db name
        > you want, change db and SID
        
        1.  > May need to search by SID for the line and then do a regex
            > to replace whatever the group name is

>  

 

OFFICE11 = 2003

OFFICE12 = 2007

OFFICE14 = 2010

 

 

Updating New G2 to Release candidate

17 April 2019

09:23

 

Only the live copies would need to be updated, however, it seems like
there is no easy way to read this information.

 

It does store the database it is connecting to within C:\\Program
Files\\G2 Speech\\SpeechReport Windmill\\G2WindmillClient.exe.config

 

It may be an option to get list of all clients that have new G2
installed, run a script that scrapes that file and checks what server it
is connecting to.

 

 

 

(get-content "[\\\\PCXXXXX\\C$\\Program Files\\G2 Speech\\SpeechReport
Windmill\\G2WindmillClient.exe.config](file://PCXXXXX/C$/Program%20Files/G2%20Speech/SpeechReport%20Windmill/G2WindmillClient.exe.config)").configuration.{system.servicemodel}.client.endpoint
| select address | ? {$\_ -like "\*g2-appdev:\*"}

 

\[bool\]((get-content "[\\\\pc26161\\c$\\Program Files\\G2
Speech\\SpeechReport
Windmill\\G2WindmillClient.exe.config](file://pc26161/c$/Program%20Files/G2%20Speech/SpeechReport%20Windmill/G2WindmillClient.exe.config)")
-like "\*G2-app:\*")

 

 

 

 

Create collection based off baseline and the exclude that collection
from deployment

 

 

Always on VPN

21 May 2019

10:44

 

Checking if the TPM is enabled and ready: Get-TPM

This will give a list of properties of the TPM, including the
manufacturer ID in text format (This can be looked up online to find the
exact manufacturer)

 

Use Get-TpmEndorsementKeyInfo on a machine with an enabled TPM chip to
list the Endorsement Key (EK) info.

Drill down with the following properties to get the Manufacturer
Certificate properties:

(Get-TpmEndorsementKeyInfo).ManufacturerCertificate.Extensions

You then want to filter the extensions for one with an OID.Value of
"1.3.6.1.5.5.7.1.1" like so:

(Get-TpmEndorsementKeyInfo).ManufacturerCertificates.Extensions | ?
{$\_.OID.value -eq "1.3.6.1.5.5.7.1.1"}

Then format the extension so that it is easily readable:

((Get-TpmEndorsementKeyInfo).ManufacturerCertificates.Extensions | ?
{$\_.OID.value -eq "1.3.6.1.

5.5.7.1.1"} ).format($true)

It will present an output similar to the below:

![](ProjectTestMediaGH/media/image2.png)

Use the URL to download the TPM EK cert

 

<https://www.ncsc.gov.uk/collection/end-user-device-security/platform-specific-guidance/eud-security-guidance-windows-10-1809>

 

 

ScriptX

23 May 2019

10:04

 

C:\\Program Files (x86)\\Common Files\\MeadCo ScriptX\\system - Location
of SMbroker

 

 

Custom Sound upgrade

04 June 2019

09:44

Upon first open of Custom Sound, the database requires to be manually
upgraded.

 

Also make sure to retire the old group.

 

 

 

Needs AuditBase installed first

 

 

BitLocker Recovery Key AD Delegation

05 June 2019

12:26

 

Create an RBAC group for this that is appropriately named

Right click on the OU you want to delegate access to

![](ProjectTestMediaGH/media/image3.png)

Select the group you just created to delegate the access

![Delegation of Control Wizard or Select one or more users or groups to
whom you want to delegate control Selected users and groupe Rd-AD
Bitbcker Recovery Key Admins (CMMC\\RB-AD Bitbcker Recover
](ProjectTestMediaGH/media/image4.png)

Press 'Next' and then choose to create a custom task

![Delegation of Control Wizard Tæks to You can select common tasks or
customize your own C) Delegate the following common taske Create.
delete. and manage user accounts Reset user passwords and force password
change at next Bgon Read all user information Create. delete and manage
groups Modfythe membership of a group Manage Group Policy links Generate
Resultant Set of Policy (Planning) @Create a custom task to delegate
](ProjectTestMediaGH/media/image5.png)

Press 'Next' and then press the radio button to apply this only to
select objects.

Choose the msFVE-RecoveryInformation objects object and then press
'Next' again

![Delegation of Control Wizard Mive Type Indicate the scope of the task
you want to delegate Delegate control of C) This folder existing objects
in this folder and creation of new objects in this folder @Only the
following objects in the folder msExchVIrtuaIDirectory objects \[3
msExchWebServicesVHtuaIDirectory objects Z\] msFVE-RecoveryInformation
objects msieee80211 -Policy objects mslmaging-PostScanPocessobjects
msImaging-PSPs objects Create selected objects in this folder Delete
selected objects in this folder ](ProjectTestMediaGH/media/image6.png)

Now give the group 'Full control':

![Delegation of Control Wizard Select the permissions you want to
delegate Show these permissions General Z\] Property-specific Creation
'deletion of specific child objects P emission e Z\] Full Control Z\]
Read Z\] Read Al Properties Z\] Write Al Properties Z\] Read admin
Description ](ProjectTestMediaGH/media/image7.png)

 

 

 

CustomSound 5.3

07 June 2019

15:24

 

Local database on PC22811

Username:

Cochlearclinical

Password:

Audte1ius$

 

 

 

Wythenshawe ED

10 June 2019

23:13

 

VBScript to disconnect active sessions\#

 

Dim SelfServSHELL

Dim SelfServEXE

 

Set SelfServSHELL = Wscript.CreateObject("WScript.Shell")

SelfServEXE = """C:\\Program Files (x86)\\Citrix\\ICA
Client\\SelfServicePlugin\\SelfService.exe"" -disconnectapps"

 

SelfServSHELL.Run SelfServEXE,1,True

 

 

 

Dell detection

24 June 2019

17:43

ound it - DUP exit codes

<http://en.community.dell.com/techcenter/enterprise-client/w/wiki/3462.dup-bios-updates.aspx>

/s = silent; /r = reboot; /f = forcefully downgrade

'Code   Meaning           Description

\-1     Cancel            User manually canceled the update when using
the GUI.

0      Successful        This value isn’t returned for BIOS updates
because they always require a reboot. 0 would be returned from a DUP
that doesn’t require a reboot.

1      General failure   There are probably many cases when this value
is returned. One case when this value is returned is when the hard
dependency BIOS version was not already installed on the system. Another
common case is when incompatible command line options are used together.

2      Reboot required   This value is returned when a successful update
happens and just the /s option is used.

3      Soft dependency failure  One example when this value is returned
is when a system is updated to the same BIOS version that is already
installed or a system is rolled back to an older BIOS version. This
failure can be overridden with the /f option.

4      Hard dependency failure  This value is returned when some
required dependency was not met. Try running the update again with the
log option (/l="C:\\mylog.txt") to get more detailed failure
information. This failure cannot be overridden with the /f option.

5      Hard error        The update doesn't apply to the system (OS not
supported, model not supported, etc). This failure cannot be overridden
with the /f option.

6      Rebooting system  This value is returned when a successful update
happens and both the /s and /r options are used.

7      Invalid password or password validation failure  This value is
returned when there is a password error. If an administrator uses the /s
option and forgets to supply a password, then a password prompt will not
be displayed. If an administrator supplies the wrong password, then a
prompt is displayed though.

8      Unknown

9      RPM verification failed  This value does not apply to Windows
operating systems.

 

*From
\<<https://www.dell.com/community/Desktops-General-Read-Only/OP990-BIOS-Upgrade-Exit-Error/td-p/4329030>\>*

 

SELECT \* FROM Win32\_ComputerSystem WHERE Model LIKE "%%"

  - > OptiPlex 3020M - OptiPlex\_3020M\_A15
    
      - > Dell Optiplex 3020 Micro
    
      - > OptiPlex 3020M

  - > OptiPlex 3050 - OptiPlex\_3050\_1.12.1.exe
    
      - > Dell 3050
    
      - > Dell Optiplex 3050 Micro

  - > OptiPlex 3040 - OptiPlex\_3040\_1.11.3
    
      - > OptiPlex 3040
    
      - > Dell Optiplex 3040 Micro

  - > Latitude 7480 - Latitude\_7x80\_1.15.1

  - > Latitude E5570 - Latitude\_E5x70\_Precision\_3510\_1.21.4

  - > Latitude E7250 - E7250A21

  - > Latitude E7270 - Latitude\_E7x70\_1.21.6

  - > Latitude 7280 - Latitude\_7x80\_1.15.1

  - > Latitude 7480 - Latitude\_7x80\_1.15.1

 

 

Smoking in pregnancy

25 June 2019

14:24

 

Chris Harris: chris@intermedical.co.uk

Email him to get the licence transferred.

 

Activation requires admin rights.

 

 

SCCM Rules

18 July 2019

17:31

 

[Add-CMDeviceCollectionQueryMembershipRule](https://docs.microsoft.com/en-us/powershell/module/configurationmanager/add-cmdevicecollectionquerymembershiprule)

 

*From
\<<https://www.google.com/search?rlz=1C1GCEU_enGB841GB842&ei=lZ0wXeyYKsiegQb0opagDw&q=new+collection+rule+sccm+opwershell&oq=new+collection+rule+sccm+opwershell&gs_l=psy-ab.3..33i160.1254.3295..3445...0.0..0.126.1063.8j3......0....1..gws-wiz.......0i71j33i22i29i30j33i21j33i13i21.XSbjxSR5SI8&ved=0ahUKEwist7WE8b7jAhVIT8AKHXSRBfQQ4dUDCAo&uact=5>\>*

 

 

 

C:\\ drive access

02 August 2019

09:23

 

  - > Get a list of all the top level folder structure of PCs in enable
    > C:\\ drive access for any PC in old structure or enable c:\\ drive
    > access.

  - > Build another collection of PCs with any drive other than C that
    > is a hard disk

 

 

WYT Printers

23 September 2019

17:24

 

So the original setup was 1 & 2 are complete random messes, 3 & 4 were
supposed to be load balanced but Desktop was lazy and only used 3.

5 & 6 are the zebra printers and are load balanced to this address:
v-uhsm-prs

7 & 8 are Withington only and are setup to the load balanced address of
v-uhsm-prsa

 

 

 

 

 

 

Print drivers cannot be changed if the printer is currently being
shared.

 

HP Universal Print Driver may not allow colour printing by default, in
order to change this per printer, go to 'Device Settings' in the printer
properties and turn on the Automatic Configuration property. You may
also need to change the 'Device type' property to Colour

 

 

Scripting Job Input Bin aka Trays

HP Universal Printing Print Ticket:

ns0000:Tray1

ns0000:Tray2

ns0000:Tray3

ns0000:ManualFeed

 

 

Setting printer permissions for RBAC usage, template SDDL:

 

G:SYD:(A;;LCSWSDRCWDWO;;;S-1-5-21-1473479936-4073525436-1171204433-2122)(A;OIIO;RPWPSDRCWDWO;;;S-1-5-21-1473479936-4073525436-1171204433-2122)(A;CI;SWRC;;;WD)(A;OIIO;RPWPSDRCWDWO;;;AC)(A;CI;SWRC;;;AC)(A;OIIO;RPWPSDRCWDWO;;;S-1-15-3-1024-4044835139-2658482041-3127973164-329287231-3865880861-1938685643-461067658-1087000422)(A;CI;SWRC;;;S-1-15-3-1024-4044835139-2658482041-3127973164-329287231-3865880861-1938685643-461067658-1087000422)(A;OIIO;RPWPSDRCWDWO;;;CO)(A;OIIO;RPWPSDRCWDWO;;;S-1-5-21-1473479936-4073525436-1171204433-8301)(A;CI;SWRC;;;S-1-5-21-1473479936-4073525436-1171204433-8301)(A;;LCSWSDRCWDWO;;;BA)(A;OICIIO;LCSWRPWPSDRCWDWO;;;BA)(A;CI;LCSWSDRCWDWO;;;S-1-5-21-1473479936-4073525436-1171204433-8448)(A;OIIO;RPWPSDRCWDWO;;;S-1-5-21-1473479936-4073525436-1171204433-8448)

 

 

Dashboard for tracking deployment stats

23 January 2020

19:29

 

SCCM has built in deployment monitoring, however, you have to use the
SCCM console for it or use SQL/WMI.

I want to build a powershell script that looks up the data for the
deployment stats and reports it to a dashboard, with alerts for
threshold failures etc.

 

The base WMI query is:

SELECT \* FROM SMS\_AppDeploymentStatus WHERE AssignmentID = '16777909'
AND PolicyModelID = '17145542' AND StatusType = 1 AND AppStatusType = 1

SELECT \* FROM SMS\_AppDeploymentErrorStatus WHERE AssignmentID = '' AND
PolicyModelID = '' AND StatusType = '' AND AppStatusType = ''

 

AssignmentID and PolicyModelID can be pulled using get-cmdeployment
-collectionName ''

 

AppStatusType and StatusType is an integer and can be the following
values:

  - > 1 - Success

  - > 2 - InProgress

  - > 3 - RequirementsNotMet

  - > 4 - Unknown

  - > 5 - Error

Use the Status class to check if there are any errors and if so, find
out types of errors with the error status class which will show error
codes

EnforcementState:

| 1000 | Success                                        |
| ---- | ---------------------------------------------- |
| 1001 | Already Compliant                              |
| 1002 | Simulate Success                               |
| 2000 | In progress                                    |
| 2001 | Waiting for content                            |
| 2002 | Installing                                     |
| 2003 | Restart to continue                            |
| 2004 | Waiting for maintenance window                 |
| 2005 | Waiting for schedule                           |
| 2006 | Downloading dependent content                  |
| 2007 | Installing dependent content                   |
| 2008 | Restart to complete                            |
| 2009 | Content downloaded                             |
| 2010 | Waiting for update                             |
| 2011 | Waiting for user session reconnect             |
| 2012 | Waiting for user logoff                        |
| 2013 | Waiting for user logon                         |
| 2014 | Waiting To Install                             |
| 2015 | Waiting Retry                                  |
| 2016 | Waiting For Presentation Mode                  |
| 2017 | Waiting For Orchestration                      |
| 2018 | Waiting For Network                            |
| 2019 | Pending App-V Virtual Environment Update       |
| 2020 | Updating App-V Virtual Environment             |
| 3000 | Requirements not met                           |
| 3001 | Host Platform Not Applicable                   |
| 4000 | Unknown                                        |
| 5000 | Deployment failed                              |
| 5001 | Evaluation failed                              |
| 5002 | Deployment failed                              |
| 5003 | Failed to locate content                       |
| 5004 | Dependency installation failed                 |
| 5005 | Failed to download dependent content           |
| 5006 | Conflicts with another application deployment  |
| 5007 | Waiting Retry                                  |
| 5008 | Failed to uninstall superseded deployment type |
| 5009 | Failed to download superseded deployment type  |
| 5010 | Failed to updating App-V Virtual Environment   |

 

*From
\<<https://thewintelpro.co.uk/sccm-enforcement-state-message-ids/>\>*

* *

 

 

 

This DLL allows you to translate error codes like SCCM as long as it is
in an INT format: \[System.Reflection.Assembly\]::LoadFrom("C:\\Program
Files (x86)\\Microsoft Configuration
Manager\\AdminConsole\\bin\\SrsResources.dll")

\[SRSResource.Localization\]::GetErrorMessage("$ErrorCode","en-gb")

 

 

VDI Printers

12 February 2020

13:06

 

![Machine generated alternative text: 12:57 PM Think this is the right
installer VMWare Horizon 7hMediaWMware\\7QVMware-UEM-g.2.O 12:58 PM It
has some GPO elements doesn't it? Briggs \[IT\] 12:sg PM it replaces
certain GPO functionality its a collection of smart groups based on the
endpoint that is connecting into VDI and then policies to apply based on
that 12:sg PM No meant the install has some GPO stuff right? Briggs PM
don't think so ycn\_l need to point it at a shared folder 100 PM I
understand the gist of LIEM though. No worries, thank ycu. Briggs \[IT\]
1,013 PM but its based on zip and ini files 1,02 PM What's the shared
folder? Briggs \[IT\] 1,02 PM Thank you: And just to double check are
the smart groups done through LIEM or UMS? Sorry for the badgering but
once got this dcwn wont need to bother you again ype a new message
](ProjectTestMediaGH/media/image8.png)

 

**UEM**

 

**Adding igels to UEM smart groups:**

![Machine generated alternative text: Personalization Refresh Community
- Ashton PCC Community - Bridgewater Community - Gorton South Community
- Levenshulme user Environment Condition Sets Application Migration
Group 3} Tag Create Edit Duplicate Import Export Remove Find References
Condition Sets Configure Configure Condition Sets once and apply them
within the Personalization, User Environment and Application Migration
features. Community Alex Park Community - Cheetham Hill Community
Charlton Community Cornerstone Community - Gorton Community Harpurhey
Community - Harpurhey ClinicRo... Community Longsight Community Moss
Side Community Newton Heath Community Newton Silk Mill Community -
Oakwood Community - Old Moat Community - Pendleton Gateway Label ACTIVE
ACTIVE ACTIVE ACTIVE- ACTIVE ACTIVE ACTIVE ACTIVE ACTIVE ACTIVE ACTIVE
ACTIVE ACTIVE ACTIVE ACTIVE ACTIVE ACTIVE ACTIVE Tag Replacing Uniprint
Delivered Printer Replacing Uniprint Delivered Printer Replacing
Uniprint Delivered Printer Replacing Uniprint Delivered Printer
Replacing Uniprint Delivered Printer Replacing Uniprint Delivered
Printer Replacing Uniprint Delivered Printer No Printers in Uniprint
Replacing Uniprint Delivered Printer Replacing Uniprint Delivered
Printer Replacing Uniprint Delivered Printer Replacing Uniprint
Delivered Printer Replacing Uniprint Delivered Printer Replacing
Uniprint Delivered Printer Replacing Uniprint Delivered Printer
Replacing Uniprint Delivered Printer Replacing Uniprint Delivered
Printer Replacing Uniprint Delivered Printer
](ProjectTestMediaGH/media/image9.png)

 

 

 

Just Enough Administration

20 February 2020

13:33

 

<https://docs.microsoft.com/en-us/powershell/scripting/learn/remoting/jea/role-capabilities?view=powershell-5.1>

 

 

Nightingale Kiosks

02 April 2020

15:46

 

  - > Created new OU on the CMMC domain to house Auto-Logon accounts:
    > xCMMC.nhs.uk/ADUsers/NightingaleKiosks

  - > PCs will use accounts created on the CMMC domain to auto-logon.
    > The user accounts will follow the naming scheme of username =
    > hostname of device

  - > Each account will have a different password

  - > This will be injected into the registry using the AutoLogon
    > sysinternals tool.

  - > Two scripts have been created and can be found here:
    > [\\\\fs02.xcmmc.nhs.uk\\workspace.team\\Projects\\Nightingale\\Kiosk](file://fs02.xcmmc.nhs.uk/workspace.team/Projects/Nightingale/Kiosk)
    > PCs
    
      - > CreateKioskPCAccounts.ps1 - This bulk creates user accounts on
        > the CMMC domain matching PC hostnames to be used as kiosks. It
        > pulls the hostnames to be used from a file in the same folder
        > called 'KioskPCHostnames.csv'. This can be one column but
        > needs a header of 'Hostname'. This will create another CSV in
        > the same folder called 'AccountPasswordsAndUsernames.csv'
        > which contains the usernames and passwords for all the
        > accounts and is used by the next script.
    
      - > AddAutoLogonAccount.ps1 - This script remotely adds each of
        > the above created accounts as the AutoLogon account to the
        > corresponding hostname. It pulls the usernames and passwords
        > from the previously created file
        > 'AccountPasswordsAndUsernames.csv'

  - > Will most likely need to prevent users from locking the PC but
    > this can also be remedied by just rebooting the machine

  - > Will need to prevent the machines form sleeping/locking, can be
    > done via SCCM power management.
