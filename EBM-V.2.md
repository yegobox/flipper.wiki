# Overview
The Rwanda Revenue Authority was established under Law No 15/97 of 8 November 1997 as a quasi-autonomous body charged with the task of assessing, collecting, and accounting for tax, customs, and other specified revenues. This is achieved through effective administration and enforcement of the laws relating to those revenues. In addition, it is mandated to collect non-tax revenues.
The Authority is also responsible for providing advice to the Government on tax policy matters relating to revenue collections. It performs other duties in relation to tax administration, as may be directed from time to time by the Cabinet.
The Authority was established as part of the reform program by the Government of Rwanda designed to restore and strengthen the main economic institutions of the country. Additionally, the Government wanted to improve its resource mobilization capacity while providing the public with better quality and courteous services. In a bid to mobilize more resources the Authority is therefore required to assist taxpayers in understanding and meeting their tax obligations thus raising their compliance.
 
THE EXEMPTIONS REGIME
https://www.rra.gov.rw/typo3conf/ext/complete/Resources/Public/download/pdf/THE_EXEMPTIONS_REGIME.pdf 

# About EBM

Rwanda Revenue Authority released requirements for Electronic Billing Machines (EBM) in 2013. The stipulations on the requirements imposed on EBM state that a Certified Invoicing System (Cash Register/POS device or any other business machine used to issue invoices) must be connected to a Sales Data Controller. As of 2018, RRA seeks to introduce the usage of Virtual Sales Data Controllers (VSDC) capable of handling a richer dataset than the traditional SDC required. This guideline includes specific requirements concerning the Certified Invoicing System to be used together with a Virtual Sales Data Controller.

Technical aspect
Each variant added should be saved to the item as can’t save a stock of an item that was not saved before
Each stock saved should be saved to the stock master each branch has its ID eg: “00”
On each sale complete when EBM is enabled will print EBM supported EBM but when it is not enabled will print the default receipt.

## Success factor

By implementing an electronic receipt a user should be able to validate the given receipt with the given URL address https://ebm.rra.gov.rw/backoffice/Verificator by that we can be sure 

Receipt calculation formulas
Given example: 
"taxTyCd": "B",
"taxblAmt": 50000,
"taxAmt": 7627,
"totAmt": 50000
 

7,826.086 will be taxAmt  that is to say 50000*18/118 because the total amount is VAT included as we do rounding of 2 decimal then  7,826.086 becomes 7,826.09

For the scenario where taxTypeCd is B as the only payable category then this is only what we care for at the moment, but in the future, there can be changes where for example categories C, and D may have tax too at that moment taxAmtB might be different. 


Receipt Type
Receipt specification
Certified Invoicing System shall not be able to print a receipt of any type before the aforementioned data flow has been finalized. This means that it shall be impossible to issue a receipt if the CIS did not receive any response from the VSDC.
When the CIS provides a function for printing copies of the receipt, training, or proforma tickets, it must be clearly distinguishable from the NORMAL receipt type. The designation COPY, TRAINING, PROFORMA has to be placed on the invoice below the receipt header and above the item description section, and as a watermark. Moreover, in such cases the following text should appear below the amount totals of the ticket: "THIS IS NOT AN OFFICIAL RECEIPT”. These identifying texts shall be at least twice bigger as the text that indicates the amount
All corrections on the receipt should be performed before approving it.


Normal sale(NS)
Normal sale defined by the receipt label NS refers to a receipt that shall be produced and offered to the client. It is understood to be any receipt produced while the Electronic Billing Machine is in its normal registration mode, used to register sales of goods and/or services, including corrections and discounts.
Following is an example of receipt type NORMAL and transaction type SALE (NS)

1.1. Normal refund(NR)
Normal Refund, defined by receipt label NR, refers to a receipt that shall be produced, while Electronic Billing Machine is in refund mode, for a client upon request with information indicating that a previously printed Normal Sale receipt contains incorrect information or information on a refund for returned or discounted goods or services. Such refund receipt contains only negative, refunded amounts. Each receipt of this type requires a statement by the user input to a special refund logbook containing receipt details and justification with description and the name of the refund recipient. 
Following is an example of receipt type NORMAL and transaction type REFUND (NR)




