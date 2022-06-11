# OverView
Flipper app wants to allow users to be able to define the opening and closing deposit,
this gives a business owner to compare how a business day went and furthermore able to analyze the business performance, these metrics
can be combined with other reports to illustrate business performance.

# User Story
As a user I want to be able to know how much money was started in a drawer and be able to distinct this from daily sales.

# Implementation
On start of the application, the logic check if there is day that were the drawer is still open, if there is then it will proceed as it will assume we are still on the same day where a drawer was opened no need to open drawer and put cash in again.
if there is no open drawer then it shall go to the page of opening the drawer and put some cash in and flag the drawer as open.
```
class Drawer {
  late int id = Isar.autoIncrement;
  late double openingBalance;
  late double closingBalance;
  String? openingDateTime;
  String? closingDateTime;
  late int cashierId;
}
```