#### constraining facets

for each primitive datatype you can define validation (constraining facets)

for different xml types check the valid constraining facets here:

http://www.w3.org/TR/xmlschema-2/#built-in-primitive-datatypes

#### how to use it in relax-ws

just after the datatype you can define validation attributes

for example element cardNumber of type string should match 16 digits:
```ruby
element cardNumber   {xsd:string {pattern='^[0-9]{16}$'} }
```

**other validations**

```ruby
xsd:string { length="4" }
xsd:integer { minLength="5" maxLength="9" }
xsd:string  { maxLength="20" }
xsd:decimal { minExclusive="0.0" maxInclusive="10.0" }
xsd:decimal { minExclusive="0.0" maxInclusive="10.0" }
xsd:decimal { fractionDigits="3" }
```
