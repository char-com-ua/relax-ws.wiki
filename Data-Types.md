All data types are inherited from xsd. So to use datatype in your relax-ws or relax-ng schemas, just add `xsd:` prefix:
```
xsd:integer
```

Exceptional case is `any` type.

`Any` type you have to declare in types section like this:

```ruby
service Hello {
    types {
        AnyType =
            element * { (attribute * { text } | text | AnyType)* }
    }
    port {
        operation SayHello {
            in { AnyType }
            out { empty }
        }
    }
}

``` 

#### xml-schema built-in datatypes
http://www.w3.org/TR/xmlschema-2/#built-in-datatypes
![img/type-hierarchy.gif](img/type-hierarchy.gif)