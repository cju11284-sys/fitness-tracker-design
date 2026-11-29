# Personal Budget Tracker

## Project Description

The Personal Budget Tracker is a console-based program designed to help users track their monthly income and expenses. Users can log earnings and spending by category, view a financial summary, and determine whether they made a profit, experienced a loss, or broke even.

## 1. IPO Chart

| Input                     | Processing                                                              | Output                              |
| ------------------------- | ----------------------------------------------------------------------- | ----------------------------------- |
| Main menu choice (1-4)    | Validate menu choice                                                    | Main menu or invalid choice message |
| Income category (1-3)     | Validate category selection                                             | Selected income category            |
| Income amount             | Validate amount is greater than or equal to 0 and add to category total | Successful income confirmation      |
| Expense category (1-3)    | Validate category selection                                             | Selected expense category           |
| Expense amount            | Validate amount is greater than or equal to 0 and add to category total | Successful expense confirmation     |
| Financial summary request | Calculate total income, total expenses, and net balance                 | Financial summary                   |
| Net balance               | Determine profit, loss, or break-even status                            | Financial status message            |
| Exit choice (4)           | End program                                                             | Goodbye message                     |

### Processing

* Initialize all income and expense categories to 0.
* Maintain separate totals for Design, Coding, and User Documentation.
* Maintain separate totals for Software, Equipment, and Workspace.
* Calculate total income and total expenses.
* Calculate the net balance by subtracting total expenses from total income.
* Use conditional statements to determine financial status.

## 2. Pseudocode

Main Program

START

    // Set all totals to 0
    designIncome = 0
    codingIncome = 0
    documentationIncome = 0

    softwareExpense = 0
    equipmentExpense = 0
    workspaceExpense = 0

    choice = 0

    WHILE choice != 4

        DISPLAY "1. Log Income"
        DISPLAY "2. Log Expense"
        DISPLAY "3. View Summary"
        DISPLAY "4. Exit"
        INPUT choice

        IF choice = 1
            CALL LogIncome

        ELSE IF choice = 2
            CALL LogExpense

        ELSE IF choice = 3
            CALL ViewSummary

        ELSE IF choice != 4
            DISPLAY "Invalid choice"

        END IF

    END WHILE

    DISPLAY "Goodbye!"
    END

Log Income

    PROCEDURE LogIncome

    DISPLAY "1. Design"
    DISPLAY "2. Coding"
    DISPLAY "3. User Documentation"
    INPUT category

    WHILE category < 1 OR category > 3
        DISPLAY "Invalid category"
        INPUT category
    END WHILE

    DISPLAY "Enter income amount"
    INPUT amount

    WHILE amount < 0
        DISPLAY "Invalid amount"
        INPUT amount
    END WHILE

    IF category = 1
        designIncome = designIncome + amount

    ELSE IF category = 2
        codingIncome = codingIncome + amount

    ELSE
        documentationIncome = documentationIncome + amount

    END IF

    DISPLAY "Income added successfully"

    END PROCEDURE

Log Expense

    PROCEDURE LogExpense

    DISPLAY "1. Software"
    DISPLAY "2. Equipment"
    DISPLAY "3. Workspace"
    INPUT category

    WHILE category < 1 OR category > 3
        DISPLAY "Invalid category"
        INPUT category
    END WHILE

    DISPLAY "Enter expense amount"
    INPUT amount

    WHILE amount < 0
        DISPLAY "Invalid amount"
        INPUT amount
    END WHILE

    IF category = 1
        softwareExpense = softwareExpense + amount

    ELSE IF category = 2
        equipmentExpense = equipmentExpense + amount

    ELSE
        workspaceExpense = workspaceExpense + amount

    END IF

    DISPLAY "Expense added successfully"

    END PROCEDURE

View Summary

    PROCEDURE ViewSummary

    totalIncome = designIncome + codingIncome + documentationIncome

    totalExpenses = softwareExpense + equipmentExpense + workspaceExpense

    netBalance = totalIncome - totalExpenses

    DISPLAY "Total Income: ", totalIncome
    DISPLAY "Total Expenses: ", totalExpenses
    DISPLAY "Net Balance: ", netBalance

    IF netBalance > 0
        DISPLAY "You made a profit"

    ELSE IF netBalance < 0
        DISPLAY "You have a loss"

    ELSE
        DISPLAY "You broke even"

    END IF

    END PROCEDURE
```

## 3. Flowchart

<img width="8192" height="4692" alt="Income Expense Budgeting Flow-2026-11-29-214519" src="https://github.com/user-attachments/assets/4d78f0b2-2b76-4309-bf83-947e8e863c1f" />


## 4. Example Output

```text
==========================================
         PERSONAL BUDGET TRACKER
==========================================

--- MAIN MENU ---
1. Log Income
2. Log Expense
3. View Financial Summary
4. Exit
Enter your choice (1-4): 3

==========================================
           FINANCIAL SUMMARY
==========================================
Total Income:   $2500.00
Total Expenses: $2100.00
Net Balance:    $400.00
Status: You are profitable this month!
==========================================

Thank you for using Personal Budget Tracker. Goodbye!
```

## 5. Conclusion

The Personal Budget Tracker organizes income and expenses into categories and uses input validation to help prevent invalid entries. It calculates the user's total income, expenses, and net balance to determine the monthly financial status.


