Instructions assume Ubuntu

System packages 
```
sudo apt-get install gcc-mipsel-linux-gnu bchunk ninja-build
```
Python packages
```
pip3 install splat64==0.24.6 spimdisasm>=1.26.0 rabbitizer>=1.11.0 n64img==0.3.3 pygfxd crunch64
```

Name CD image as "disks/mmx4.us.bin" "disks/mmx4.us.cue" and put it in ./disks. 

Extract CD image
```
sh extract.sh
```

Download compiler
```
sh compiler.sh
```

Split game data
```
splat split ./config/SLUS_005.61.splat.yaml
```

Build and check

```
python3 ./build.py && ninja && sha1sum --check check.us.txt 
```

### High Priority Functions

We keep a list of high-priority functions here: https://github.com/sozud/mmx4-info/blob/main/functions.md

Currently these are the functions required to get through the menus and into the beginning of the intro stage.