# ISTQB CTFL v4.0.1 — Chapter 5: Managing Test Activities
# Sample Questions and Practice Set

---

# Section A — User-Provided Sample Questions

The following questions are preserved from the screenshots you provided. Your selected answers are evaluated with explanations.

## Q1. How do testers add value to iteration and release planning?

**Answer Set**

A. Testers determine the priority of the user stories to be developed.

B. Testers focus only on the functional aspects of the system to be tested.

C. Testers participate in the detailed risk identification and risk assessment of user stories.

D. Testers guarantee the release of high-quality software through early test design during the release planning.

**Your Answer: C**

**Correct Answer: C**

**Result: Correct**

### Explanation

Testers add value to iteration and release planning by participating in risk identification and risk assessment of user stories.

Their testing knowledge helps the team:
- Identify potential quality risks.
- Assess the likelihood and impact of risks.
- Identify testability issues.
- Estimate testing effort.
- Suggest appropriate test activities.
- Identify dependencies and testing requirements.

### Why the other options are incorrect

- **A:** Prioritization of user stories is generally a business decision made by the product owner or relevant stakeholders. Testers provide input but do not independently determine business priorities.
- **B:** Testers consider both functional and non-functional aspects of quality, not just functionality.
- **D:** Testing cannot guarantee high-quality software. Early test design helps identify defects and risks earlier, but it cannot guarantee quality.

**Topic Mapping:** Chapter 5.1 — Test Planning / Iteration and Release Planning

**Exam Takeaway:** Testers contribute to planning by providing a quality and risk perspective, not by independently deciding business priorities or guaranteeing quality.

---

## Q2. Which TWO of the following options are the exit criteria for testing a system?

**Answer Set**

A. Test environment readiness.

B. The ability to log in to the test object by the tester.

C. Estimated defect density is reached.

D. Requirements are translated into Given/When/Then format.

E. Regression tests are automated.

**Your Answers: C & E**

**Correct Answers: C & E**

**Result: Correct**

### Explanation

Exit criteria define what must be achieved to declare a test level or testing activity complete.

They help determine whether testing can be considered sufficiently complete.

**C. Estimated defect density is reached — Correct**

Defect density can be used as an exit criterion when an agreed target or threshold has been established.

For example:
- The agreed defect density threshold has been achieved.
- The remaining defect level is within acceptable limits.

**E. Regression tests are automated — Correct**

In this question, automation of regression tests represents an agreed testing completion target. Achieving the required level of regression automation can be used as an exit criterion.

### Why the other options are incorrect

- **A. Test environment readiness:** This is generally an entry criterion because the environment must be ready before testing can begin.
- **B. Ability to log in to the test object:** This is generally an entry criterion or a basic readiness/smoke check before detailed testing.
- **D. Requirements translated into Given/When/Then format:** This relates to documenting acceptance criteria and supporting test design, not a typical system-testing exit criterion.

### Entry Criteria vs Exit Criteria

| Entry Criteria | Exit Criteria |
|---|---|
| Conditions that must be satisfied before testing starts | Conditions that must be satisfied before testing is considered complete |
| Test environment is ready | Required coverage target is achieved |
| Test data is available | Agreed defect threshold is reached |
| Test object is available | Planned tests have been executed to the agreed extent |

**Topic Mapping:** Chapter 5.1 — Test Planning / Entry and Exit Criteria

**Exam Takeaway:** Entry criteria = Ready to start. Exit criteria = Ready to finish.

---

## Q3. During a risk analysis, the following risk was identified and assessed:

- **Risk:** Response time is too long to generate a report.
- **Risk likelihood:** Medium.
- **Risk impact:** High.

**Response to risk:**

- An independent test team performs performance testing during system testing.
- A selected sample of end users performs alpha and beta acceptance testing before the release.

What measure is proposed to be taken in response to this analyzed risk?

**Answer Set**

A. Risk acceptance.

B. Contingency plan.

C. Risk mitigation.

D. Risk transfer.

**Your Answer: C**

**Correct Answer: C**

**Result: Correct**

### Explanation

Risk mitigation involves taking proactive measures to reduce the likelihood of a risk occurring or reduce its impact.

