# Source system
**Structure**<br>
index.json: The way how pytheos finds the distro/operating system.

### How to add your own source:

1. Clone down the branch
```
git clone -b jsSource https://github.com/xycertbsi/pytheOS.git jsSource
cd jsSource
```

2. Create a json file named like this:
```
<distro_name>_<arch>.json
```
```
mydistro_amd64.json
```
3. Add the content
```
{
    "versions": {
        "version123": "https://source.url/iso_name.iso"
    }
}
```
Example:
```
{
    "versions": {
        "11": "https://gemmei.ftp.acc.umu.se/cdimage/archive/11.11.0/amd64/iso-cd/debian-11.11.0-amd64-netinst.iso",
        "12": "https://gemmei.ftp.acc.umu.se/cdimage/archive/12.15.0/amd64/iso-cd/debian-12.15.0-amd64-netinst.iso",
        "13": "https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.8.0-amd64-netinst.iso"
    }
}
```

Later in pytheos cli:
```
python3 pytheos.py mydistro version123 amd64
```
```
python3 pytheos.py debian 13 amd64
```

# TODO FINISH(sorry for that...)
