# Advanced configuration

There is many possibilities in the configuration file, this chapter is for advanced users.

## Layer

The `layer` component loads and manage Scapy layers.

### Bind Layers

There is a Scapy command (see [Scapy documentation](http://www.secdev.org/projects/scapy/doc/build_dissect.html#binding-layers)) to associate a layer with an upper one. Sirano offers the possibility to do it in the configuration file.

#### Example

Here is the same example as the Scapy documentation, to associate the TCP layer with the HTTP one for the source/destination port 80.

```yaml
layer:
  bind-layers:
    - lower: TCP
      upper: HTTP
      fields:
        sport: 80
    - lower: TCP
      upper: HTTP
      fields:
        dport: 80
```

* `layer`: The `dictionary` of the component `layer`.
* `bind-layers`: A `list` with the layers to associate.
* `-`: The `dictionary` for each `bind-layers` element that contains the parameters.
* `lower`: The `string` that contain the lower layer to bind.
* `upper`: The `string` that contain the upper layer to bind.
* `fields`: The optional `dictionary` that contain the lower layer fields which must match to bind layers.
* `<field name>`: The `string` or `number` that must match to a lower layer field.