In this scenario:

- Performance testing is performed to identify response-time problems before release.
- Independent testing provides additional evaluation of performance risks.
- Alpha and beta testing provide opportunities to identify quality problems before the product is released.

These activities are intended to reduce the risk of releasing a system with unacceptable performance.

Therefore, the appropriate answer is **Risk mitigation**.

### Why the other options are incorrect

- **A. Risk acceptance:** The organization accepts the risk without taking specific action to reduce it.
- **B. Contingency plan:** A predefined action is taken if the risk materializes. It is a fallback response rather than the proactive testing approach described.
- **D. Risk transfer:** Responsibility or consequences of the risk are transferred to another party, for example through insurance or contractual arrangements.

### Risk Response Comparison

| Risk Response | Meaning | Example |
|---|---|---|
| Risk mitigation | Reduce likelihood or impact | Perform performance testing before release |
| Risk acceptance | Accept the risk | Release with an acknowledged low-level risk |
| Contingency plan | Prepare a fallback action | Use a backup reporting service if the primary service fails |
| Risk transfer | Transfer responsibility or consequences | Transfer certain financial risks through insurance |

**Topic Mapping:** Chapter 5.2 — Risk Management / Risk Treatment

**Exam Takeaway:** Proactive testing to reduce the likelihood or impact of a risk is risk mitigation.

---

# Section A — Performance Summary

| Question | Your Answer | Correct Answer | Result |
|---|---|---|---|
| Q1 | C | C | Correct |
| Q2 | C, E | C, E | Correct |
| Q3 | C | C | Correct |

**Score: 3/3**

---

# Section B — Additional Practice Questions

*These are original ISTQB-style practice questions, not official ISTQB examination questions.*

The following questions cover the major topics of Chapter 5:

- 5.1 Test Planning
- 5.2 Risk Management
- 5.3 Test Monitoring and Control
- 5.4 Configuration Management
- 5.5 Defect Management

---

## Q1. During iteration planning, a tester identifies that a user story has unclear acceptance criteria. How does the tester add value?

A. Reject the user story immediately.

B. Independently decide the business priority of the user story.

C. Collaborate with stakeholders to clarify acceptance criteria and identify potential quality risks.

D. Wait until system testing to identify the missing information.

**Correct Answer: C**

**Explanation:**

Testers contribute to planning by identifying ambiguities, improving testability and identifying quality risks early.

**Why the others are incorrect:**
- A: Rejecting a user story is not the tester's independent responsibility.
- B: Business prioritization is generally the responsibility of the product owner or relevant stakeholders.
- D: Waiting until system testing delays the identification of problems.

**Topic:** 5.1 — Test Planning

---

## Q2. Which of the following is the BEST example of an exit criterion?

A. The test environment is available.

B. All required test cases have been executed and the agreed coverage target has been achieved.

C. The test data has been prepared.

D. The application build has been delivered to the QA team.

**Correct Answer: B**

**Explanation:**

Exit criteria define the conditions that must be satisfied before testing can be considered complete.

The other options are generally entry or readiness conditions.

**Topic:** 5.1 — Entry and Exit Criteria

---

## Q3. A team is estimating the testing effort for an upcoming release. Which information would be MOST useful?

A. Only the number of developers.

B. Test scope, risks, test techniques, resources and historical information.

C. Only the number of defects in the previous release.

D. Only the expected release date.

**Correct Answer: B**

**Explanation:**

Test estimation should consider the scope and complexity of testing, risks, resources, techniques and relevant historical information.

**Topic:** 5.1 — Test Estimation

---

## Q4. A team has limited testing time. Which approach is MOST appropriate when deciding what to test first?

A. Execute test cases alphabetically.

B. Execute the easiest test cases first.

C. Prioritize testing based on risk and business importance.

D. Execute only automated test cases.

**Correct Answer: C**

**Explanation:**

Risk-based prioritization helps focus testing on areas with higher likelihood and impact of failure.

**Topic:** 5.1 — Test Planning / Risk-Based Testing

---

## Q5. A test manager identifies that a critical payment feature has a high likelihood of failure and a high business impact. What should the team do?

