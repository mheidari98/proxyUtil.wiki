### Simple DNS Checker

```bash
usage: dnsChecker [-h] [-d DOMAIN] [-r {A,AAAA,CNAME,MX,NS,SOA,SPF,SRV,TXT,CAA,DNSKEY,DS}] [-v] [-s]
                  [-t TIMEOUT] [--do53] [--doh] [--dot] [--all]

DNS Checker

options:
  -h, --help            show this help message and exit
  -d DOMAIN, --domain DOMAIN
                        Domain to check (default: example.com)
  -r {A,AAAA,CNAME,MX,NS,SOA,SPF,SRV,TXT,CAA,DNSKEY,DS}, --rr {A,AAAA,CNAME,MX,NS,SOA,SPF,SRV,TXT,CAA,DNSKEY,DS}
                        Record type to check (default: A)
  -v, --verbose         Verbose output
  -s, --request-dnssec  Request DNSSEC
  -t TIMEOUT, --timeout TIMEOUT
                        DNS Timeout (default: 3.0)
  --do53                check DNS over UDP
  --doh                 check DNS over HTTPS
  --dot                 check DNS over TLS
  --all                 check all DNS over UDP, DoH and DoT
```

example : 
```console
dnsChecker -d "youtube.com" -v --all
```



