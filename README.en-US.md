# IDS-basedSnort

An intrusion detection system based on Snort and MySQL.

## General Approach

1. Install the Apache service starter.
2. Install the MySQL database.
3. Download PHP.
4. For the above three steps, using AppServ is recommended as it is well-integrated and simplifies the process.
5. [Related Resources](https://cloud.189.cn/web/share?code=VVNvemyiaaEf) (Access Code: zqr7)
6. Place the snort path in `c:\snort` !!! Otherwise, you will have to configure the paths manually, which is tedious.
7. Start AppServ, log in to localhost, and modify the web page content according to the PDF. Do not modify `snort/etc/snort.conf`, as it is already configured.
8. You can run `c:\snort\bin\snort -i1 -c c:\snort\etc\snort.conf -l c:\snort\log -T` to check for errors.
9. Main point: the value after `-i` is the network interface index. Use `snort -W` in the bin directory to check your index. Generally, choose the index where the network interface description matches the manufacturer's name; however, since there were no descriptions on this computer, I found the correct one by trial and error.
10. `c:\snort\bin\snort -i1 -c c:\snort\etc\snort.conf -l c:\snort\log -A fast` can write records into `log\alert.ids` for review.
11. `c:\snort\bin\snort -i1 -c c:\snort\etc\snort.conf -l c:\snort\log -dev` refreshes the base to observe intrusions.

## Common Errors

1. Pay attention to the network interface selection. If nothing appears in `alert.ids` after running the snort command, it is most likely an incorrect network interface.
2. When debugging, you can keep only one rule, such as in `local.rules`:
`alert icmp any any -> $HOME_NET any (msg:"SNORT：any host ping this host";sid:201900003; rev:1;)` to see if the base shows an ICMP alert.

## Notice

The startup script is located in the `bin` directory; set the value after `-i` to your own network interface index.
Attack3 fetches the local machine IP by default; for virtual environments, you can assign the IP as a constant.
