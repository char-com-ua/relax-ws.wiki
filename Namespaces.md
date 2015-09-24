#### rules

* you can define target namespace in relax-ws file before service definition and after options
 * `namespace "my_target_namespace"`
* additional namespaces can be defined near `target namespace` or at the beginning of `types` section
 * `namespace ad = "my_additional_namespace"`
* additional namespaces could be defined at the beginning of external type definition (rnc) resources

#### predefined namespace prefixes
* `xsd` - prefix for standard xml schema datatypes 
 * `xsd:string`, `xsd:date`, ...
* `tns` - prefix that references target namespace of the service

#### target namespace & unqualified

> the following rws (test01.rws)

```ruby
set fully-qualified = "false"
set in-suffix = ""

# the target namespace
namespace "http://hello/world/1"

## this line will appear in the documentation of the wsdl
service Hello {
    interface {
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

#### qualified elements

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

> or you can set option `fully-qualified = "true"` (test03.rws):

```ruby
set fully-qualified = "true"
```

> in both cases matched xml for the input message will be the same:

```xml
      <ns:greet xmlns:ns="http://hello/world/1">
         <!--Optional: enumeration -->
         <ns:title>Mr</ns:title>
         <ns:name>Freeman</ns:name>
      </ns:greet>
```

#### additional namespaces

> you can define additional namespaces if required (test04.rws):

```ruby
set fully-qualified = "true"
...
namespace "http://hello/world/1"
namespace ns2 = "http://hello/world/2"
...
        operation greet {
            in {
            	## the title. optional enumerated value
                element title { "Mr" | "Ms" | "Mrs." | "Miss" }?,
            	## the name
                element ns2:name { xsd:string }
            }
```
> matched xml

```xml
      <ns:greet xmlns:ns="http://hello/world/1" xmlns:ns1="http://hello/world/2">
         <!--Optional: enumeration -->
         <ns:title>Mr</ns:title>
         <ns1:name>Freeman</ns1:name>
      </ns:greet>
```

#### external types with namespaces

> you can define common types and their namespaces in a separate rnc (relax-ng compact) resource

_(test05.rnc)_
```ruby
# define namespace for rnc
namespace ns2 = "http://hello/world/2"

ExternalGreetInType =
	## the title. optional enumerated value
    element tns:title { "Mr" | "Ms" | "Mrs." | "Miss" }?,
	## the name
	element ns2:name { xsd:string }
```

_(test05.rws)_

```ruby
...
service Hello {
	types {
		# let load external type definition
		external "./samples/test05.rnc"
	}
	
	port {
		## greet operation
		operation greet {
			in {
				ExternalGreetInType
			}
		...
```

> matched xml will be the same as before

