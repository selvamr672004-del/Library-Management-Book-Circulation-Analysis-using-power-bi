# DAX measures (table `_Measures`)

**Circulation / Total Loans**
```dax
Total Loans = COUNTROWS(Loans)
```
**Members / Active Members**
```dax
Active Members = DISTINCTCOUNT(Loans[Member_ID])
```
**Members / Total Members**
```dax
Total Members = COUNTROWS(Members)
```
**Members / Active Status Members**
```dax
Active Status Members = CALCULATE([Total Members], Members[Membership_Status] = "Active")
```
**Members / Loans per Borrower**
```dax
Loans per Borrower = DIVIDE([Total Loans], [Active Members])
```
**Circulation / Open Loans**
```dax
Open Loans = CALCULATE([Total Loans], Loans[Loan_Status] IN {"Issued", "Overdue"})
```
**Circulation / Overdue Loans**
```dax
Overdue Loans = CALCULATE([Total Loans], Loans[Loan_Status] = "Overdue")
```
**Circulation / Returned Loans**
```dax
Returned Loans = CALCULATE([Total Loans], Loans[Loan_Status] IN {"Returned On Time", "Returned Late"})
```
**Circulation / Late Return %**
```dax
Late Return % = DIVIDE(CALCULATE([Total Loans], Loans[Loan_Status] = "Returned Late"), [Returned Loans])
```
**Circulation / Overdue %**
```dax
Overdue % = DIVIDE([Overdue Loans], [Total Loans])
```
**Circulation / Avg Days Late (Returned Late)**
```dax
Avg Days Late (Returned Late) = CALCULATE(AVERAGE(Loans[Late_Days]), Loans[Loan_Status] = "Returned Late")
```
**Circulation / Loans PY**
```dax
Loans PY = CALCULATE([Total Loans], SAMEPERIODLASTYEAR('Date'[Date]))
```
**Circulation / Loans YoY %**
```dax
Loans YoY % = DIVIDE([Total Loans] - [Loans PY], [Loans PY])
```
**Inventory / Total Titles**
```dax
Total Titles = COUNTROWS(Books)
```
**Inventory / Total Copies**
```dax
Total Copies = SUM(Books[Total_Copies])
```
**Inventory / Available Copies**
```dax
Available Copies = SUM(Books[Copies_Available])
```
**Inventory / Utilisation %**
```dax
Utilisation % = DIVIDE(SUM(Books[Copies_Issued]), [Total Copies])
```
**Inventory / Out of Stock Titles**
```dax
Out of Stock Titles = CALCULATE([Total Titles], Books[Copies_Available] = 0)
```
**Inventory / Collection Value**
```dax
Collection Value = SUMX(Books, Books[Total_Copies] * Books[Unit_Price_INR])
```
**Inventory / Copies Held by Branch**
```dax
Copies Held by Branch = CALCULATE([Total Copies], USERELATIONSHIP(Books[Branch_ID], Branches[Branch_ID]))
```
**Fines / Fines Billed**
```dax
Fines Billed = SUM(Fines[Fine_INR])
```
**Fines / Fines Collected**
```dax
Fines Collected = CALCULATE([Fines Billed], Fines[Payment_Status] = "Paid")
```
**Fines / Fines Pending**
```dax
Fines Pending = CALCULATE([Fines Billed], Fines[Payment_Status] = "Pending")
```
**Fines / Fines Waived**
```dax
Fines Waived = CALCULATE([Fines Billed], Fines[Payment_Status] = "Waived")
```
**Fines / Collection Rate %**
```dax
Collection Rate % = DIVIDE([Fines Collected], [Fines Billed] - [Fines Waived])
```
**Reservations / Total Reservations**
```dax
Total Reservations = COUNTROWS(Reservations)
```
**Reservations / Waiting Reservations**
```dax
Waiting Reservations = CALCULATE([Total Reservations], Reservations[Reservation_Status] = "Waiting")
```
**Reservations / Fulfilment %**
```dax
Fulfilment % = DIVIDE(CALCULATE([Total Reservations], Reservations[Reservation_Status] = "Fulfilled"), [Total Reservations])
```
**Reservations / Avg Queue Position**
```dax
Avg Queue Position = AVERAGE(Reservations[Queue_Position])
```
**Branches / Loans per Staff**
```dax
Loans per Staff = DIVIDE([Total Loans], SUM(Branches[Staff_Count]))
```