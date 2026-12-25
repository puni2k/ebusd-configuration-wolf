Please find here some ebusd configuration files for my Wolf heating system.

Verified:
- CHA 07/10 (Field "CHA Status" is still work in progress, since I have some difficulty with decoding this bitmask in ebusd. Might have to do some post-processing here in Node-RED)
- MM-2 (Most messages have to be requested by polling and have to be chosen according to the configuration of the MM-2)
- BM-2 (Parameters and status values of a directly connected heating/cooling circuit)
  - Temperature correction: one write message per value (`set_temperaturwahl_*`), because the first ID byte is a CRC that also covers the value. Send them without a value. ebusd may report a read timeout although the value was written, so read it back.
  - Operating mode: read with `programmwahl_wp`, write with one message per mode (`set_programmwahl_*`).
  - Holiday mode: on/off, start and end can be read, on/off can be written (`set_urlaubsmodus_*`).


Note: MM-2 configuration file includes only status fields. Configuration parameters are not included.
