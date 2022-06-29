# OverView
Tenants are a way to enable multiple users to access the branch, and users can be given different roles,
with a direction to support multiple locations i.e branches, it is important to enable a business owner to add someone
in charge of the branch/location.
## Technical requirement
A branch/location may have more than one users that can log in to this branch
* A user can switch business or branch
* A user is clearly able to see which business/branch he/she is logged to.
* A business is able to see who is logged to his business when, where, and at what time.
```dart

@Collection()
class ITenant {
  ITenant(
      {this.id = 0,
      required this.name,
      required this.phoneNumber,
      required this.email,
      required this.businessId});
  late int id = Isar.autoIncrement;
  late String name;
  late String phoneNumber;
  late String email;
  late int businessId;
  final branches = IsarLinks<Branch>();
  final businesses = IsarLinks<Business>();
  final permissions = IsarLinks<Permission>();
}
```


## User Story
As a user, I want to add/remove users to my business branch whenever I want to. and I want to be able to see who is working vs who is not.