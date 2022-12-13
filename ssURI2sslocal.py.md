### shadowsocks URI to ss-local command
```
usage: ssURI2sslocal.py [-h] [-i INPUT] [-f FILE] [-o OUTPUT] [-l LPORT]

options:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        shadowsocks URI
  -f FILE, --file FILE  file contain shadowsocks URIs
  -o OUTPUT, --output OUTPUT
                        ss-local command(s) output file
  -l LPORT, --lport LPORT
                        local port, default is 1080
```
example : 
```console
./ssURI2sslocal.py -i 'ss://blahblahblah'
```