A. Reduce testing effort for the feature.

B. Prioritize testing of the feature.

C. Ignore the risk until a defect is reported.

D. Test the feature only after release.

**Correct Answer: B**

**Explanation:**

High-risk features deserve greater testing attention because their failure could have significant consequences.

**Topic:** 5.2 — Product Risk

---

## Q6. Which TWO activities are examples of product risk analysis?

A. Identifying potential failures in a payment module.

B. Calculating the project team's salary.

C. Assessing the likelihood and impact of a security vulnerability.

D. Assigning annual leave to testers.

**Correct Answers: A and C**

**Explanation:**

Product risk analysis includes identifying product risks and assessing their likelihood and impact.

**Topic:** 5.2 — Risk Analysis

---

## Q7. A system may become unavailable during peak traffic. The team performs load testing before release to reduce this possibility. Which risk response is being applied?

A. Risk acceptance.

B. Risk mitigation.

C. Risk transfer.

D. Risk avoidance through cancellation of the project.

**Correct Answer: B**

**Explanation:**

Load testing is a proactive measure intended to identify performance problems and reduce the likelihood or impact of the risk.

**Topic:** 5.2 — Risk Treatment

---

## Q8. A company decides to release a product despite knowing that a minor defect exists. The business accepts the possible consequences. Which risk response is this?

A. Risk mitigation.

B. Risk transfer.

C. Risk acceptance.

D. Contingency planning.

**Correct Answer: C**

**Explanation:**

Risk acceptance means acknowledging a risk and deciding to accept its consequences rather than taking action to reduce or transfer it.

**Topic:** 5.2 — Risk Treatment

---

## Q9. A payment gateway provider may become unavailable. The organization prepares a backup payment provider to be used if the primary provider fails. What is this an example of?

A. Contingency planning.

B. Risk acceptance.

C. Defect closure.

D. Test completion.

**Correct Answer: A**

**Explanation:**

A contingency plan defines what action should be taken if a risk materializes.

**Topic:** 5.2 — Contingency Planning

---

## Q10. Which of the following is an example of a project risk rather than a product risk?

A. The application may expose customer passwords.

B. The payment calculation may produce incorrect totals.

C. The test environment may be delivered late.

D. The application may crash during peak usage.

**Correct Answer: C**

**Explanation:**

A delayed test environment can affect project schedules and testing activities, making it a project risk.

The other options describe potential product failures.

**Topic:** 5.2 — Project Risk vs Product Risk

---

## Q11. A test manager collects information about the number of test cases executed, passed and failed. Which activity is being performed?

A. Test control.

B. Test monitoring.

C. Test completion.

D. Defect resolution.

**Correct Answer: B**

**Explanation:**

Test monitoring involves gathering information about testing to assess progress and determine whether objectives and exit criteria are being achieved.

**Topic:** 5.3 — Test Monitoring

---

## Q12. Testing is behind schedule. The test manager decides to add two testers and reprioritize critical test cases. Which activity is this?

A. Test monitoring.

B. Test control.

C. Test completion.

D. Configuration management.

**Correct Answer: B**

**Explanation:**

Test control uses monitoring information to take corrective actions, such as adding resources and reprioritizing tests.

**Topic:** 5.3 — Test Control

---

## Q13. Which of the following is a product quality metric?

A. Number of test cases executed.

B. Test effort.

C. Response time.

D. Number of tasks completed.

**Correct Answer: C**

**Explanation:**

Response time is a product quality metric.

- Test cases executed: Test progress metric.
- Test effort: Project progress metric.
- Task completion: Project progress metric.

**Topic:** 5.3 — Testing Metrics

---

## Q14. A report is prepared every week to communicate test execution progress, impediments, risks and testing planned for the next week. What type of report is this?

A. Test completion report.

B. Test progress report.

C. Defect report.

D. Test summary report prepared only after release.

**Correct Answer: B**

**Explanation:**

Test progress reports are generally prepared regularly during testing and support ongoing test control.

**Topic:** 5.3 — Test Reporting

---

## Q15. At the end of an Agile iteration, the team archives testware and records lessons learned. Which activity is being performed?

A. Test monitoring.

