# One file, many products

A bulk upload saves hours of typing. It also lets one bad file change many data packages at once.

## Where it can go wrong

| Stage | Risk | What I check |
|---|---|---|
| Template | A column is missing or holds old values | The file against the form and the current product data |
| Data entry | Cells are empty, mistyped or contradict each other | One broken rule at a time, then a few combined |
| Upload | The file type is wrong, or a sheet or header was changed | Files that a real user could upload by mistake |
| Validation | A bad row passes, or the message blames the wrong field | The result and the wording of the message |
| Approval | The approved data differs from the uploaded data | One row traced from the file to the final screen |

## How I choose the tests

- Prove the main path works first, for new and for revised products.
- Put most of the effort into negative scenarios, because the file accepts anything a user can type.
- Read the steps of existing test cases before adding one, so the same check is not run twice under another title.
- List open questions for the developers early, such as which columns are mandatory.

## Sample test cases

| ID | Test case | Type | Expected result |
|---|---|---|---|
| BU-01 | Upload a file with three valid new packages | Positive | Three requests are created with the same values |
| BU-02 | Upload a file with one revised price | Positive | Only that price changes |
| BU-03 | Leave the price empty | Negative | The row is rejected and the message names the price |
| BU-04 | Type letters in the price column | Negative | The row is rejected and the message names the price |
| BU-05 | Use a package ID that does not exist | Negative | The message says the package ID was not found |
| BU-06 | Set the end date before the start date | Negative | The row is rejected for its date range |
| BU-07 | Put the same package in two rows | Negative | The duplicate is reported |
| BU-08 | Rename a column header | Negative | The file is refused and the header is named |
| BU-09 | Upload a PDF | Negative | The file is refused before processing starts |
| BU-10 | Upload one invalid row between two valid rows | Negative | The invalid row is reported, and the valid rows follow the agreed rule |
| BU-11 | Use a sales channel that does not exist | Negative | The row is rejected and the message names the channel |
| BU-12 | Set the quota to 0 GB | Negative | The row is rejected and the message names the quota |

## Sample defect report

**Title:** Upload shows "Success" although one row was rejected

**Steps**

1. Prepare a file with three data packages. Give row 2 the price "abc".
2. Upload the file.
3. Open package 2.

**Expected:** The result shows that row 2 failed, and why.

**Actual:** The page shows "Success". Package 2 keeps its old price.

**Impact:** The user believes every price changed, so a wrong price stays live.

## Manual or automated

| Approach | Used for |
|---|---|
| Manual | New screens, unclear rules and error wording, where judgement matters |
| Automated | Stable rules that repeat on every release, such as required fields, formats and date ranges |
| Production check | A small, safe sanity test. Limits and large files stay in the test environment |
