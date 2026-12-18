# CNFX DC Quad Driver 1

*2026-11-22 - 2026-11-24*

Quad 5V DC motor driver for the cnfx series with four H-bridge channels, CAN interface, 5V 4A input efuse and RGB status LED.

Documentation: [Valrobotik Docs](https://docs.valrobotik.fr/sdl/architecture/cnfx-dc-quad-drv-1)

## IC List

- STM32F103C8Tx (Main MCU)
- HT753-1 (3V3 LDO)
- SN65HVD230 (CAN transceiver)
- TPS259472A (5A input eFuse)
- 4x DRV8837 (integrated H-bridge)
- WS2812B (RGB addressable LED)

## Related repositories

- [Valrobotik/cnfx-motor-lib](https://github.com/Valrobotik/cnfx-motor-lib) (CNFX motor firmware/library)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)
