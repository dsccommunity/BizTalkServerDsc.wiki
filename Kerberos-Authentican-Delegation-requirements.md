In order to solve the problem of launching BizTalk Setup and BizTalk Configuration on remote nodes via DSC configurations, Kerberos Authentican Delegation is required.

The underlying problem being that BizTalk Setup and BizTalk Configuration creates a GUI WinForm even if you state the /silent parameter during launch of respective executable.

To overcome the GUI WinForm problem SysInternals PSExec64.exe is used to launch previously named executables, hence the need for Kerberos Authentication Delegation. 