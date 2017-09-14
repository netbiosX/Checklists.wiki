# ICMP

# WebDAV

This method uses the WebDAV protocol and more specifically the display name of **PROPFIND** responses in order to deliver the payload. Since the communication and the delivery of the payload will performed via the **PROPFIND** responses it will not drop anything into disk. On the defense side the svchost.exe process and it is proxy aware.

[WebDAVC2](https://github.com/Arno0x/WebDavC2) implements this technique and it will automatically start a WebDAV server and produce three stagers that needs to be executed on the target.

* BAT Stager
* 2x Office Macros  

![WebDAVC2](https://pentestlab.files.wordpress.com/2017/09/webdavc2.png)

The BAT stager is based-64 encoded and it will deleted once it is executed.  

![](https://pentestlab.files.wordpress.com/2017/09/webdavc2-bat-stager.png)

When the agent binary is sent to the stager it will open a shell.

![](https://pentestlab.files.wordpress.com/2017/09/webdavc2-implant-execution.png)

All the commands will be delivered through the WebDAV server.

![](https://pentestlab.files.wordpress.com/2017/09/webdavc2-executing-commands.png)

[WebDavDelivery](https://github.com/Arno0x/WebDavDelivery) is the server side part of **WebDAVC2** and can be used as a standalone tool for delivery of arbitrary files. The tool will encode the stager as base-64 and it will deliver it into chunks of 250 characters long (limitation of WebDAV).

![](https://pentestlab.files.wordpress.com/2017/09/webdav-server-serving-payload-into-chunks.png)

The PowerShell script and the macros that exist in this tool will perform the PROPFIND request which will trigger the execution of the payload.

![](https://pentestlab.files.wordpress.com/2017/09/webdav-propfind-request-via-powershell.png)

A sample of the PROPFIND responses that will generated can be seen below:

![](https://pentestlab.files.wordpress.com/2017/09/webdav-profind-responses.png)

![](https://pentestlab.files.wordpress.com/2017/09/webdav-payload-via-propfind-responses.png)

# Website Keyword

This method uses a specific keyword that exists on a website in order to execute a payload. The following elements are required to implement this attack:

* Metasploit Meterpreter 
* PowerShell Script
* Office Macro
* Website keyword

Metasploit Meterpreter will act as a command and control tool and the PowerShell script and office macro as the implants. The office macro contains also a registry key that will execute this attack every time that the legitimate user logs in so persistence is achieved.

The [C2Code](https://github.com/enigma0x3/Powershell-C2) PowerShell script implements this attack by triggering the payload only when the keyword exists on the website that it has been given.

![](https://pentestlab.files.wordpress.com/2017/09/c2code-powershell-script.png)

The PowerShell script needs to executed on the target host. The Payload will executed directly from the memory of the PowerShell process evading detection by antivirus and endpoint solutions.

![](https://pentestlab.files.wordpress.com/2017/09/c2code-implant.png)

Metasploit multi handler module will receive the connection.

![](https://pentestlab.files.wordpress.com/2017/09/c2-website-keyword-meterpreter.png)

Commands can be executed against the target through the new meterpreter session.

![](https://pentestlab.files.wordpress.com/2017/09/c2-website-keyword-sysinfo.png)

The office macro implements the above technique but also maintains persistence by creating a registry key that will automate the task above every time that the legitimate user logs in.

![](https://pentestlab.files.wordpress.com/2017/09/c2code-excel-macro.png)

When the user open the weaponised document that contains the macro the payload will executed.

![](https://pentestlab.files.wordpress.com/2017/09/c2code-running-excel-macro.png)

A new meterpreter session will open.

![](https://pentestlab.files.wordpress.com/2017/09/c2-website-keyword-excel-macro-shell.png)

When access is not required deleting the keyword will avoid the payload execution.