Copy sales(CS)
Copy, defined by receipt label CS or CR, refers to a copy or reprint of a generated receipt of any NORMAL receipt type

Following is an example of receipt type COPY and transaction type REFUND (CR): 

Training(TS)
Training, defined by the receipt label “TS” or “TR”, refers to a printout purely for practice purposes on Electronic Billing Machine and shall be produced only when it is in training mode. The printed information looks similar to the NORMAL receipt information excluding digital signatures and follows the instructions of this guideline.

Following is an example of receipt type TRAINING and transaction type SALE (TS):


Proforma sale(PS)

Proforma or an advance receipt, defined by receipt label “PS”. It refers to a printout from an Electronic Billing Machine while in proforma mode. The printed information looks similar to the NORMAL receipt information excluding digital signatures and follows the instructions of this guideline. 
Following is an example of receipt type PROFORMA and transaction type SALE (PS): 


Certified Invoicing System
Certified Invoicing System shall have the facility to generate a detailed X daily report of the day's sale during which financial transactions were conducted since the previous Z daily report was generated.
Daily X report is produced by CIS and represents a summary of all sales records since the end of the previous Z daily report and it shall at least contain information on:
Trade name and tax identification number;
date and time;
information showing this is an X daily report;
CIS designation and MRC;
total sales amount for all sales receipts labeled as NS, including tax;
total sales amount for all sales receipts labeled as NS, including tax, for the different main groups if main groups are used;
number of sales receipts labeled as NS;
total refund amount for all refund receipts labeled as NR, including tax;
number of refund receipts labeled as NR;
taxable amounts per applicable tax rates divided between sales (NS) and refunds (NR);
tax amounts per applicable tax rates divided between sales (NS) and refunds (NR);
opening deposit;
number of items sold;
number of receipt copies labeled as CS or CR and amount with tax included;
number of receipts in training mode labeled as TS or TR and amount with tax included;
number of advance receipts in proforma mode labeled as PS and amount with tax included;
sales total divided according to means of payment for sales (NS) and refund (NR) receipts;
all discounts;
other registrations that have reduced the day's sales and their amount; 
number of incomplete sales. 

2. Certified Invoicing System shall have facility to generate detailed Z daily report at the end of each day during which financial transactions were conducted and certified receipts generated. This report will be regarded as a business and accounting record.
Daily Z report produced by CIS represents a summary of all registrations suitable for account of a day's sale and shall at least contain information on: 
trade name and tax identification number;
date and time;
information showing this is an Z daily report;
CIS designation and MRC; 
total sales amount for all sales receipts labeled as NS, including tax; 
total sales amount for all sales receipts labeled as NS, including tax, for the different main groups if main groups are used;
number of sales receipts labeled as NS;
total refund amount for all refund receipts labeled as NR, including tax;
number of refund receipts labeled as NR;
taxable amounts per applicable tax rates divided between sales (NS) and refunds (NR);
tax amounts per applicable tax rates divided between sales (NS) and refunds (NR);
opening deposit;
number of items sold;
number of receipt copies labeled as CS or CR and amount with tax included;
number of receipts in training mode labeled as TS or TR and amount with tax included;
number of advance receipts in proforma mode labeled as PS and amount with tax included;
sales total divided according to means of payment for sales (NS) and refund (NR) receipts;
all discounts;
other registrations that have reduced the day's sales and their amount;
number of incomplete sales.

3. When no report or only one of the above mentioned reports has been generated, the next report shall contain all the data for the entire period (from the time of the previous Z daily report to the time of the new report).
QR code
Qr code is made by invoice_date(ddmmyyyy)#time(hhmmss)#sdc number#sdc_receipt_number#internal_data#receipt_signature


Technical specification for CIS
https://www.rra.gov.rw/fileadmin/user_upload/cisforvsdc_technical_specsnew.pdf

FIGMA: (provisional)
https://www.figma.com/file/vrl5An37XL5Tsn6DtWKhzY/YegoBox-Project?node-id=0%3A1

Mirror Flow
 
https://miro.com/app/board/uXjVOPlBYQ4=/ 
