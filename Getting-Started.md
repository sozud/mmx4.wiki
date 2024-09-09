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

The initial goal is doing the functions required to run the intro stage. Run `python3 ./tools/funcs_todo.py` to get a list of these