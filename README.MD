OpenEyes Desktop App Launcher is a Windows utility for the OpenEyes application (www.openeyes.org.uk)
to allow 3rd-party applications to be called from within the OpenEyes web browser session.
E.g, A link in OpenEyes can be used to open the Zeiss FORUM viewer to the current patient.

This is necessary because it is not possible to directly call a command line from a web browser.

We achieve the same outcome by using "URL Protocols". By installing the URL protocol on the local machine,
openeyes can then call links in the format "oelauncher:parameter 1/parameter 2/parameter 3/parameter 4"

The URL Protocol is processed by a Windows batch file located at C:\OpenEyes\oelauncher.cmd


TO INSTALL:
==========
1. Copy the contents of this directory to C:\Program Files\OpenEyes-DesktopAppLauncher
2. Run InstallOELauncher.reg as an adminstrator


WARNING
=======
While every effort has been made to secure the script and make sure that no aribtrary commands can
be executed by malicious web pages, no responsibility can be accepted for the use of this tool. It
is provided WITHOUT WARRANTY.

System adminstrators should ensure that users are unable to change the contents of the oelauncher.cmd file


CHANGING PATHS TO APPLICATIONS
==============================
The DesktopAppLauncher ships with default paths to the applications that it knows how to handle. If your applications are not installed on these paths, then you can edit their location in "_C:\Program Files\openeyes-DesktopAppLauncher\oelauncher.cmd_". This is a text file and can be edited in Notepad

EXTENDING
=========
If you wish to add more applications to the known list of apps that the DesktopAppLauncher can handle, then this can be achieved by adding new ELSE IF blocks to "_C:\Program Files\openeyes-DesktopAppLauncher\oelauncher.cmd_". E.g,

```
ELSE IF "%p1%" equ "NewApp" (
    start "" "C:\Program Files (x86)\NewApp\NewApp.exe -param1 %p2%" -param2 %p3%"
    goto exit
)
```

PREVENTING THE CHROME PROMPT
============================

Chrome will prompt the user to allow oelauncher.cmd to launch, with a checkbox to always allow for links of this type. Usually, if the user ticks the box and presses 'Allow' then they should not be asked again. However, it is possible to prevent this box from ever showing...

This prompt is controlled by the Chrome/Edge `AutoLaunchProtocolsFromOrigins` policy.

See the below articles for how to control this policy. This is most likely going to need to be setup by your IT team as a group policy:

### Edge

- [Policy reference](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/autolaunchprotocolsfromorigins)
- [How to configure Edge with Group Policy](https://learn.microsoft.com/en-us/deployedge/configure-microsoft-edge)

### Chrome

- [Policy reference](https://chromeenterprise.google/policies/#AutoLaunchProtocolsFromOrigins)
- [How to set Chrome policies on managed PCs](https://support.google.com/chrome/a/answer/187202?hl=en)

The protocol to allow is `oelauncher`. You can allow from all websites (using `*`), or only from your openeyes website (as https://my.oe.url). E.g.

```json
[
  {
    "allowed_origins": [
      "my.oe.url",                      <-----
      "http://staging.my.oe.url:8081"   <-----
    ],
    "protocol": "oelauncher"            <-----
  },
  {
    "allowed_origins": [
      "https://example.com",
      "https://.mail.example.com"
    ],
    "protocol": "msteams"
  },
  {
    "allowed_origins": [
      "*"
    ],
    "protocol": "msoutlook"
  }
]
```

## Chome 77+
In Chrome 77, google made a change that forces the prompt for external applications to always show, which can be quite annoying. To restore the option for users to choose to 'always use this':
* Add a `DWORD-value` named `ExternalProtocolDialogShowAlwaysOpenCheckbox` to `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\` and set the value to `1`
* Restart chrome
* The "always use this" check box should now be available in the prompt.

NOTE: This regisrty key can also be set via group policy
