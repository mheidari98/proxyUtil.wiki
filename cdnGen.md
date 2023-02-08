### Generating vmess url with CDN IPs as address and our domain as host & sni

```bash
uusage: cdnGen [-h] --cdn {arvan,cloudflare} [-n NUMBER] [-v] [-o OUTPUT] url

positional arguments:
  url                   vmess link

options:
  -h, --help            show this help message and exit
  --cdn {arvan,cloudflare}
                        cdn name
  -n NUMBER, --number NUMBER
                        number of IP to generate (default: all)
  -v, --verbose         increase output verbosity
  -o OUTPUT, --output OUTPUT
                        output file
```

example : 
+ Generate 100 IP from cloudflare and check them with v2rayChecker
    ```console
    cdnGen --cdn cloudflare "vmess://blahblah" -n 100 | v2rayChecker --stdin -T 10 -x -vv
    ```



