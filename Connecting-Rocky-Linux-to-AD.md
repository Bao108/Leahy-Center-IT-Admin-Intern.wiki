Changing Domain on Rocky Linux:
- Login in as ROOT or Sudo
- nano /etc/resolv.conf
- Search [Your Domain.local]
- nameserver [WinSRV IP] 
- realm discover [Your Domain.local]
- sudo realm join -U [AD admin user] realm discover [Your Domain.local]
