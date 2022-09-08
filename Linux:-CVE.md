## CVE
```
(echo;read -p "What is the CVE (CVE-####-####)?: " CVE; cat /etc/redhat-release; rpm -q glibc; grep installonly_limit /etc/yum.conf; rpm -q glibc --changelog | grep $CVE; uptime)
```