# Data

There is a specific file for each data type, they are used to store and associate sensitive data with replacement values but they are used too to configure how values are grouped and anonymized.

* `domain.yml`: The domain names.
* `ip.yml`: IPv4 addresses with configurable subnets.
* `mac.yml`: MAC addresses.
* `name.yml`: Names
* `phone.yml`: Phone numbers with configurable codes.

**Note**

There file is used in read/write by Sirano, that is why you can not add some comments because there will be removed after each generation, this is a limitation due to the PyYAML library.