B. Test control.

C. Test completion.

D. Test estimation.

**Correct Answer: C**

**Explanation:**

Test completion consolidates experience, testware and other relevant information at milestones such as the end of an Agile iteration.

**Topic:** 5.3 — Test Completion

---

## Q16. A test case is approved for testing and must not be changed informally. What does this approved version represent?

A. Defect report.

B. Baseline.

C. Test incident.

D. Test execution log.

**Correct Answer: B**

**Explanation:**

An approved configuration item becomes a baseline and can only be changed through a formal change control process.

**Topic:** 5.4 — Configuration Management

---

## Q17. A tester needs to reproduce a failure from a previous release. Which configuration management capability is MOST useful?

A. Deleting previous versions.

B. Reverting to a previous baseline.

C. Removing test documentation.

D. Changing the test case priority.

**Correct Answer: B**

**Explanation:**

Configuration management maintains records of previous baselines, allowing the team to restore an earlier configuration and reproduce previous test results.

**Topic:** 5.4 — Baselines and Reproducibility

---

## Q18. Which of the following BEST supports traceability between requirements, test cases and test results?

A. Unique identification and relationships between configuration items.

B. Keeping all test artifacts without identifiers.

C. Deleting previous test reports.

D. Using different names for the same test case.

**Correct Answer: A**

**Explanation:**

Configuration management ensures that items are uniquely identified and related to other configuration items so that traceability can be maintained.

**Topic:** 5.4 — Configuration Management

---

## Q19. A defect report should provide sufficient information to help developers investigate and resolve the issue. Which information is MOST useful?

A. Only the tester's name.

B. Reproduction steps, expected and actual results, environment and supporting evidence.

C. Only the defect priority.

D. Only the project release date.

**Correct Answer: B**

**Explanation:**

A defect report should contain enough information to reproduce and resolve the anomaly.

**Topic:** 5.5 — Defect Management

---

## Q20. A defect has high business impact but is scheduled for a later release because the affected feature is rarely used. Which statement is MOST appropriate?

A. High severity always means high priority.

B. Severity and priority are different concepts.

C. Priority measures technical impact only.

D. Severity and priority are interchangeable.

**Correct Answer: B**

**Explanation:**

Severity describes the degree of impact, whereas priority describes the urgency of fixing the defect.

A high-severity defect may have lower priority depending on business decisions and circumstances.

**Topic:** 5.5 — Severity vs Priority

---

## Q21. A developer fixes a defect, but the tester discovers that the same problem still occurs. What should happen?

A. Close the defect.

B. Reopen the defect.

C. Mark it as duplicate.

D. Mark it as deferred.

**Correct Answer: B**

**Explanation:**

If the defect still exists after the proposed fix, the tester should reopen it for further investigation.

**Topic:** 5.5 — Defect Status

---

## Q22. A tester verifies that a previously reported defect has been fixed. The tester then checks whether the code change has affected other functionalities. Which TWO testing activities are involved?

A. Confirmation testing.

B. Regression testing.

C. Test estimation.

D. Test planning.

**Correct Answers: A and B**

**Explanation:**

- Confirmation testing checks whether the original defect has been fixed.
- Regression testing checks whether the change has introduced unintended side effects.

**Topic:** 5.5 — Confirmation and Regression Testing

---

## Q23. A defect is reported, but investigation confirms that the observed behaviour is correct according to the requirements. Which status is MOST appropriate?

A. Reopened.

B. Deferred.

C. Rejected.

D. Awaiting confirmation testing.

**Correct Answer: C**

**Explanation:**

A defect report may be rejected when investigation determines that the reported behaviour is not actually a defect.

**Topic:** 5.5 — Defect Status

---

## Q24. Which of the following is NOT a typical objective of defect reports?

A. Supporting defect resolution.

B. Tracking work product quality.

C. Providing ideas for process improvement.

D. Guaranteeing that the software contains no defects.

**Correct Answer: D**

**Explanation:**

Defect reports support resolution, quality tracking and process improvement. They cannot guarantee defect-free software.

**Topic:** 5.5 — Defect Report Objectives

---

# Section B — Answer Key

