# Xperia XZ2 Compact (`apollo` / `xz2c`) port notes

Target: Sony Xperia XZ2 Compact (`xz2c`, Sony `apollo`), Qualcomm SDM845
Snapdragon 845, Adreno 630, 4 GB RAM, 64 GB UFS, 1080x2160 IPS LCD.

## Hardware facts (measured on this unit)

- SoC: SDM845 v2.1 (Kryo 385: 4xA55 + 4xA75), same GIC/UFS/PS_HOLD/IMEM
  addresses as the other SDM845 Bergamota targets.
- Memory: live FDT `/memory` = `0x80000000 + 0xfe2c0000` (4 GB).
  Upper clean bank: `0x100000000..0x17e2c0000` (`0x7e2c0000`).
- Boot: Sony ABL fastboot, unlocked; `boot_a` / `boot_b` A/B slots.
  Boot image format: header v1, gzip `Image.gz` with the matching DTB
  appended (`xz2c2.dtb`, Apollo SDM845 v2.1, `somc,apollo-row`).
- Framebuffer: `cont_splash_region@9d400000` (36 MiB), **24-bit RGB888**
  (3 bytes/pixel, RGB order), 1080x2160, stride 3240 bytes.
  ABL leaves it continuously scanned; XNU converts its internal BGRA
  surface to RGB888 on present (patches 1132, 1133).
- Touch: Synaptics Clearpad RMI4 at I2C address `0x2c` on QUPv3 SE5
  (`i2c@894000`), ATTN GPIO125, reset GPIO99, VDDIO enable GPIO133,
  SDA/SCL GPIO85/86, same TLMM wiring/clocks as the XZ3 (`akatsuki`).
  RMI4 PDT -> F01/F12, F12 descriptor offsets parsed at runtime
  (patch 1135).
- Keys: volume up/down on PM8998 GPIO6/5 (active low), power on PM8998 PON
  (patch 1134).
- USB: DWC3 `0xa600000`, QSCRATCH `0xa6f8800`, QUSB2 `0x88e2000`
  (SDM845 beryllium path, patch 1136).
- Charger/battery/cpufreq/RTC/GPU/Wi-Fi/BT: still beryllium-only drivers
  and not yet adapted.

## Build / boot status

- Enxerto (`BOARD=xz2c`) builds and boots on the phone (Bergamota fastboot
  enumerates as `bergamota0001`); 24-bit console and fastboot screens work.
- ADT: `tools/mkadt.py OUT --board apollo --highmem --display-scale 2
  --points 414x896 --identity n104ap` (iPhone 11 / iOS 26.6.2 userland).
- Renegade target: `RENEGADE_TARGET=ios26` (iOS 26.6.2 23G90, iPhone12,1).
