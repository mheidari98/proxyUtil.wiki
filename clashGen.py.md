### Simple Clash Config Generator

```
usage: clashGen.py [-h] [-f FILE] [--url URL] [--stdin] [--free] [-v] [-vv] [-o OUTPUT]

options:
  -h, --help            show this help message and exit
  -f FILE, --file FILE  file contain ss proxy
  --url URL             get proxy from url
  --stdin               get proxy from stdin
  --free                get free proxy
  -v, --verbose         increase output verbosity
  -vv, --debug          debug log
  -o OUTPUT, --output OUTPUT
                        output file
```

example : 
```console
./clashGen.py -v -f ./servers.txt -o clashConfig.yaml
```