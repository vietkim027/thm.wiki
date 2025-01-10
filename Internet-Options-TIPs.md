# Internet Options Tips
`control.exe inetcpl.cpl,,4` : Direct Access to Internet Options (Connections TAB)<br>

Direct add domain to Exceptions box:<br>
`set proxy proxy-server="http=myproxy;https=sproxy:88" bypass-list="*.contoso.com"`<br>
(Run this command under netsh winhttp context).<br>
Full command:<br>
`netsh winhttp set proxy proxy-server="http=myproxy;https=sproxy:88" bypass-list="*.contoso.com"`<br>

Method 2:<br>
Run CMD As Administrator then type theses commands:<br>
`Reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v "ProxyEnable" /t REG_DWORD /d "1" /f`
<br>
`Reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v "ProxyServer" /t REG_SZ /d "http://viet.kim:80" /f`
<br>
`reg add "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /t REG_SZ /v ProxyOverride /d "abc.viet.kim;localhost" /f`
***
More Update Tips Videos: https://youtube.com/@giapca<br>
@Copyright https://bloggeroffer.blogspot.com
