## Maldet
### Updates
#### ClamAV
```
fresclam
```
#### Maldet
```
maldet -u
```
#### Quarantine Check (1=on,0=off)
```
grep ^quarantine_hits /usr/local/maldetect/conf.maldet
```
#### Maldet (run-all)
```
maldet -b -a /hom?/?/public_html/
```
#### Maldet (one account)
```
(echo;read -p "What is the cPanel username?: " user; maldet -b -a /hom?/$user/public_html/)
```
#### Filescout results
_Output to filescout.[date]_
```
for x in $(cut -d':' -f 2 /usr/local/maldetect/sess/session.hits.$(cat /usr/local/maldetect/sess/session.last)); do  filescout $x >> /home/filestat.$(date +"%Y-%m-%d").txt; done; cat /home/filestat.$(date +"%Y-%m-%d").txt
```