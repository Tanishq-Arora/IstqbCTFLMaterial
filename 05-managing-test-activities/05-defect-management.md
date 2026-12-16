# ISTQB CTFL v4.0.1 — Chapter 5.5
# Defect Management

## 1. Learning Objectives

After completing this section, you should be able to:

- Understand the objectives of defect reports.
- Identify the typical contents of a defect report.
- Understand the purpose of defect reporting.
- Differentiate severity and priority.
- Understand common defect statuses.
- Understand how defect reports support defect resolution.
- Explain how defect information contributes to product quality and process improvement.

---

# 2. Defect Management — Overview

Defect management is the process of recording, tracking, assessing and managing defects identified during software development and testing.

It helps ensure that reported defects are investigated and handled appropriately.

A defect report provides information about an anomaly so that the people responsible can investigate, resolve and track it.

### In simple terms

Defect management answers:

- What went wrong?
- Where did it happen?
- How can it be reproduced?
- How serious is it?
- How urgently should it be fixed?
- What is its current status?

---

# 3. Objectives of Defect Reports

According to the supplied material, typical defect reports have three main objectives.

## 3.1 Provide Sufficient Information for Defect Resolution

A defect report should provide those responsible for handling and resolving reported defects with sufficient information to resolve the issue.

### Example

A tester reports that payment fails when a user applies a valid discount coupon.

A useful defect report should contain:
- Steps to reproduce.
- Test data used.
- Expected result.
- Actual result.
- Application build.
- Relevant logs or screenshots.

Without sufficient information, developers may struggle to reproduce and investigate the defect.

## 3.2 Provide a Means of Tracking Work Product Quality

Defect reports help assess and track the quality of a software work product.

Example:

If 30 critical defects are identified in a payment module, this information provides an indication of the module's quality and associated risks.

Defect reports can help stakeholders understand:
- Number of defects.
- Defect severity.
- Defect status.
- Defect distribution.
- Defect trends.

## 3.3 Provide Ideas for Process Improvement

Defect reports can reveal weaknesses in the development and testing processes.

Example:

If multiple defects are caused by unclear requirements, the organization may improve its requirement review process.

If several defects are introduced during code integration, the team may improve integration practices and automated testing.

### Exam Takeaway

The three objectives are:

1. Support defect resolution.
2. Track work product quality.
3. Improve development and test processes.

---

# 4. Defect Report

## Definition

A defect report is a record of a detected anomaly that provides information necessary to investigate, resolve and track the defect.

A defect report logged during dynamic testing typically contains several pieces of information.

## 4.1 Unique Identifier

Every defect report should have a unique identifier.

Examples:
- BUG-101
- DEFECT-245
- JIRA-1234

Purpose:
- Uniquely identify the defect.
- Track it throughout its lifecycle.
- Reference it in other reports and discussions.

## 4.2 Title / Short Summary

A short summary describing the anomaly being reported.

Example:

`Payment fails when user applies a valid discount coupon`

A good title should be:
- Clear.
- Concise.
- Specific.
- Focused on the observed problem.

Avoid vague titles such as:
- Payment issue.
- Login not working.
- Application problem.

## 4.3 Date, Organization and Author

The report should identify:
- Date when the anomaly was observed.
- Issuing organization.
- Author of the report.
- Author's role.

Example:

| Field | Value |
|---|---|
| Date | 08-Dec-2026 |
| Organization | QA Team |
| Author | Test Engineer |
| Role | Automation QA |

Purpose:
Establishes when and by whom the defect was reported.

## 4.4 Identification of Test Object and Test Environment

The report should identify the test object and the environment in which the defect was observed.

Example:

| Field | Value |
|---|---|
| Test Object | E-commerce Android App |
| Application Build | 2.5.1 |
| OS | Android 15 |
| Device | Samsung Galaxy |
| Environment | QA |

Purpose:
Helps developers reproduce the defect under the relevant conditions.

## 4.5 Context of the Defect

The report should describe the context in which the defect was identified.

This may include:
- Test case being executed.
- Test activity being performed.
- SDLC phase.
- Test technique used.
- Checklist used.
- Test data used.

Example:

- Test Case: TC_PAYMENT_015
- Test Activity: Payment validation
- Test Technique: Equivalence Partitioning
- Test Data: Valid coupon code SAVE20
- SDLC Phase: System Testing

Purpose:
Provides context about how and where the anomaly was identified.

## 4.6 Description of Failure

The report should describe the failure in enough detail to enable reproduction and resolution.