| Question | Answer | Topic |
|---|---|---|
| 1 | C | 5.1 — Planning |
| 2 | B | 5.1 — Exit Criteria |
| 3 | B | 5.1 — Estimation |
| 4 | C | 5.1 — Risk-Based Prioritization |
| 5 | B | 5.2 — Product Risk |
| 6 | A, C | 5.2 — Risk Analysis |
| 7 | B | 5.2 — Risk Mitigation |
| 8 | C | 5.2 — Risk Acceptance |
| 9 | A | 5.2 — Contingency Planning |
| 10 | C | 5.2 — Project Risk |
| 11 | B | 5.3 — Monitoring |
| 12 | B | 5.3 — Control |
| 13 | C | 5.3 — Metrics |
| 14 | B | 5.3 — Progress Reporting |
| 15 | C | 5.3 — Completion |
| 16 | B | 5.4 — Baseline |
| 17 | B | 5.4 — Reproducibility |
| 18 | A | 5.4 — Traceability |
| 19 | B | 5.5 — Defect Reporting |
| 20 | B | 5.5 — Severity and Priority |
| 21 | B | 5.5 — Defect Status |
| 22 | A, B | 5.5 — Confirmation and Regression |
| 23 | C | 5.5 — Defect Status |
| 24 | D | 5.5 — Defect Report Objectives |

---

# Chapter 5 — High-Value Revision Table

| Topic | Key Concept | Exam Keyword |
|---|---|---|
| 5.1 Test Planning | Planning testing activities and resources | Scope, estimates, entry and exit criteria |
| 5.1 Iteration Planning | Testers contribute quality and risk perspectives | User stories, acceptance criteria |
| 5.2 Risk Management | Identify, analyze and treat risks | Likelihood, impact |
| 5.2 Risk Mitigation | Reduce likelihood or impact | Preventive testing |
| 5.2 Risk Acceptance | Accept the consequences | No additional risk reduction |
| 5.2 Contingency | Prepare a fallback response | If risk occurs |
| 5.2 Risk Transfer | Transfer responsibility or consequences | Insurance, contracts |
| 5.3 Monitoring | Gather testing information | Measure progress |
| 5.3 Control | Take corrective actions | Reprioritize, add resources |
| 5.3 Completion | Consolidate experience and testware | Archive, lessons learned |
| 5.3 Progress Report | Communicate ongoing testing status | Regular reporting |
| 5.3 Completion Report | Summarize a completed testing stage | Final results, lessons learned |
| 5.4 Configuration Management | Identify, control and track work products | Configuration items |
| 5.4 Baseline | Approved reference version | Formal change control |
| 5.4 Traceability | Maintain relationships between items | Unique identification |
| 5.5 Defect Management | Record, track and manage defects | Defect report |
| 5.5 Severity | Degree of impact | How serious? |
| 5.5 Priority | Urgency to fix | How soon? |
| 5.5 Confirmation Testing | Verify the original fix | Is it fixed? |
| 5.5 Regression Testing | Detect unintended side effects | Did anything else break? |

---

# Chapter 5 — Final Self-Assessment Checklist

- [ ] I understand how testers contribute to iteration and release planning.
- [ ] I can distinguish entry criteria from exit criteria.
- [ ] I understand test estimation and prioritization.
- [ ] I can differentiate project risks from product risks.
- [ ] I understand risk likelihood and impact.
- [ ] I can distinguish mitigation, acceptance, transfer and contingency planning.
- [ ] I can differentiate test monitoring and test control.
- [ ] I can classify the different testing metrics.
- [ ] I can distinguish test progress reports from test completion reports.
- [ ] I understand configuration items and baselines.
- [ ] I understand formal change control and version tracking.
- [ ] I understand traceability and reproducibility.
- [ ] I can identify the objectives and fields of a defect report.
- [ ] I can differentiate severity from priority.
- [ ] I understand defect statuses.
- [ ] I can differentiate confirmation testing from regression testing.

**Suggested practice target:**
- Section A: 3/3
- Section B: 20/24 or higher

**Important:** Review every incorrect answer by topic rather than memorizing the answer key. The exam tests your ability to apply these concepts to scenarios.