- [Create A Resold Customer](#create-a-resold-customer)
- [Update A Resold Customer](#update-a-resold-customer)
- [Get Info About a Resold Customer](#get-info-about-a-resold-customer)
- [Delete A Resold Customer](#delete-a-resold-customer)

# Create A Resold Customer
## Syntax
```
gam create resoldcustomer <domain> [alternateemail <email>] [phone <phone>] [address1 <address>] [address2 <address>] [address3 <address>] [contact <name>] [country <country>] [city <city>] [organizationname <name>] [postalcode <code>] [region <region>] [transfertoken <token>]
```
Create a new resold customer. The argument domain is required and specifies the primary domain of the new customer. The argument alternateemail specifies the email address of a contact at the customer and should not be the same domain as primary domain. The argument phone specifies a phone number for the customer. The arguments address1, address2 and address3 specify up to three lines of address for the customer. The argument contact specifies the name of a person contact at the customer. The arguments country, city, postalcode and region specify the location of the customer. The argument organizationname gives a full name for the customer. The optional argument transfertoken indicates the customer already has Google subscriptions from another reseller or direct and has provided the transfer token. Transfer token generation is explained in [Google's help article](https://support.google.com/work/reseller/answer/6182435?hl=en).

## Example
This example creates a new customer, acme.com.
```
gam create resoldcustomer acme.com alternateemail acmecorp@gmail.com phone 123-456-7890 address1 "10 Main St." contact "John Acme" country US city "New York" locality region "New York" organizationname "Acme Corp"
```
----

# Update A Resold Customer
## Syntax
```
gam update resoldcustomer <domain>  [alternateemail <email>] [phone <phone>] [address1 <address>] [address2 <address>] [address3 <address>] [contact <name>] [country <country>] [city <city>] [organizationname <name>] [postalcode <code>] [region <region>] [transfertoken <token>]
```
Update an existing resold customer. The argument domain is required and specifies the primary domain of the customer. The argument alternateemail specifies the email address of a contact at the customer and should not be the same domain as primary domain. The argument phone specifies a phone number for the customer. The arguments address1, address2 and address3 specify up to three lines of address for the customer. The argument contact specifies the name of a person contact at the customer. The arguments country, city, postalcode and region specify the location of the customer. The argument organizationname gives a full name for the customer. The optional argument transfertoken indicates the customer already has Google subscriptions from another reseller or direct and has provided the transfer token. Transfer token generation is explained in [Google's help article](https://support.google.com/work/reseller/answer/6182435?hl=en).

## Example
This example updates the customer acme.com with a new address and phone.
```
gam update resoldcustomer acme.com phone 987-654-3210 address1 "100 North St."
```
----

# Get Info About A Resold Customer
## Syntax
```
gam info resoldcustomer <domain>
```
Get information about a resold customer. The domain argument is required and specifies the domain of the customer.

## Example
This example displays information about the resold customer acme.com.
```
gam info resoldcustomer acme.com

 customerDomainVerified: False
 alternateEmail: acmecorp@gmail.com
 customerDomain: acme.com
 resourceUiUrl: https://www.google.com/a/cpanel/acme.com/AdminHome
 phoneNumber: +1 987-654-3210
 postalAddress: 

  organizationName: Acme Corp
  countryCode: US
  locality: New York
  region: NY
  contactName: John Acme
  addressLine1: 100 North St.
  postalCode: 10011
 customerId: C03ay2uag
```
----

