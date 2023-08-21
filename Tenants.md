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
# Multi-tenant login
### N.B
- Very important that this only should work on desktops as on mobile it is expected to not be shared see the image bellow
![image](https://github.com/yegobox/flipper/assets/8529700/483dd836-7ac5-4328-99d8-dcb46db217f9)

[Miro flow](https://miro.com/welcomeonboard/MG0wcThDNkwwN3p4ZTlhakdrR2QyS2hBSXN4UGt1UlBiWVp4Z2w1VzFCa25GUEI1a2FoNWtHZmp2MzNiWm5iV3wzNDU4NzY0NTYxOTcwMjI2MTEzfDI=?share_link_id=139651605017)

## User Story
As a user, I want to add/remove users to my business branch whenever possible. and I want to see who is working vs who is not.