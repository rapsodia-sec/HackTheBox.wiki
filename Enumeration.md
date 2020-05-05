## FTP Services
**ftp-vulnerability-scan** - Nmap can be leveraged to scan FTP services for known vulnerabilities.

**Example Syntax:**

> nmap -sV -Pn -vv -p [PORT] --script=ftp-anon,ftp-bounce,ftp-libopie,ftp-proftpd-backdoor,ftp-vsftpd-backdoor,ftp-vuln-cve2010-4221 [IP]


***

**ftp-default** - Hydra can be utilized to check FTP services for default credentials.

**Example Syntax:**

> hydra -s [PORT] -C ./wordlists/ftp-default-userpass.txt -u -f [IP] ftp


***

## HTTP/S Services
**Nmap Scripts** - Nmap can be leveraged to scan the service via the Nmap Scanning Engine (NSE). This is helpful when attempting to identify vulnerabilities or potential avenues of attack.

**Example Syntax:**

> nmap -Pn -sV -sC -vvvvv -p[PORT] [IP] -oA [OUTPUT]


***

**Nikto** - Nikto is a web application scanner that looks for thousands of vulnerabilities. This is something you should kick off early and review the results once the scan has completed.

**Example Syntax:**

> nikto -o "[OUTPUT].txt" -p [PORT] -h [IP]

***

**Whatweb** - Whatweb identifies websites and provides insight into the respective web technologies utilized within the target website.

**Example Syntax:**

> whatweb [IP]:[PORT] --color=never --log-brief="[OUTPUT].txt"



***



**CeWL** - CeWL creates customer wordlists based on a specific URL by crawling the web page and picking relevant words. This can be utilized to assist in bruteforcing web page logins.

**Example Syntax:**

If http:

> http://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"

If https:

> https://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"


***


**wafw00f** - Wafw00f identifies if a particular web address is behind a web application firewall.

**Example Syntax:**

If http:

> wafw00f http://_[IP]_:_[PORT]_, "http,https,ssl,soap,http-proxy,http-alt"

If https:

> wafw00f https://_[IP]_:_[PORT]_, "http,https,ssl,soap,http-proxy,http-alt"

***

**w3m** - w3m can be utilized to quickly grab the robots.txt from a website.

**Example Syntax:**

> w3m -dump _[IP]_/robots.txt


***


**Gobuster** - Gobuster is a directory/file busting tool for websites written in Golang. This tool can be run multiple ways, but two main busting strategies are almost always used:
1. Utilize a wordlist of common files/directories.
2. Utilize a wordlist of common cgis.

**Common Directory Busting Example Syntax:**

If http:

> gobuster -w /usr/share/wordlists/SecLists/Discovery/Web_Content/common.txt -u http://[IP]:[PORT] -s "200,204,301,307,403,500"

If https:

> gobuster -w /usr/share/wordlists/SecLists/Discovery/Web_Content/common.txt -u https://[IP]:[PORT] -s "200,204,301,307,403,500"

**Common CGI Busting Example Syntax:**

If http:

> gobuster -w /usr/share/wordlists/SecLists/Discovery/Web_Content/cgis.txt -u http://[IP]:[PORT] -s "200,204,301,307,403,500"

If https:

> gobuster -w /usr/share/wordlists/SecLists/Discovery/Web_Content/cgis.txt -u https://[IP]:[PORT] -s "200,204,301,307,403,500"



***

**Dirbuster** - Dirbuster is a java application designed to brute force web directories/file names. This application can be configured to utilize your preferred wordlist. 

**Example Syntax:**

> gobuster -w /usr/share/wordlists/SecLists/Discovery/Web_Content/common.txt -u http://[IP]:[PORT] -s "200,204,301,307,403,500"

***

**Netcat Banner Grab** - Netcat can be used to grab the service banner of the running application.

**Example Syntax:**

> nc -v -n -w1 [IP] [PORT]


***

**Netcat Banner Grab** - Curl can be used to grab the service banner of the running application.

**Example Syntax:**

> curl -i [IP]


***

**X11 Screenshot** - X11 Screenshot can be used to take a screenshot of the web page.

**Example Syntax:**

> bash ./scripts/x11screenshot.sh [IP]


***


## LDAP Services
**LDAPSearch** - LDAPSearch can be utilized to locate and retrieve directory entries.

**Example Syntax:**

> ldapsearch -h [IP] -p [PORT] -x -s base


***

## MSSQL Services
**mssql-vulnerability** - Nmap can be leveraged to scan MsSQL for Known vulnerabilities.

**Example Syntax:**

> nmap -vv -sV -Pn -p [PORT] --script=ms-sql-info,ms-sql-config,ms-sql-dump-hashes --script-args=mssql.instance-port=%s,smsql.username-sa,mssql.password-sa [IP]


***


**mssql-default** - Hydra can be utilized to check the MsSQL database for default credentials.

**Example Syntax:**

> hydra -s [PORT] -C ./wordlists/mssql-default-userpass.txt -u -f [IP] mssql


***

## MySQL
**mysql-vulnerability** - Nmap can be leveraged to scan MySQL for Known vulnerabilities.

**Example Syntax:**

> nmap -sV -Pn -vv -script=mysql-audit,mysql-databases,mysql-dump-hashes,mysql-empty-password,mysql-enum,mysql-info,mysql-query,mysql-users,mysql-variables,mysql-vuln-cve2012-2122 [IP] -p [PORT]


***


**mysql-default** - Hydra can be utilized to check the MySQL database for default credentials.

**Example Syntax:**

> hydra -s [PORT] -C ./wordlists/mysql-default-userpass.txt -u -f [IP] mysql


***

## HTTP/S Services
**Showmount** - Showmount can be utilized to show NFS shares.