It should include:
- Steps that detected the anomaly.
- Relevant test logs.
- Database dumps, where applicable.
- Screenshots.
- Screen recordings.
- Other supporting evidence.

Example:

**Steps to reproduce:**

1. Open the e-commerce application.
2. Log in with a valid account.
3. Add an item to the cart.
4. Apply a valid discount coupon.
5. Click Proceed to Payment.

**Observed behaviour:**

The application displays an error message and does not proceed to payment.

**Supporting evidence:**

Screenshot and application logs attached.

Purpose:
Makes the defect reproducible and easier to investigate.

## 4.7 Expected Results and Actual Results

A defect report should clearly distinguish between expected and actual results.

| Expected Result | Actual Result |
|---|---|
| Valid coupon should be applied successfully. | Application displays an error. |
| Discount should be reflected in the total. | Original amount remains unchanged. |

**Exam Trap:**

- Expected result = What should happen.
- Actual result = What happened.

## 4.8 Severity of the Defect

Severity represents the degree of impact of the defect on the interests of stakeholders or requirements.

Example:

A payment application crashes whenever a user attempts to complete a transaction.

This may be a high-severity defect because it affects a critical business function.

## 4.9 Priority to Fix

Priority indicates the relative importance or urgency of fixing a defect.

Example:

A spelling mistake on the homepage may have low severity but high priority if it appears in a major marketing campaign.

## 4.10 Status of the Defect

The defect report should include the current status of the defect.

Examples from the supplied material:

- Open.
- Deferred.
- Duplicate.
- Waiting to be fixed.
- Awaiting confirmation testing.
- Re-opened.
- Closed.
- Rejected.

The status indicates the current state of the defect in the defect management process.

## 4.11 References

The report may contain references to related work products, such as:
- Test case.
- Requirement.
- User story.
- Test execution.
- Related defect.
- Supporting documentation.

Example:

`Reference: TC_PAYMENT_015`

Purpose:
Helps maintain traceability between defects and related test work products.

---

# 5. Complete Defect Report — Practical Example

Consider an e-commerce application where payment fails after applying a valid coupon.

| Field | Example |
|---|---|
| Defect ID | BUG-101 |
| Title | Payment fails after applying valid coupon |
| Date | 08-Dec-2026 |
| Author | QA Engineer |
| Role | Automation Tester |
| Test Object | E-commerce Android Application |
| Build | 2.5.1 |
| Environment | QA |
| Test Case | TC_PAYMENT_015 |
| Test Data | Valid coupon SAVE20 |
| Steps | Login → Add product → Apply coupon → Proceed to payment |
| Expected Result | User should proceed to payment with the discounted amount |
| Actual Result | Application displays an error and payment cannot proceed |
| Severity | High |
| Priority | High |
| Status | Open |
| Evidence | Screenshot, logs and screen recording |
| Reference | TC_PAYMENT_015 |

This example demonstrates how a defect report provides sufficient information for investigation, resolution and tracking.

---

# 6. Severity vs Priority

This is an important distinction for ISTQB examinations and real-world testing.

## Severity

Severity describes the degree of impact of a defect on the system, stakeholders or requirements.

It answers:

**How badly does this defect affect the product?**

## Priority

Priority describes the relative importance or urgency of fixing a defect.

It answers:

**How soon should this defect be fixed?**

### Comparison

| Severity | Priority |
|---|---|
| Degree of impact | Urgency of fixing |
| Focuses on the effect of the defect | Focuses on when the defect should be fixed |
| Primarily relates to product impact | Relates to business and project decisions |
| Often assessed by QA and technical teams | Often decided with input from business stakeholders |

## Practical Scenarios

### Scenario 1: High Severity + High Priority

A payment application crashes for every user attempting to complete a transaction.

- Severity: High.
- Priority: High.

Reason:
Critical functionality is unavailable and requires urgent resolution.

### Scenario 2: High Severity + Low Priority

A rarely used legacy report produces an incorrect result, but the feature is scheduled for removal in the next release.

- Severity: High.
- Priority: Potentially Low.

Reason:
The impact is significant when the defect occurs, but the business may decide that fixing it is not urgent.

### Scenario 3: Low Severity + High Priority

The company logo is incorrect on the homepage immediately before a major product launch.

- Severity: Low.
- Priority: High.

Reason:
Functionality is unaffected, but the issue has immediate business and reputational importance.

### Scenario 4: Low Severity + Low Priority

A minor alignment issue exists on an internal settings page.

- Severity: Low.
- Priority: Low.

