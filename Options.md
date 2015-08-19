Options could be set with the following command at the beginning of the relax-ws file:

```ruby
set option-name = "value"
```

option | description | default value |since
----|----|----|----
fully-qualified | `true`: use target namespace for all unqualified elements, `false`: keep them unqualified | true | 0.2.4
in-suffix | in message suffix. | Request | 0.2.4
out-suffix | out message suffix. | Response | 0.2.4


