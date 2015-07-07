# Data

There is a specific file for each data type, they are used to store and associate sensitive data with replacement values but they are used too to configure how values are grouped and anonymized.

* `domain.yml`: The domain names.
* `ip.yml`: IPv4 addresses with configurable subnets.
* `mac.yml`: MAC addresses.
* `name.yml`: Names
* `phone.yml`: Phone numbers with configurable codes.

**Note**

There file is used in read/write by Sirano, that is why you can not add some comments because there will be removed after each generation, this is a limitation due to the PyYAML library.

## Domain

The domain data file is named `domain.py` and except the domain name replacement dictionary nothing is configurable.

## IP

In the IP data plugin the subnets can be configured in the file `ip.yml` to keep subnetting consistent after anonymization. 

### Subnets

If an host address does not match to any existent subnet, a new one is created with the prefix /24 by default.

**Caution**

The prefix must be /16 or longer and its recommended to not use a prefix smaller than /24. 

#### Example
```yaml
subnets:
  10.10.0.0/16: 
  10.10.13.0/24: 
```

## Mac

The MAC data file is named `mac.py` and except the MAC adreeses replacement dictionary nothing is configurable.

## Name

The name data file is named `name.py` and except the names replacement dictionary nothing is configurable.

## Phone

In the phone data plugin, the codes can be configured in the file `phone.yml` to keep dial plan consistent after anonymization. 

## Codes
If a phone does not match to any existent subnet, a new one is created.

**Caution**

If the number part of the codes (characters `X`) are not anonymized. You should create long code with 3 or 4 number digits.

#### Example
```yaml
codes:
  4179123XXXX: 
  4179XXXXXXX: 
```