Reason:
The impact and urgency are both limited.

**Exam Trap:**

High severity does not always mean high priority. A low-severity defect can have high priority.

---

# 7. Defect Lifecycle

The exact defect lifecycle can differ between organizations and projects.

The following is a common workflow to understand the statuses mentioned in the supplied material.

## Typical Defect Workflow

1. New / Open.
2. Assigned.
3. In Progress.
4. Fixed / Resolved.
5. Awaiting Confirmation Testing.
6. Closed.

A defect may also move to other statuses, such as:
- Rejected.
- Duplicate.
- Deferred.
- Reopened.

## Explanation of Important Statuses

| Status | Meaning |
|---|---|
| Open | Defect has been reported and is awaiting investigation or action |
| Assigned | Defect has been assigned to a responsible person |
| In Progress | Defect is being investigated or fixed |
| Fixed / Resolved | Developer has implemented a fix |
| Awaiting Confirmation Testing | Fix is ready for verification |
| Closed | Tester has confirmed the fix and closed the defect |
| Reopened | Defect still exists or has reappeared after being marked as fixed |
| Rejected | Report is not accepted as a valid defect |
| Duplicate | Same defect has already been reported |
| Deferred | Fix has been postponed to a later release or time |

## Example Workflow

A tester reports that the login button does not work.

- Open: Tester reports the defect.
- Assigned: Defect is assigned to a developer.
- In Progress: Developer investigates the issue.
- Fixed: Developer implements the correction.
- Awaiting Confirmation Testing: Fix is deployed to the test environment.
- Closed: Tester verifies the fix successfully.

If the issue still occurs during confirmation testing:

- Reopened: Tester reopens the defect.

**Important:**

A developer marking a defect as fixed does not automatically mean that the tester should close it. Confirmation testing is needed to verify the correction.

---

# 8. Defect Management Activities

A typical defect management process includes:

1. Defect detection: Identify an anomaly through testing, reviews or other activities.
2. Defect reporting: Record the defect with sufficient information.
3. Defect classification: Categorize the defect and assess its characteristics.
4. Defect prioritization: Decide the urgency of fixing it.
5. Defect assignment: Assign responsibility for investigation and resolution.
6. Defect resolution: Investigate and implement an appropriate correction.
7. Confirmation testing: Verify whether the correction resolves the reported defect.
8. Regression testing: Check whether the change has introduced adverse effects elsewhere.
9. Defect closure: Close the defect when the resolution has been confirmed.

**Remember:**

- Confirmation testing verifies the fix.
- Regression testing checks for unintended side effects.

---

# 9. Confirmation Testing vs Regression Testing

| Confirmation Testing | Regression Testing |
|---|---|
| Checks whether the original defect has been fixed | Checks whether changes have introduced side effects |
| Focuses on the previously failing functionality | Focuses on affected and potentially unaffected areas |
| Uses tests that previously failed, where appropriate | Uses tests covering areas that may be affected by the change |
| Answers: Is the original defect fixed? | Answers: Did the change break anything else? |

### Example

A login defect is fixed.

**Confirmation testing:**
Verify that the login functionality now works.

**Regression testing:**
Verify that password reset, session management and other related functionality still work correctly.

---

# 10. Practical SDET Example

Consider a mobile application tested using Appium and an API automation framework using Rest Assured.

A tester identifies that payment fails when an expired token is used.

A useful defect report should include:

- Unique defect ID.
- Application build.
- Device and OS version.
- API endpoint.
- Request payload.
- Response body.
- Expected and actual response.
- Reproduction steps.
- Relevant logs.
- Severity and priority.
- Related test case identifier.

This information helps developers reproduce and investigate the issue.

---

# 11. Common ISTQB Exam Traps

1. Defect reports support defect resolution, quality tracking and process improvement.
2. A defect report should contain sufficient information for investigation and resolution.
3. A unique identifier helps track the defect.
4. The test object and test environment help reproduce the defect.
5. Context includes the test case, test activity, SDLC phase, technique and test data.
6. Expected results and actual results are different.
7. Severity measures impact; priority measures urgency.
8. High severity does not always mean high priority.
9. A duplicate defect has already been reported.
10. A deferred defect is valid but postponed.
11. A rejected defect report is not accepted as a valid defect.
12. A reopened defect still exists or has reappeared after being marked as fixed.
13. Confirmation testing checks whether the original defect has been fixed.
14. Regression testing checks for unintended side effects.
15. Defect reports can reveal weaknesses in requirements, development and testing processes.

