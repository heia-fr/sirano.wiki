# Configuration

This chapter describes how to configure the Sirano application.

All of configuration files for the Sirano application are stored in the `data` directory of each project (also for the default one) and they use all the YAML format.

There more information about the YAML format on http://www.yaml.org.

## Config

The main configuration file is named `config.yml`, this configuration file.
When creating a new project, this file is copied from the default project.

Any differences in this file relative to the default project are shown in a Diff/Patch file `config-diff.patch` after the execution of a command. It is recommanded to use a software that supports the syntax highlighting to read this file for example the Atom editor with the git-diff plugin (see [Installation](Installation#atom)).

**Note** 

This file is used in read only by Sirano, that is why you can add some comments if you want.

### Packet

The packet component loads and configure actions for each layer and his fields.

#### Layer action

The `layer action` can be configured directly on a layer. If there is `field action` in the layer, the `layer action` can not be used and when the layer is not in the configuration, the packet is dropped implicitly.

* `drop`: The layer can not be anonymized and it generate an `explicit drop`. 
* `pass`: The layer does not contain any sensitive data.

##### Example

```yaml
packet:
  layers:
    Padding: pass
    IPv6: drop
```

#### Field action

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


By default all fields generate an `implicit drop` but it can be changed with the `other-fiels` option.

## Data

There is a specific file for each data type, they are used to store and associate sensitive data with replacement values but they are used too to configure how values are grouped and anonymized.

* `domain.yml`: The domain names.
* `ip.yml`: IPv4 addresses with configurable subnets.
* `mac.yml`: MAC addresses.
* `name.yml`: Names
* `phone.yml`: Phone numbers with configurable codes.

**Note**

There file is used in read/write by Sirano, that is why you can not add some comments because there will be removed after each generation, this is a limitation due to the PyYAML library.


