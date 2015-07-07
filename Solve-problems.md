# Solve problems

This chapter explain how to solve recurring problems.

## Packet implicitly dropped

A type of packets is implicitly dropped and you want top anonymize it.

There are four possible problems:

1. A layer not exists for this type of packets.
2. A layer exists but is not correctly configured.
3. A field is not configured.
4. A field have an unsupported format.

You can identify the cause of the problem in the warning log file.

### Layer not exists

You must to find a correspondent Scapy layer on the internet or create a new one.

### Layer incorrectly configured

You must to configure it in the configuration file (see [Config](Config#packet)). If the wrong layer is detected, you can force the bind (see [Advanced configuration](Advanced-configuration#bind-layers)).

### Field not configured

You must to configure the field see ([Config](Config#packet)). If no `field action` is corresponding to the field you can use the `auto` `field action` but it is better to develop a new one.

### Unsupported format

You can configure the `auto` `field action` for the field, but it is better to develop a new one.