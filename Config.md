# Config

The main configuration file is named `config.yml`, this configuration file.
When creating a new project, this file is copied from the default project.

Any differences in this file relative to the default project are shown in a Diff/Patch file `config-diff.patch` after the execution of a command. It is recommanded to use a software that supports the syntax highlighting to read this file for example the Atom editor with the git-diff plugin (see [Installation](Installation#atom)).

**Note** 

This file is used in read only by Sirano, that is why you can add some comments if you want.

## Packet

The packet component loads and configure actions for each layer and his fields.

### Layer action

The `layer action` can be configured directly on a layer. If there is `field action` in the layer, the `layer action` can not be used and when the layer is not in the configuration, the packet is dropped implicitly.

* `drop`: The layer can not be anonymized and it generate an `explicit drop`. 
* `pass`: The layer does not contain any sensitive data.

#### Example

```yaml
packet:
  layers:
    Padding: pass
    IPv6: drop
```

### Field action

The `field action` can be configured directly on a field. There is many available `field action` but here are the most common.

* `auto`: It should be used only if no `field action` is applicable to the field and the user can not develop a new `field action` plugins. It can anonymize all type of data like what is done for log files.
* `domain-name`: The field contains only a domain name.
* `drop`: The field can not be anonymized and it generate an `explicit drop`.
* `ip-address`: The field contains only an IPv4 address.
* `mac-address`: The field contains only a MAC address.
* `pass`: The field does not contain sensitive data.
* `phone-number`: The field contains only a phone number.
* `raw-payload`: The field contains unknown sensitive data and the field must be anonymized. It fill the field with the text "ANONYMIZED BY SIRANO".
* `reset`: Reset a field to None to force the layer to recalculate it. This is used to reset checksum.
* `sip-identity`: The field contains only a SIP URI.

By default all fields generate an `implicit drop` but the default `field action` can be changed with the `other-fiels` option.

#### Example

```yaml
packet:
  layers:
    IP:
      fields:
        src: ip-address
        dst: ip-address
        chksum: reset
        len: reset
      other-fields: pass

    UDP:
      fields:
        len: reset
        chksum: reset
      other-fields: pass

    SIPHeader:
      fields:
        To: sip-identity
        From: sip-identity
```

## Data 
The data component loads and configure the data plugins.

### Exclusion

Each data type has an exclusion list. Values in the exclusion are not replaced this mean that the replacement values will be the same as the original values.

The list order is not important.

#### Example

```yaml
data:
  ip:
    exclusion:
      - 0.0.0.0
  domain:
    exclusion:
      - invalid.net
  name:
    exclusion:
      - unknown
      - anonymous  
  phone:
    exclusion:
      - 41123456789
  mac:
    exclusion:
      - ff:ff:ff:ff:ff:ff
```
### Find Exclusion

This list of exclusions is for eliminate false positive during the validation phase because a lot of nonsensitive data are similar to the sensitive one for example a timestamps is detected as sensitive and is it not.

The order of the list is preserved for the processing and it contains regular expression with one group that will be used to remove data.

#### Example
````yaml
data:
  global:
    find-exclusion:
      - 'Timestamp value: (\d+)'
      - 'Session ID: (\d+)'
```

### IP Blocks

The list of blocks is to keep an IPv4 address into the same block for example a private class B address remains an private class B address.

All blocks are configurable with the CIDR notation. The longest prefix match is used to find the block this mean that the order is not used except to resolve conflict.

#### Example
```yaml
data:
  ip:
    blocks:
      - 0.0.0.0/1          # Class A network RFC 791
      - 0.0.0.0/8          # Current network RFC 6890
      - 10.0.0.0/8         # Private network RFC 1918
      - 127.0.0.0/8        # Loopback RFC 6890
      - 128.0.0.0/2        # Class B network RFC 791
      - 169.254.0.0/16     # Link-local RFC 3927
```
### Top Level Domains (TLDs)

By default the TLDs list from Mozilla is used but some TLDs are missing, additional can be added.

The order of the list is not important.

#### Example
```yaml
data:
  domain:
    tlds:
      - test      # TLD for testing RFC 2606
      - exemple   # TLD for testing RFC 2606
      - invalid   # TLD for testing RFC 2606
```

### Phone number formats

The phone number formats can be different dependent of the country or the dial plan, this is why the format is configurable.

This list is composed of regular expression that must have two group, the first one for the prefix that will be removed before to store the number, and the second one for the phone number. The list order is important because this is the first format that match an element that will be used.

#### Example
```yaml
data:
  phone:
    formats:
        - (\+|000|00)(\d{10,15}) # Complete E.164 numbers
        - (00|0)(\d{7,11})       # Regionnal numbers
        - ()(\d{10,15})          # Other numbers
```

### Phone digit to preserve

In the configuration, you can choose the number of digits that will not be anonymized, there correspond generally to the internal number with 3 or 4 digits.

#### Example
```yaml
data:
  phone:
    digit-preserved: 3
```

### Special characters

Domain names and name have often some special characters, this characters can be fixed to not be replaced however the other characters are anonymized, for example with the special char `-`configured, the name `sirano-test` can be replaced by `abcdef-ghij`.

### Example

```yaml
data:
  domain:
    special-char: ["-", "_"]
  name:
    special-char: [" ", "-", ".", "/", "\\", "_", "*"]
```


