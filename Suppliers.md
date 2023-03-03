# Supplier Feature

***

The ability for someone to enable supplier mode in settings anyone can be a supplier and retailer
A supplier sees an additional tab that a normal retailer does not see

***

From that tap, it is divided into two parts Pending<requests>, and Products<From suppliers> 
You can choose your default suppliers otherwise we suggest your product from our default suppliers. 
default suppliers can be hardcoded for now.

***

on every product added from now on if the supplier mode is enabled then there will be
the additional button that shows to toggle<available for supply> 
If a product is available for supply then it will add supplier ID in it when created,
All product that has a supplier ID that is not null then are available for everyone in the app 
i.e you can request to be supplied with the product.

***
Models

```dart
@Collection()
class Product {
... 
String? supplierId; 
....
}

@Collection()
class Setting {
...
late bool isASupplier;
...
}
```