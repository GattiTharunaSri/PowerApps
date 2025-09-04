Power Apps Expense Tracker:
A low-code Expense Management App built using Microsoft Power Apps.
This app helps users track expenses, filter by category & date, search by name, and view total spending grouped by category.

Features:
Search expenses by name (TextInput control connected to Gallery).
Filter by expense type and date using dropdowns & date pickers.
Grouped summary of expenses with total per category.
Interactive gallery with dynamic labels (Category (Total Amount)).
Works with multiple data sources (SharePoint / Excel / Dataverse).

Data Source
This app connects to ExpenseList with fields like:
ID
Name
ExpenseType
Date
Amount Spent

Key Formulas:
🔹 Search by Name
Search(
    (If(
        Dropdown1.Selected.Value <> "All",
        Filter(
            ExpenseList,
            ExpenseType.Value = Dropdown1.Selected.Value && Or(
                IsBlank(ExpDate.SelectedDate),
                Date = ExpDate.SelectedDate
            )
        ),
        Filter(
            ExpenseList,
            Or(
                IsBlank(ExpDate.SelectedDate),
                Date = ExpDate.SelectedDate
            )
        )
    )),
    TextInput1.Text,
    Name
)

🔹 Filter by Category + Date
If(
    Dropdown1.Selected.Value <> "All",
    Filter(
        ExpenseList,
        ExpenseType.Value = Dropdown1.Selected.Value &&
        Or(IsBlank(ExpDate.SelectedDate), Date = ExpDate.SelectedDate)
    ),
    Filter(
        ExpenseList,
        Or(IsBlank(ExpDate.SelectedDate), Date = ExpDate.SelectedDate)
    )
)

🔹 Group Expenses & Show Totals in a pie chart
AddColumns(
    GroupBy(
        AddColumns(
            ExpenseList,
            CategoryName,
            ExpenseType.Value
        ),
        CategoryName,
        GrpExpense
    ),
    Total,
    Sum(ThisRecord.GrpExpense, 'Amount Spent'),
    Label,
    CategoryName & "(" & Sum(ThisRecord.GrpExpense, 'Amount Spent') & ")"
)

Screenshots

<img width="1271" height="717" alt="image" src="https://github.com/user-attachments/assets/18e4c981-2017-45d0-b67a-f8cac51eee4f" />
<img width="1262" height="716" alt="image" src="https://github.com/user-attachments/assets/cbd424b2-a5d9-4352-9dcc-565cff8bd6ad" />



How to Import:
Download the .zip package from this repo.
Go to make.powerapps.com
Select Apps → Import Canvas App.
Upload the .zip file.
Connect it to your own data source (Excel, SharePoint, Dataverse).


Export app metadata to GitHub using Power Platform CLI for full ALM.

Author: Tharuna Sri Gatti
