# CHASSIS.CMB

## LRS SetTag relation

`CHASSIS.CMB` chassis and `*_brks` references do not define numeric LRS SetTags. LRS uses the independent CRSTMGR/CSET registry: `0x0B-0x0E` are Default Sets 1-4 (`ddchas0`, `dbchas0`, `dcchas0`, `dachas0`), and `0x0F-0x16` are Captain Redbeard, King Kahuka, Basil the Bat, Johnny Thunder, Baron Von Barron, Gypsy Moth, Rocket Racer, and Veronica Voltage. See [CSET-Format](CSET-Format).

## MIB follow-up

LibLR1 has a MIB parser. Chassis work should use its runtime-reference model rather than modify menu layouts to expose a registered chassis; see [MIB-Format](MIB-Format).
