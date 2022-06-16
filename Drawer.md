# OverView
Flipper app wants to allow users to be able to define the opening and closing deposit,
this gives a business owner to compare how a business day went and furthermore able to analyze the business performance, these metrics
can be combined with other reports to illustrate business performance.

# User Story
As a user, I want to know how much money was started in a drawer and distinguish this from daily sales.

# Implementation
At the start of the application, the logic checks, if there is a drawer that is still open, if there is then it will proceed as it will assume we are still on the same day where a drawer has opened no need to open the drawer and put cash in again.
if there is no open drawer then it shall go to the page of opening the drawer and put some cash in and flag the drawer as open. because we don't have a cashier feature, for now, we will put an ID of the business in cashierId, the **String? openingDateTime;** and **String? closingDateTime;** can be used to remind a user to either open or close the drawer as a drawer should be closed and opened within 24 hours of a business day.
```dart


@Collection()
class Drawers {
  late int id = Isar.autoIncrement;
  late double openingBalance;
  late double closingBalance;
  String? openingDateTime;
  String? closingDateTime;
  int? csSaleCount;
  // so we provide the NS-NR
  double? totalNsSaleIncome;
  double? totalCsSaleIncome;
  int? nrSaleCount;
  int? trSaleCount;
  int? incompleteSale;
  int? otherTransactions;
  String? paymentMode;
  @Index()
  late int cashierId;
  @Index(composite: [CompositeIndex('cashierId')])
  late bool open;
}

```


![IMG-2696](https://user-images.githubusercontent.com/8529700/174118905-a15370ab-0a55-4fc8-acca-f50d0297ab86.jpg)