---

# 12. Section B — Additional Practice Questions

*Original ISTQB-style practice questions. These are not official ISTQB examination questions.*

## Q1. Which of the following is NOT a typical objective of a defect report?

A. Providing sufficient information to resolve the reported defect.
B. Tracking the quality of the work product.
C. Providing ideas for improving development and testing processes.
D. Guaranteeing that no further defects will occur in the software.

**Correct Answer: D**

**Explanation:**

The three objectives are:
- Support defect resolution.
- Track work product quality.
- Provide ideas for process improvement.

A defect report cannot guarantee that no further defects will occur.

**Topic:** Objectives of Defect Reports.

---

## Q2. During testing, several defects are identified because requirements are frequently misunderstood. How can defect reports help the organization?

A. By eliminating the need for requirement reviews.
B. By providing information that can help improve development and test processes.
C. By ensuring that developers cannot introduce further defects.
D. By automatically correcting the requirements.

**Correct Answer: B**

**Explanation:**

Defect reports can reveal recurring problems in development and testing.

The organization can use this information to improve requirement clarification, reviews and communication.

**Topic:** Process Improvement.

---

## Q3. Which objective of defect reporting is MOST directly supported by recording defect trends and defect status?

A. Tracking the quality of the work product.
B. Increasing the number of test cases.
C. Reducing test execution time.
D. Eliminating configuration management.

**Correct Answer: A**

**Explanation:**

Defect trends and statuses provide information about the quality of the work product.

**Topic:** Defect Report Objectives.

---

## Q4. A tester reports a defect with the title "Application not working". The developer cannot understand the problem. Which improvement would be MOST useful?

A. Remove the defect identifier.
B. Add a clear summary and detailed reproduction steps.
C. Remove the expected result.
D. Change the defect priority to High.

**Correct Answer: B**

**Explanation:**

A useful defect report should contain a meaningful title and a description that enables reproduction and resolution.

Changing priority does not provide the missing technical information.

**Topic:** Defect Report Content.

---

## Q5. Which information helps uniquely identify a defect report?

A. Test environment.
B. Unique identifier.
C. Expected result.
D. Test technique.

**Correct Answer: B**

**Explanation:**

Every defect report should contain a unique identifier, such as BUG-101.

**Topic:** Defect Report Fields.

---

## Q6. A defect occurs only on Android 15 but cannot be reproduced on Android 14. Which defect report information is MOST relevant?

A. Author's designation only.
B. Test object and test environment.
C. Defect priority only.
D. Number of test cases executed.

**Correct Answer: B**

**Explanation:**

The test object and environment identify the conditions under which the defect occurred.

Operating system, device, application build and environment details can help reproduce the issue.

**Topic:** Test Object and Environment.

---

## Q7. A defect report states that the payment button was clicked, but the application displayed an error. Which additional information would BEST help the developer reproduce the problem?

A. Only the tester's name.
B. Steps to reproduce, test data and relevant logs.
C. Only the defect priority.
D. Only the date of the next release.

**Correct Answer: B**

**Explanation:**

The failure description should include the steps that detected the anomaly and relevant supporting evidence.

**Topic:** Failure Description.

---

## Q8. A tester reports that the system displays ₹1,000 instead of the expected ₹900 after applying a discount. Which fields should clearly capture this difference?

A. Expected result and actual result.
B. Defect identifier and author.
C. Priority and status.
D. Test environment and issuing organization.

**Correct Answer: A**

**Explanation:**

Expected results describe the correct behaviour, while actual results describe the observed behaviour.

**Topic:** Expected vs Actual Results.

---

## Q9. Which of the following is an example of a useful reference in a defect report?

A. Tester's favourite programming language.
B. Related test case identifier.
C. Developer's personal opinion.
D. Office location.

**Correct Answer: B**

**Explanation:**

References can link a defect report to related test cases and other relevant work products.

**Topic:** References.

---

## Q10. A defect report contains a test case identifier, test data, test technique and the SDLC phase in which the defect was found. Which report element is being documented?

A. Context of the defect.
B. Defect severity.
C. Defect priority.
D. Defect status.

**Correct Answer: A**

**Explanation:**

The context includes the test case, test activity, SDLC phase, test technique, checklist and test data used.

**Topic:** Defect Context.

---

## Q11. What does severity describe?

A. How urgently a defect should be fixed.
B. The degree of impact of a defect on stakeholder interests or requirements.
C. The number of developers assigned to a defect.
D. The time required to execute a test case.

**Correct Answer: B**

