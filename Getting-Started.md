# Discussion

Come to #mega-man-x4 on the `PS1/PS2 Decompilation Discord`

https://discord.gg/VwCPdfbxgm

# Installation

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

# High Priority Functions

We keep a list of high-priority functions here: https://github.com/sozud/mmx4-info/blob/main/functions.md

Currently these are the functions required to get through the menus and into the beginning of the intro stage.

# Debugging Mismatches

Before making your changes create the expected folder.
```
sh build.sh && sh expected.sh
```

Once the expected folder is present, make your change and run

```
python3 ./tools/first_diff.py
```

You'll get output similar to this allowing you to pinpoint the error:
```
First difference at ROM addr 0x3688, 0x80012E88 is at 0x8 bytes inside 'func_80012E80' (VRAM: 0x80012E80, VROM: 0x003680, SIZE: 0x30, build/us/src/main/323C.c.o)
Bytes: 01000424 vs 21200000
.word 0x01000424                         # and $zero, $t0, $zero # 00000400 <InstrIdType: CPU_SPECIAL> vs addi $zero, $t1, 0x0
Instruction difference at ROM addr 0x3688, 0x80012E88 is at 0x8 bytes inside 'func_80012E80' (VRAM: 0x80012E80, VROM: 0x003680, SIZE: 0x30, build/us/src/main/323C.c.o)
Bytes: 01000424 vs 21200000
.word 0x01000424                         # and $zero, $t0, $zero # 00000400 <InstrIdType: CPU_SPECIAL> vs addi $zero, $t1, 0x0
```

# Modding

I've set up a modding workflow to be able to test the game more easily. This uses psximager to inject a modified executable back into the CD image so it can be run in an emulator.

Build psximager:

```
sudo apt-get install libcdio-dev libvcdinfo-dev libboost-all-dev
cd tools/psximager
./bootstrap
./configure
 make
```

Rip the CD to psximager format:
```
sh cd_rip.sh
```

Inject the modified binary to the CD:
```
sh cd_build.sh
```

You'll find `./psxi/mmx4.cue` that you can run in an emulator. A current basic mod is disabling the cinematics. Uncomment here: https://github.com/sozud/mmx4/blob/535a216b5544e0df1c0d85000d4758931693aa13/src/main/323C.c#L4

# Resources

Editor with some addresses
https://github.com/Kuumba123/TeheManX4_Editor/blob/938f02186b2fe04156d67ce59fbba4945bf04884/TeheManX4/Const.cs#L73

Lua script with some addresses
https://github.com/Kuumba123/TeheManX4_Editor/blob/938f02186b2fe04156d67ce59fbba4945bf04884/TeheManX4/Resources/Lua/MMX4_Tools.lua#L508