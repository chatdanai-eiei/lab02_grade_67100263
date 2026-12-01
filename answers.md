# Lab L2 Answers

**Student ID:** 67100263

## Q1. Why do we check grades from A down to F? Why does a score of 101 throw an error instead of returning F?

I check the grades from A to F because the program needs to check the highest score first. If the score is 101, the program shows an error because the score must be between 0 and 100. It should not give the grade F.

## Q2. Why is nickname declared as String? while name is String? How does ?? work?

I use String? for nickname because some students may not have a nickname. But name is String because every student must have a name. The ?? operator checks the nickname. If there is no nickname, it uses the full name instead.

## Q3. What happened without Expanded? What does LayoutBuilder use to choose Row or Column?

Without Expanded, a long name may not fit inside the card and can cause an overflow. LayoutBuilder checks the screen width. If the width is more than 600 pixels, it uses Row. If the width is 600 pixels or less, it uses Column.

## Test Results

| Test | Result |
|---|---|
| Grade calculation | Passed |
| Student class | Passed |
| Average calculation | Passed |
| Portrait layout | Passed |
| Landscape layout | Passed |
| Flutter automated tests | Passed |

## AI Usage

I used ChatGPT to help me understand the code and fix some problems. I also ran the program and checked the results by myself.