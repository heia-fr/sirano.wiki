# Terms

This chapter explains the various terms used in the Sirano documentation.

## Layer

A layer is correspond to a Scapy layer, this is in reality a protocol or a portion of a protocol. In Sirano, the class name is used for the layer name and not the name attribute.

You can show the layer fields with the following commands:

```python
scapy
ls(<layer name>)
````

## Drop

A drop is when a packet is deleted from the network trace (PCAP file).

All dropped packet can be found in the correspondent trash file in the `trash` folder of the project.

### Implicit drop 

An implicit drop is when the application does not known what to do with the packet, this is mean that a configuration is missing for the dropped packet.

The packet ID which was implicitly dropped can be found from the warning log file.

### Explicit drop

An explicit drop is when the drop is configured, this is mean that is requested by the user. 

The packet ID witch was explicitly dropped and the reason can be found from the debug log file.

### Error drop

An error drop is when an error occurred while processing a packet.

The packet ID witch war error dropped and the reason can be found from the error log file.