**Explanation:**

Severity describes the degree of impact caused by the defect.

Priority concerns the urgency or importance of fixing it.

**Topic:** Severity.

---

## Q12. A spelling mistake appears on the homepage immediately before a major product launch. The application functionality is unaffected. Which classification is MOST appropriate?

A. High severity, low priority.
B. Low severity, high priority.
C. High severity, high priority.
D. Low severity, low priority.

**Correct Answer: B**

**Explanation:**

The defect has low functional impact, so severity is low.

However, because it appears on the homepage before a major launch, the business may require an urgent fix.

**Topic:** Severity and Priority.

---

## Q13. A critical banking transaction occasionally produces an incorrect balance. Which classification is MOST appropriate?

A. Low severity, low priority.
B. Low severity, high priority.
C. High severity, high priority.
D. High severity, low priority in every situation.

**Correct Answer: C**

**Explanation:**

Incorrect account balances affect a critical banking function and can have serious consequences.

This would normally be considered high severity and high priority.

**Topic:** Severity and Priority.

---

## Q14. Which statement is CORRECT?

A. Severity and priority always have the same value.
B. Priority measures the technical impact of a defect.
C. Severity describes impact, while priority describes urgency to fix.
D. Every high-severity defect must be fixed before every low-severity defect.

**Correct Answer: C**

**Explanation:**

Severity and priority represent different aspects of a defect.

Business decisions may result in a low-severity defect receiving high priority or a high-severity defect receiving lower priority.

**Topic:** Severity vs Priority.

---

## Q15. A developer has corrected a defect and deployed the fix to the test environment. The tester must now verify the correction. Which status is MOST appropriate?

A. Duplicate.
B. Awaiting confirmation testing.
C. Rejected.
D. Deferred.

**Correct Answer: B**

**Explanation:**

Once the fix is available for verification, the defect may be marked as awaiting confirmation testing.

**Topic:** Defect Status.

---

## Q16. A defect is reported, but investigation shows that the same issue has already been logged under another defect identifier. What should its status be?

A. Reopened.
B. Deferred.
C. Duplicate.
D. Closed after confirmation testing.

**Correct Answer: C**

**Explanation:**

A duplicate defect report represents an issue that has already been reported.

**Topic:** Defect Status.

---

## Q17. A defect was marked as fixed, but confirmation testing shows that the problem still exists. What should the tester do?

A. Close the defect.
B. Reopen the defect.
C. Mark it as duplicate.
D. Delete the defect report.

**Correct Answer: B**

**Explanation:**

If the defect still exists after the fix, it should be reopened for further investigation.

**Topic:** Defect Lifecycle.

---

## Q18. A valid defect is identified, but the product owner decides that it will be fixed in a later release. Which status is MOST appropriate?

A. Deferred.
B. Duplicate.
C. Rejected.
D. Closed after confirmation testing.

**Correct Answer: A**

**Explanation:**

A deferred defect is a valid defect whose resolution has been postponed.

**Topic:** Defect Status.

---

## Q19. A tester reports an issue, but investigation confirms that the observed behaviour is correct according to the requirements. Which status is MOST appropriate?

A. Reopened.
B. Rejected.
C. Awaiting confirmation testing.
D. Deferred.

**Correct Answer: B**

**Explanation:**

A defect may be rejected if investigation determines that the reported behaviour is not a defect.

**Topic:** Defect Status.

---

## Q20. A developer receives a defect report stating only: "Login is broken." The developer asks the tester for additional information. Which information would be MOST useful?

A. Tester's office location.
B. Steps to reproduce, test data, expected and actual results, environment and supporting evidence.
C. Only the defect priority.
D. Only the date when the next sprint starts.

**Correct Answer: B**

**Explanation:**

A defect report should contain sufficient information to reproduce and resolve the issue.

**Topic:** Defect Report Content.

---

## Q21. An automation test fails because the application returns HTTP 500. The tester logs a defect with the request payload, response body, timestamp, environment and relevant logs. Which objective is BEST supported?

A. Providing sufficient information to resolve the issue.
B. Eliminating the need for defect tracking.
C. Determining the project budget.
D. Guaranteeing that the defect will not recur.

**Correct Answer: A**

**Explanation:**

The request payload, response, timestamp, environment and logs provide useful evidence for investigation and reproduction.

**Topic:** Defect Resolution.

---

## Q22. A team observes that most defects in a release are caused by incorrect requirement interpretation. What is the BEST use of defect reports in this situation?