**Example Syntax:**

> showmount -e [IP]


***

## MsSQL
**oracle-version** - Metasploit can be leveraged to scan the Oracle DB to find the respective version.

**Example Syntax:**

> msfcli auxiliary/scanner/oracle/tnslsnr_version rhosts=[IP] E


***


**oracle-sid** - Metasploit can be utilized to enumerate the Oracle DB SID.

**Example Syntax:**

> msfcli auxiliary/scanner/oracle/sid_enum rhosts=[IP] E


***

**oracle-** - Hydra can be used to check for default Oracle DB credentials.

**Example Syntax:**

> hydra -s [PORT] -C ./wordlists/oracle-default-userpass.txt -u -f [IP]


***

## MsSQL
**postgres-default** - Hydra can be utilized to check the Postgres database for default credentials.

**Example Syntax:**

> hydra -s [PORT] -C ./wordlists/postgres-default-userpass.txt -u -f [IP] postgres


***

## RDP Services
**rdp-sec-check** - RDP security settings can be enumerated via rdp-sec-check.

**Example Syntax:**

> perl ./scripts/rdp-sec-check.pl [IP]:[PORT],


***

## RDP Services
**ncrack** - Ncrack can be utilized to brute force RDP services.
**Example Syntax:**

> ncrack -vv --user administrator -P /usr/share/wordlists/rockyou.txt rdp://[IP]


***

## RPC Services
**rpcinfo** - rpcinfo can be utilized to enumerate RPC services.

**Example Syntax:**

> rpcinfo -p [IP]


***

## SMB Services
**samrdump** - samrdump communicates with the Security Account Manager Remote interface from the MSRPC suite. It lists system user accounts, available resource shares and other sensitive information exported through this service.

**Example Syntax:**

> python /usr/share/doc/python-impacket-doc/examples/samrdump.py [IP] [PORT]/SMB


***

**smbenum** - smbenum can be utilized to enumerate smb shares.

**Example Syntax:**

> bash ./scripts/smbenum.sh [IP]


***

**smbenum** - smbenum can be utilized to enumerate smb shares.

**Example Syntax:**

> bash ./scripts/smbenum.sh [IP]


***

**enum4linux** - SMB shares can be enumerated via enum4linux.

**Example Syntax:**

> enum4linux [IP]

***

**enum4linux** - SMB shares can be enumerated via enum4linux.

**Example Syntax:**

> enum4linux [IP]


***

**smb-enum-users-rpc** - Users can be enumerated through SMB services via RPCClient.

**Example Syntax:**

> bash -c \"echo 'enumdomusers' | rpcclient [IP] -U%\"


***

**smb-enum-admins** - Net can be utilized to enumerate Domain Administrators via SMB shares.

**Example Syntax:**

> net rpc group members \"Domain Admins\" -I [IP] -U%


***

**smb-enum-groups** - Nmap can be utilized to enumerate groups via SMB.

**Example Syntax:**

> nmap -p[PORT] --script=smb-enum-groups [IP] -vvvvv


***

**smb-enum-shares** - Nmap can be utilized to enumerate shares via SMB.

**Example Syntax:**

> nmap -p[PORT] --script=smb-enum-shares [IP] -vvvvv

***

**smb-enum-sessions** - Nmap can be utilized to enumerate logged in users via SMB.

**Example Syntax:**

> nmap -p[PORT] --script=smb-enum-sessions [IP] -vvvvv

***

**smb-enum-policies** - Nmap can be utilized to password policies via SMB.

**Example Syntax:**

> nmap -p[PORT] --script=smb-enum-domains [IP] -vvvvv

***

**smb-null-sessions** - Rpcclient can be utilized to check for null sessions.

**Example Syntax:**

> bash -c \"echo 'srvinfo' | rpcclient [IP] -U%\"

***

**smb-vulnerability** - Nmap can be utilized to check SMB services for known vulnerabilities.

**Example Syntax:**

> nmap -sV -Pn -vv -p [PORT] --script=smb-vuln* --script-args=unsafe=1 [IP]

***

**nbtscan** - Nbtscan finds the IP address, NetBIOS computer name, logged-in user name and MAC address via SMB.

**Example Syntax:**

> nbtscan -v -h [IP]

***

**Manual Browsing** - SMB Shares should be enumerated manually whenever possible.

**Example Syntax:**

> smbclient -L INSERTIPADDRESS

> smbclient //INSERTIPADDRESS/tmp

> smbclient \\\\INSERTIPADDRESS\\ipc$ -U john

> smbclient //INSERTIPADDRESS/ipc$ -U john

> smbclient //INSERTIPADDRESS/admin$ -U john

> winexe -U username //INSERTIPADDRESS "cmd.exe" --system

***

## SMTP Services
**smtp-enum-vrfy** - Metasploit can utilize the VRFY verb to enumerate SMTP servers.

**Example Syntax:**

> smtp-user-enum -M VRFY -U /usr/share/metasploit-framework/data/wordlists/unix_users.txt -t [IP] -p [PORT]

***

**smtp-enum-expn** - Metasploit can utilize the EXPN verb to enumerate SMTP servers.

**Example Syntax:**

> smtp-user-enum -M EXPN -U /usr/share/metasploit-framework/data/wordlists/unix_users.txt -t [IP] -p [PORT]


***

**smtp-enum-rcpt** - Metasploit can utilize the RCPT verb to enumerate SMTP servers.

**Example Syntax:**

> smtp-user-enum -M RCPT -U /usr/share/metasploit-framework/data/wordlists/unix_users.txt -t [IP] -p [PORT]


***

## SNMP Services
**snmpcheck** - snmpcheck can be used to enumerate SNMP devices.

**Example Syntax:**

> snmpcheck -t [IP]


***
