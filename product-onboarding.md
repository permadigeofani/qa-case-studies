# A product from draft to app

A new mobile data package is drafted, submitted, approved and then shown in customer apps. Data can get lost or changed at every handover, so I test the whole journey and not only the form.

## Status rules

| Product status | Edit | Submit | Approve | Reject | Revise | Delete |
|---|---|---|---|---|---|---|
| Draft | Allowed | Allowed | Blocked | Blocked | Blocked | Allowed |
| Waiting for approval | Blocked | Blocked | Allowed | Allowed | Blocked | Blocked |
| Rejected | Allowed | Allowed | Blocked | Blocked | Blocked | Allowed |
| Published | Blocked | Blocked | Blocked | Blocked | Allowed | Blocked |

Nine actions need a positive test. The other 15 need proof that they are blocked, on the screen and in the API.

## What I check at each step

| Step | What can go wrong | What I check |
|---|---|---|
| Create | A required field can be skipped | Mandatory fields, default values and what the form sends |
| Submit | The request differs from the form | Each field against the API request and response |
| Approve or reject | The status is wrong, or a rejected request is stuck | Approve one. Reject another, fix it and submit it again |
| Revise | A small change overwrites other values | Change one field and confirm the rest stay the same |
| Show in the app | Customers see an old price or quota | Price, quota, validity and dates against the approved request, in every sales channel |

## Sample test cases

| ID | Test case | Type | Expected result |
|---|---|---|---|
| ON-01 | Submit a draft with all required fields | Positive | Status becomes Waiting for approval |
| ON-02 | Submit a draft without a price | Negative | Submit is refused and the price field is marked |
| ON-03 | Edit a product that is waiting for approval | Negative | Edit is not available, and the API refuses the change |
| ON-04 | Approve a waiting product | Positive | Status becomes Published and the app shows the product |
| ON-05 | Reject a waiting product with a reason | Positive | Status becomes Rejected and the reason is visible |
| ON-06 | Resubmit a rejected product after fixing the price | Positive | Status becomes Waiting, and only the price has changed |
| ON-07 | Approve a product that is still a draft, through the API | Negative | The API refuses the request and the status stays Draft |
| ON-08 | Revise only the price of a published product | Positive | The new price is shown after approval, other fields stay the same |
| ON-09 | Set the end date before the start date | Negative | The date range is refused |
| ON-10 | Delete a published product | Negative | Delete is not available, and the API refuses it |
| ON-11 | Submit a package with a quota of 0 GB | Negative | Submit is refused and the quota field is marked |
| ON-12 | Remove the website from the sales channels | Positive | After approval the app still sells the package and the website does not |

## Sample defect report

**Title:** Revising the price clears the package description

**Steps**

1. Open a published data package that has a description.
2. Revise only the price from 50,000 to 45,000.
3. Submit the revision and approve it.
4. Open the package in the app.

**Expected:** Only the price changes.

**Actual:** The price is 45,000, but the description is empty.

**Impact:** Customers cannot see what they are buying.

**Where it starts:** The revise request already has an empty description, so the value is lost before approval.

## Planning coverage

1. List every sales channel and content type in a matrix, with one column for new products and one for revisions.
2. Mark each cell as passed, not run or missing.
3. Use the gaps to decide what to test next.

## When two values do not match

Start at the form and move forward: request, response, approval screen, app. Report the first place where the value differs, with the expected value, the actual value and the evidence.
