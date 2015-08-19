### Examples: namespace

> the following rws (test01.rws)

```ruby
set fully-qualified = "false"
set in-suffix = ""

# the target namespace
namespace "http://hello/world/1"

## this line will appear in the documentation of the wsdl
service Hello {
    port {
    	## greet operation
        operation greet {
            in {
            	## the title. optional enumerated value
                element title { "Mr" | "Ms" | "Mrs." | "Miss" }?,
            	## the name
                element name { xsd:string }
            }
            out {
            	## the result message
                element message {xsd:string}            
            }
        }
    }
}
```


> will match this xml for the input message in resulted wsdl file


```xml
      <ns:greet xmlns:ns="http://hello/world/1">
         <!--Optional: enumeration -->
         <title>Mr</title>
         <name>Freeman</name>
      </ns:greet>
```
> the namespace of the operation `in` and `out` messages will always be in target namespace.

> if you need the title and name in the target namespace

> you can use prefix `tns` (test02.rws):

```ruby
        operation greet {
            in {
            	## the title. optional enumerated value
                element tns:title { "Mr" | "Ms" | "Mrs." | "Miss" }?,
            	## the name
                element tns:name { xsd:string }
            }
```

> or you can set option `fully-qualified = "false"` (test03.rws):

```ruby
set fully-qualified = "false"
```

> in both cases matched xml for the input message will be the same:

```xml
      <ns:greet xmlns:ns="http://hello/world/1">
         <!--Optional: enumeration -->
         <ns:title>Mr</ns:title>
         <ns:name>Freeman</ns:name>
      </ns:greet>
```
