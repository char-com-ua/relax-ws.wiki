You can define endpoints for the service definition with the following command:

```ruby
endpoint {address="http://address/01" interface="i1" type="soap"}
```
> parameters

parameter | mandatory | default | description
----------|-----------|---------|-------------
address   | yes       |         | the endpoint address
interface | no        |         | the link to the interface (port) to expose through this endpoint. if not defined, then all interfaces defined in this service will be exposed with the same address.
type      | no        | soap    | the binding type. currently only `soap` supported.


### one endpoint for all interfaces (ports)

```ruby
service Hello {
    interface i1 {
    	## greet operation
        operation op1 {
            in  { empty }
            out { empty }
        }
    }
    interface i2 {
    	#extends i1
    	## greet operation
        operation op2 {
            in  { empty }
            out { empty }
        }
    }
    endpoint {address="http://address/01" }
}
```
> creates the following service/port declaration in wsdl

```xml
  <service name="Hello">
    <port name="i1Soap" binding="tns:i1SoapBinding">
      <soap:address location="http://address/01"/>
    </port>
    <port name="i2Soap" binding="tns:i2SoapBinding">
      <soap:address location="http://address/01"/>
    </port>
  </service>
```

### different endpoints for interfaces (ports)


```ruby
service Hello {
    interface i1 {
    	## greet operation
        operation op1 {
            in  { empty }
            out { empty }
        }
    }
    interface i2 {
    	#extends i1
    	## greet operation
        operation op2 {
            in  { empty }
            out { empty }
        }
    }
    # references to interface (port) `i1`
    endpoint {address="http://address/01" interface="i1"}
    # references to interface (port) `i2`
    endpoint {address="http://address/02" interface="i2"}
}
```
> creates the following service/port declaration in wsdl

```xml
  <service name="Hello">
    <port name="i1Soap" binding="tns:i1SoapBinding">
      <soap:address location="http://address/01"/>
    </port>
    <port name="i2Soap" binding="tns:i2SoapBinding">
      <soap:address location="http://address/02"/>
    </port>
  </service>
```

