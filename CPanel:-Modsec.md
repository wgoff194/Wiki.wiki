## Modsec
#### Whitelist Rule
_Pull information from apache error_log and fill URI and rule below_
```
<LocationMatch "/URI/From/Error">
  SecRuleRemoveById 123456
</LocationMatch>
```