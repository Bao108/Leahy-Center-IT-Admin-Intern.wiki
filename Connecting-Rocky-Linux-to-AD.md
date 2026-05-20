# Active Directory Joining on Rocky Linux

Changing Domain on Rocky Linux:
- Open Terminal
- Login in as ROOT or use Sudo
- nano /etc/resolv.conf
- Search [Your Domain.local]
- nameserver [WinSRV IP] 
- realm discover [Your Domain name]
- sudo realm discover [Your Domain.*]
- sudo realm join -U [AD admin user] [Your Domain.*]
