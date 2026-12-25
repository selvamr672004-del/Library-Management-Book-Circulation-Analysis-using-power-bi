# Library Circulation: Power BI Project

## Open it
1. Extract the zip so that this folder is `C:\LibraryBI`.
2. Open `LibraryCirculation.pbip` in a recent Power BI Desktop. If it will not open, enable the Power BI Project, TMDL and PBIR options under File > Options > Preview features.
3. Click **Refresh**. Visuals are empty until the data loads.
4. Extracted elsewhere? Transform data > Edit parameters > `DataFilePath`.
5. To get a single .pbix: File > Save as > Power BI file.

## Model
Facts: Loans (12,000), Fines (6,235), Reservations (5,000). Dimensions: Books (1,500), Members (1,200), Branches (8), Date.
Books and Members link to Branches through inactive relationships, to avoid ambiguous filter paths. The Branch slicer filters loans and fines by the loan's branch; it does not filter reservations, members or book stock (the "Copies Held by Branch" measure does).

## Pages
Overview, Circulation Analysis, Overdue and Fines, City Analysis (modelled on the example report).
If the map is blank, enable map visuals under File > Options > Security.

## Headline figures (whole dataset)
- 12,000 loans, 2023 to 2026, steady at about 2,900 to 3,100 a year.
- 47.5% of returned loans came back late. 1,043 loans are overdue and 26 are still issued.
- Fines: Rs 38.80 lakh billed, 26.88 lakh paid, 9.72 lakh pending, 2.20 lakh waived.
- Almost all fine value (Rs 37.67 lakh) comes from the 1,043 never-returned loans.
- Reservation fulfilment is 48.1%. Copy utilisation is 52.3%.

## Data issues to confirm with the data owner
- 3,798 loans are dated before the member's join date.
- 10,486 loans are at a different branch from the book's branch (inter-library lending, or a data error).
- Relative to 25 Dec 2026, some dates are in the future: 43 issues, 182 returns, 13 reservations, 1 join.
- Overdue late days are calculated as of 17 Dec 2026 and do not update by themselves.
- 1,124 fine payments are dated before the loan's due date.
- Books' Copies_Issued (12,418) does not match open loans (1,069), so Utilisation % reflects the Books sheet only.