A. Close all reported defects immediately.
B. Use the information to identify opportunities for process improvement.
C. Stop documenting defects.
D. Increase defect priority for every issue.

**Correct Answer: B**

**Explanation:**

Defect reports can reveal recurring problems and help organizations improve their development and testing processes.

**Topic:** Process Improvement.

---

## Q23. During confirmation testing, the tester verifies that the original defect is fixed. However, another previously working feature now fails because of the code change. Which testing activity should help detect this new problem?

A. Regression testing.
B. Defect reporting only.
C. Test estimation.
D. Configuration identification only.

**Correct Answer: A**

**Explanation:**

Confirmation testing checks whether the original defect has been fixed.

Regression testing checks whether changes have introduced unintended side effects in other parts of the system.

**Topic:** Confirmation vs Regression Testing.

---

## Q24. A defect report contains screenshots and logs but does not mention the test case or test data used. Which part of the defect report is MOST incomplete?

A. Context of the defect.
B. Unique identifier.
C. Author's role.
D. Defect status.

**Correct Answer: A**

**Explanation:**

The context includes the test case, test activity, test technique, checklist and test data used.

**Topic:** Defect Context.

---

## Q25. A defect report contains a unique identifier, title, environment, reproduction steps, expected result, actual result, severity and priority. Which important field from the supplied material is still missing?

A. Status of the defect.
B. Developer's salary.
C. Tester's working hours.
D. Project office address.

**Correct Answer: A**

**Explanation:**

Defect status is one of the typical fields identified in the supplied material.

**Topic:** Defect Report Content.

---

# 13. Answer Key

| Question | Answer | Topic |
|---|---|---|
| 1 | D | Defect report objectives |
| 2 | B | Process improvement |
| 3 | A | Quality tracking |
| 4 | B | Defect report content |
| 5 | B | Unique identifier |
| 6 | B | Test object and environment |
| 7 | B | Failure description |
| 8 | A | Expected vs actual result |
| 9 | B | References |
| 10 | A | Defect context |
| 11 | B | Severity |
| 12 | B | Low severity, high priority |
| 13 | C | High severity, high priority |
| 14 | C | Severity vs priority |
| 15 | B | Confirmation testing |
| 16 | C | Duplicate |
| 17 | B | Reopened |
| 18 | A | Deferred |
| 19 | B | Rejected |
| 20 | B | Defect report content |
| 21 | A | Defect resolution |
| 22 | B | Process improvement |
| 23 | A | Regression testing |
| 24 | A | Defect context |
| 25 | A | Defect status |

---

# 14. Quick Revision Sheet

## Defect Report — Remember These Fields

1. Unique identifier.
2. Title / short summary.
3. Date of observation.
4. Issuing organization.
5. Author and role.
6. Test object and test environment.
7. Context of the defect.
8. Failure description and reproduction steps.
9. Supporting evidence: logs, database dumps, screenshots or recordings.
10. Expected and actual results.
11. Severity.
12. Priority.
13. Defect status.
14. References, such as related test cases.

## Defect Report Objectives

| Objective | Meaning |
|---|---|
| Defect resolution | Provide sufficient information to resolve the issue |
| Quality tracking | Track the quality of the work product |
| Process improvement | Identify opportunities to improve development and testing |

## Important Differences

| Concept | Key Meaning |
|---|---|
| Severity | Degree of impact |
| Priority | Urgency to fix |
| Expected result | What should happen |
| Actual result | What happened |
| Confirmation testing | Verify that the reported defect is fixed |
| Regression testing | Check for unintended side effects |
| Duplicate | Same issue has already been reported |
| Deferred | Valid defect postponed for later resolution |
| Reopened | Defect still exists after being marked as fixed |
| Rejected | Reported behaviour is not accepted as a defect |

---

# 15. Self-Assessment Checklist

- [ ] I understand the objectives of defect reports.
- [ ] I can explain how defect reports support defect resolution.
- [ ] I understand how defect reports help track product quality.
- [ ] I understand how defect data can improve development and testing processes.
- [ ] I can identify all typical fields of a defect report.
- [ ] I can distinguish expected results from actual results.
- [ ] I understand the importance of reproduction steps and supporting evidence.
- [ ] I can distinguish severity from priority.
- [ ] I can identify appropriate severity and priority in scenarios.
- [ ] I understand common defect statuses.
- [ ] I can explain when a defect should be reopened, deferred, rejected or marked as duplicate.
- [ ] I understand confirmation testing versus regression testing.

**Recommended practice target: 20/25 or higher.**