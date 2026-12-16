# ISTQB CTFL v4.0.1 — Chapter 5.3
# Test Monitoring and Control, Test Completion

## 1. Learning Objectives

After completing this section, you should be able to:

- Understand test monitoring, test control and test completion.
- Differentiate monitoring from control.
- Identify the purpose of test completion.
- Understand common test metrics.
- Understand test progress and completion reports.
- Identify appropriate ways to communicate test status.

---

# 2. Test Monitoring

## Definition

Test monitoring is concerned with gathering information about testing.

This information is used to:
- Assess test progress.
- Measure whether test exit criteria are satisfied.
- Measure whether test tasks associated with exit criteria are completed.
- Evaluate targets for coverage of product risks, requirements and acceptance criteria.

### In simple terms

Test monitoring answers:

**Where are we currently with testing?**

It involves collecting information about actual testing progress and comparing it with the planned objectives.

## Example

A project has planned the following testing activities:

| Metric | Planned |
|---|---:|
| Total test cases | 500 |
| Test execution duration | 10 days |
| Requirements coverage | 100% |
| Expected pass rate | 95% |

After six days, the actual status is:

| Metric | Actual |
|---|---:|
| Total test cases | 500 |
| Executed | 250 |
| Passed | 200 |
| Failed | 50 |
| Requirements coverage | 70% |

The test manager monitors these metrics to understand whether testing is progressing according to the plan.

### Important points

- Monitoring involves collecting information.
- It measures actual progress against planned progress.
- It helps assess whether exit criteria are being achieved.
- It provides information required for test control.

---

# 3. Test Control

## Definition

Test control uses information from test monitoring to provide control directives, guidance and necessary corrective actions.

Its purpose is to achieve effective and efficient testing.

### In simple terms

Test control answers:

**What should we do to improve testing or bring it back on track?**

Monitoring identifies deviations; control determines and implements appropriate actions.

## Examples of Test Control Directives

### 1. Reprioritizing tests

An identified risk becomes an issue.

Action:
- Prioritize tests covering the affected high-risk functionality.
- Delay lower-risk tests if necessary.

### 2. Re-evaluating entry and exit criteria

A test item undergoes significant rework.

Action:
- Reassess whether it satisfies the entry criteria.
- Reassess whether the previous exit criteria remain appropriate.

### 3. Adjusting the test schedule

The test environment is delivered late.

Action:
- Modify the testing schedule.
- Reorganize test execution.
- Adjust dependent activities.

### 4. Adding new resources

The testing team cannot complete planned activities within the available time.

Action:
- Add testers.
- Allocate additional technical resources.
- Arrange specialist support.

## Practical Example

A project planned to execute 500 test cases in 10 days.

After six days, only 250 test cases have been executed.

**Monitoring:**
Identifies that testing is behind schedule.

**Control:**
The test manager may:
- Add two testers.
- Prioritize critical test cases.
- Automate repetitive test cases.
- Adjust the test schedule.

---

# 4. Test Monitoring vs Test Control

| Test Monitoring | Test Control |
|---|---|
| Collects information about testing | Uses monitoring information to take action |
| Assesses actual progress | Directs corrective actions |
| Identifies deviations | Responds to deviations |
| Measures progress against the plan | Adjusts activities to achieve objectives |
| Answers: Where are we? | Answers: What should we do? |

**ISTQB Exam Trap:**

If a question mentions collecting test execution data, measuring progress or checking exit criteria, think of **Test Monitoring**.

If it mentions reprioritizing tests, adding resources, changing schedules or taking corrective action, think of **Test Control**.

---

# 5. Test Completion

## Definition

Test completion collects data from completed test activities to consolidate experience, testware and any other relevant information.

Test completion activities occur at important project milestones.

## When Does Test Completion Occur?

Test completion may occur when:

1. A test level is completed.
2. An Agile iteration is finished.
3. A test project is completed or cancelled.
4. A software system is released.
5. A maintenance release is completed.

## Purpose of Test Completion

- Consolidate testing experience.
- Collect and preserve testware.
- Record relevant information.
- Identify lessons learned.
- Provide information for future testing.
- Ensure relevant test results and artifacts are available.

## Example

After completing system testing of an e-commerce application, the testing team:

- Archives test cases.
- Stores test execution results.
- Records unresolved defects.
- Prepares a test completion report.
- Documents lessons learned.
- Identifies improvements for the next release.

This is test completion.

---

# 6. Monitoring vs Control vs Completion

| Activity | Main Purpose | Example |
|---|---|---|
| Monitoring | Gather and assess information | Track test cases executed |
| Control | Take corrective action | Add testers because testing is behind schedule |
| Completion | Consolidate results and experience | Archive testware and document lessons learned |

**Remember:**
- Monitoring = Measure.
- Control = Act.
- Completion = Consolidate.

---

# 7. Metrics Used in Testing

## Definition

Test metrics are gathered to show:

- Progress against planned schedule and budget.
- Current quality of the test object.
- Effectiveness of test activities.
- Achievement of testing objectives or iteration goals.

Test monitoring gathers different metrics to support test control and test completion.

## Categories of Common Test Metrics

### 7.1 Project Progress Metrics

These measure overall project progress.

Examples:
- Task completion.
- Resource usage.
- Test effort.

Practical example:

The project planned 100 testing tasks, of which 70 are completed.

Task completion = 70%.

### 7.2 Test Progress Metrics

These measure the progress of testing activities.

Examples:
- Test case implementation progress.
- Test environment preparation progress.
- Number of test cases executed.
- Number of test cases not executed.
- Passed test cases.
- Failed test cases.
- Test execution time.

Practical example:

| Metric | Value |
|---|---:|
| Total test cases | 200 |
| Executed | 150 |
| Passed | 120 |
| Failed | 30 |
| Not executed | 50 |

Test execution progress:

150 / 200 × 100 = 75%.

### 7.3 Product Quality Metrics

These measure the quality characteristics of the product.

Examples:
- Availability.
- Response time.
- Mean Time to Failure (MTTF).

Practical example:

An application has an average response time of 2 seconds.

Response time is a product quality metric.

### 7.4 Defect Metrics

These measure defects identified and managed during testing.

Examples:
- Number of defects found.
- Number of defects fixed.
- Defect priorities.
- Defect density.
- Defect Detection Percentage (DDP).

Practical example:

A module contains 20 reported defects, of which 15 have been fixed.

Defect metrics help stakeholders understand the defect situation.

### 7.5 Risk Metrics

These measure risks associated with the product or testing.

Example:
- Residual risk level.

Residual risk is the risk remaining after risk treatment or mitigation activities.

### 7.6 Coverage Metrics

These measure the extent to which testing has covered specified items.

Examples:
- Requirements coverage.
- Code coverage.

Practical example:

If 90 out of 100 requirements have been tested:

Requirements coverage = 90%.

### 7.7 Cost Metrics

These measure the costs associated with testing and quality.

Examples:
- Cost of testing.
- Organizational cost of quality.

---

# 8. Quick Metric Classification

| Metric | Category |
|---|---|
| Task completion | Project progress |
| Resource usage | Project progress |
| Test effort | Project progress |
| Test cases executed | Test progress |
| Test cases passed/failed | Test progress |
| Test environment preparation | Test progress |
| Response time | Product quality |
| Availability | Product quality |
| Mean Time to Failure | Product quality |
| Number of defects found/fixed | Defect |
| Defect density | Defect |
| Defect Detection Percentage | Defect |
| Residual risk level | Risk |
| Requirements coverage | Coverage |
| Code coverage | Coverage |
| Cost of testing | Cost |

**Exam Trap:** Response time is a product quality metric, not a test progress metric.

---

# 9. Test Reporting

## Definition

Test reporting summarizes and communicates test information during and after testing.

There are two important types of reports:

1. Test progress report.
2. Test completion report.

## 9.1 Test Progress Report

A test progress report communicates the current status of testing.

It supports ongoing test control and provides sufficient information to make changes to:
- Test schedule.
- Resources.
- Test plan.

Such changes may be needed because of deviations from the plan or changed circumstances.

### Frequency

Test progress reports are usually generated regularly.

Examples:
- Daily.
- Weekly.
- At the end of a sprint.
- At agreed project milestones.

### Typical Contents of a Test Progress Report

1. Test period.
2. Test progress, such as ahead of or behind schedule.
3. Notable deviations from the plan.
4. Impediments to testing and their workarounds.
5. Test metrics.
6. New and changed risks during the testing period.
7. Testing planned for the next period.

### Example

A weekly testing report may contain:

| Item | Status |
|---|---|
| Reporting period | Week 2 |
| Planned execution | 300 test cases |
| Actual execution | 250 test cases |
| Deviation | 50 test cases behind |
| Impediment | Test environment instability |
| Workaround | Use an alternate environment |
| New risk | Delayed API deployment |
| Next period | Complete remaining critical test cases |

---

## 9.2 Test Completion Report

A test completion report is prepared during test completion.

It is generally prepared when:
- A test project is complete.
- A test level is complete.
- A test type is complete.

Ideally, the associated exit criteria have been met.

The report uses test progress reports and other relevant data.

### Typical Contents of a Test Completion Report

1. Test summary.
2. Testing and product quality evaluation against the original test plan.
3. Deviations from the test plan.
4. Testing impediments and workarounds.
5. Test metrics based on test progress reports.
6. Unmitigated risks.
7. Defects not fixed.
8. Lessons learned relevant to testing.

### Example

After completing system testing:

- 450 test cases were executed.
- 420 passed.
- 30 failed.
- 5 critical defects remain open.
- Requirements coverage reached 98%.
- Testing was completed two days later than planned.

The completion report consolidates this information and documents the final testing outcome.

---

# 10. Test Progress Report vs Test Completion Report

| Test Progress Report | Test Completion Report |
|---|---|
| Prepared during testing | Prepared during test completion |
| Communicates ongoing progress | Summarizes a completed testing stage |
| Usually generated regularly | Usually generated at a milestone |
| Supports ongoing test control | Provides information for subsequent testing |
| Includes current impediments and workarounds | Includes lessons learned and unresolved risks |
| Includes testing planned for the next period | Includes final testing and quality evaluation |

**Exam Trap:**

- Daily or weekly status = Test progress report.
- Final summary of a completed test level = Test completion report.

---

# 11. Audience for Test Reports

Different audiences require different information.

The audience influences:
- Report content.
- Level of detail.
- Formality.
- Frequency of reporting.

For example:

| Audience | Information of Interest |
|---|---|
| Test manager | Progress, resources, schedule, risks and defects |
| Developers | Defect details, reproduction steps and technical evidence |
| Project manager | Schedule, budget, progress and project risks |
| Product owner | Product quality, business risks and release readiness |
| Senior management | Overall quality, major risks and business impact |

Reporting on progress within the same team may be frequent and informal.

Reporting on a completed project may follow a defined template and occur once.

---

# 12. Communicating the Status of Testing

The best means of communicating test status depends on:

- Test management concerns.
- Organizational test strategies.
- Regulatory standards.
- Team structure.
- Stakeholder requirements.

## Common Communication Methods

### 1. Verbal Communication

Communication with team members and stakeholders.

Examples:
- Daily stand-ups.
- Meetings.
- Sprint reviews.

### 2. Dashboards

Examples:
- CI/CD dashboards.
- Task boards.
- Burn-down charts.

### 3. Electronic Communication

Examples:
- Email.
- Chat applications.
- Collaboration platforms.

### 4. Online Documentation

Examples:
- Shared test reports.
- Project documentation.
- Knowledge bases.

### 5. Formal Test Reports

Structured documents containing testing status, results, metrics and risks.

## Selecting the Communication Method

One or more methods may be used.

More formal communication may be appropriate for distributed teams where direct face-to-face communication is difficult because of geographical distance or time differences.

Different stakeholders are interested in different information, so communication should be tailored accordingly.

---

# 13. Practical SDET Example

Consider an automation project using Selenium, Rest Assured and GitLab CI/CD.

### Test Monitoring

The team tracks:
- Number of automated tests executed.
- Passed and failed tests.
- API coverage.
- UI test execution time.
- Pipeline failures.

### Test Control

The team:
- Prioritizes critical payment tests.
- Investigates flaky automation tests.
- Adds parallel execution.
- Adjusts the execution schedule.

### Test Completion

At the end of the release:
- Test execution reports are archived.
- Automation results are consolidated.
- Open defects are documented.
- Lessons learned are recorded.

### Metrics

| Metric | Category |
|---|---|
| Number of pipeline tasks completed | Project progress |
| Automated tests executed | Test progress |
| API response time | Product quality |
| Defects identified | Defect |
| Residual payment risk | Risk |
| API requirements covered | Coverage |
| Automation infrastructure cost | Cost |

---

# 14. ISTQB Exam Traps

1. Monitoring collects information; control takes corrective action.
2. Test completion consolidates experience, testware and relevant information.
3. Test completion can occur at the end of an Agile iteration, test level, project or release.
4. Test metrics support monitoring, control and completion.
5. Response time and availability are product quality metrics.
6. Requirements coverage and code coverage are coverage metrics.
7. Residual risk level is a risk metric.
8. Number of test cases executed is a test progress metric.
9. Test progress reports are generated regularly during testing.
10. Test completion reports summarize a completed testing stage.
11. Test progress reports include impediments, workarounds and next-period plans.
12. Test completion reports include lessons learned and unmitigated risks.
13. Different audiences require different reporting content and levels of formality.
14. More than one communication method can be used to communicate testing status.

---

# 15. Section B — Additional Practice Questions

*Original ISTQB-style practice questions. These are not official ISTQB examination questions.*

## Q1. Which activity is MOST closely associated with test monitoring?

A. Adding more testers to the project.
B. Gathering information about test execution progress.
C. Changing the test schedule.
D. Reprioritizing test cases.

**Correct Answer: B**

**Explanation:**
Monitoring gathers information about testing. Adding resources, changing schedules and reprioritizing tests are examples of test control.

**Topic:** Test Monitoring.

---

## Q2. The test manager observes that testing is behind schedule and decides to add two testers. Which activity is this?

A. Test monitoring.
B. Test control.
C. Test completion.
D. Test reporting.

**Correct Answer: B**

**Explanation:**
Adding resources is a corrective action based on monitoring information. It is test control.

**Topic:** Test Control.

---

## Q3. Which of the following is an example of test completion?

A. Measuring the number of test cases executed.
B. Reprioritizing test cases.
C. Archiving testware and documenting lessons learned after a test level.
D. Adding additional testers.

**Correct Answer: C**

**Explanation:**
Test completion consolidates experience, testware and other relevant information.

**Topic:** Test Completion.

---

## Q4. Which metric is classified as a product quality metric?

A. Number of test cases executed.
B. Test effort.
C. Response time.
D. Number of tasks completed.

**Correct Answer: C**

**Explanation:**
Response time is a product quality metric. Test cases executed are test progress metrics, test effort is a project progress metric, and task completion is a project progress metric.

**Topic:** Testing Metrics.

---

## Q5. A test manager records the number of defects found, defects fixed and defect density. Which metric category is being used?

A. Cost metrics.
B. Defect metrics.
C. Risk metrics.
D. Coverage metrics.

**Correct Answer: B**

**Explanation:**
The number of defects found/fixed and defect density are defect metrics.

**Topic:** Defect Metrics.

---

## Q6. Which of the following is a risk metric?

A. Residual risk level.
B. Response time.
C. Requirements coverage.
D. Test execution time.

**Correct Answer: A**

**Explanation:**
Residual risk level measures the risk remaining after risk treatment or mitigation.

**Topic:** Risk Metrics.

---

## Q7. A team measures how many requirements have been tested. Which metric category does this represent?

A. Cost.
B. Defect.
C. Coverage.
D. Project progress.

**Correct Answer: C**

**Explanation:**
Requirements coverage is a coverage metric.

**Topic:** Coverage Metrics.

---

## Q8. Which of the following is typically included in a test progress report?

A. Lessons learned from the completed project only.
B. Testing planned for the next period.
C. Final product quality evaluation only.
D. Archived testware only.

**Correct Answer: B**

**Explanation:**
A test progress report includes the current progress, impediments, metrics, risks and testing planned for the next period.

**Topic:** Test Progress Reporting.

---

## Q9. A test level has been completed. The team prepares a report containing the test summary, deviations, unresolved defects, unmitigated risks and lessons learned. What type of report is this?

A. Test progress report.
B. Test completion report.
C. Defect report.
D. Test execution log.

**Correct Answer: B**

**Explanation:**
These are typical contents of a test completion report.

**Topic:** Test Completion Reporting.

---

## Q10. Which statement about test reporting is CORRECT?

A. Test progress reports are prepared only after the project is completed.
B. Test completion reports are generated daily.
C. Test progress reports support ongoing test control.
D. Test completion reports never include unresolved defects.

**Correct Answer: C**

**Explanation:**
Test progress reports provide information that supports ongoing control of testing.

**Topic:** Test Reporting.

---

## Q11. A globally distributed testing team cannot communicate face-to-face regularly because of time-zone differences. Which approach may be appropriate?

A. Avoid communicating test status.
B. Use formal reports and electronic communication.
C. Communicate only through informal verbal discussions.
D. Stop sharing test metrics.

**Correct Answer: B**

**Explanation:**
Formal communication may be more appropriate for distributed teams where direct face-to-face communication is not always possible.

**Topic:** Communicating Test Status.

---

## Q12. Which of the following BEST describes the relationship between test monitoring and test control?

A. Monitoring takes corrective actions, while control gathers information.
B. Monitoring gathers information, while control uses it to direct actions.
C. Both activities are concerned only with test completion.
D. Monitoring and control are interchangeable terms.

**Correct Answer: B**

**Explanation:**
Monitoring gathers information; control uses that information to provide guidance and corrective actions.

**Topic:** Monitoring vs Control.

---

## Q13. At the end of an Agile iteration, the team archives testware and records lessons learned. Which activity is being performed?

A. Test monitoring.
B. Test control.
C. Test completion.
D. Test estimation.

**Correct Answer: C**

**Explanation:**
Test completion occurs at milestones such as the end of an Agile iteration.

**Topic:** Test Completion.

---

## Q14. Which information is MOST likely to appear in a test progress report?

A. Test period and deviations from the plan.
B. Only final product acceptance.
C. Only lessons learned.
D. Only archived test scripts.

**Correct Answer: A**

**Explanation:**
Test progress reports include the reporting period, progress, deviations, impediments, metrics, risks and next-period plans.

**Topic:** Test Progress Reporting.

---

## Q15. Which of the following is NOT a typical test completion report item?

A. Test summary.
B. Unmitigated risks.
C. Lessons learned.
D. Testing planned for the next reporting period.

**Correct Answer: D**

**Explanation:**
Testing planned for the next period is a typical test progress report item. A completion report focuses on the completed stage and its outcomes.

**Topic:** Test Completion Reporting.

---

## Q16. A team tracks the percentage of test cases that have been implemented but not yet executed. Which metric is this?

A. Test progress metric.
B. Product quality metric.
C. Cost metric.
D. Risk metric.

**Correct Answer: A**

**Explanation:**
Test case implementation progress is explicitly an example of a test progress metric.

**Topic:** Test Progress Metrics.

---

## Q17. A test manager identifies that a critical risk has become an issue and changes the order of test execution. Which activity is this?

A. Test monitoring.
B. Test control.
C. Test completion.
D. Test reporting.

**Correct Answer: B**

**Explanation:**
Reprioritizing tests when an identified risk becomes an issue is an example of test control.

**Topic:** Test Control.

---

## Q18. Different stakeholders require different information in test reports. What should the test team do?

A. Send exactly the same report to everyone.
B. Stop reporting to stakeholders.
C. Tailor communication according to stakeholder information needs.
D. Communicate only through dashboards.

**Correct Answer: C**

**Explanation:**
Different stakeholders have different information requirements. Reporting should be tailored accordingly.

**Topic:** Test Reporting.

---

## Q19. Which metric would MOST directly indicate the effectiveness of testing in terms of product defects identified?

A. Number and priorities of defects found.
B. Number of project meetings.
C. Number of developers in the project.
D. Number of test environments available.

**Correct Answer: A**

**Explanation:**
Defect metrics provide information about defects found, fixed and their priorities.

**Topic:** Defect Metrics.

---

## Q20. A test manager compares actual test execution progress against the planned execution schedule. Which activity is being performed?

A. Test monitoring.
B. Test completion.
C. Test control.
D. Defect resolution.

**Correct Answer: A**

**Explanation:**
Comparing actual testing progress against planned progress is test monitoring.

**Topic:** Test Monitoring.

---

# 16. Answer Key

| Question | Answer | Topic |
|---|---|---|
| 1 | B | Monitoring |
| 2 | B | Control |
| 3 | C | Completion |
| 4 | C | Product quality metrics |
| 5 | B | Defect metrics |
| 6 | A | Risk metrics |
| 7 | C | Coverage metrics |
| 8 | B | Progress report |
| 9 | B | Completion report |
| 10 | C | Reporting |
| 11 | B | Communication |
| 12 | B | Monitoring vs control |
| 13 | C | Completion |
| 14 | A | Progress report |
| 15 | D | Completion report |
| 16 | A | Test progress metrics |
| 17 | B | Control |
| 18 | C | Stakeholder communication |
| 19 | A | Defect metrics |
| 20 | A | Monitoring |

---

# 17. Quick Revision Sheet

| Concept | Remember |
|---|---|
| Test monitoring | Collect and assess testing information |
| Test control | Take corrective actions |
| Test completion | Consolidate experience and testware |
| Project progress metrics | Task completion, resource usage, test effort |
| Test progress metrics | Test cases executed, passed, failed, execution time |
| Product quality metrics | Availability, response time, MTTF |
| Defect metrics | Defects found/fixed, defect density, DDP |
| Risk metrics | Residual risk level |
| Coverage metrics | Requirements coverage, code coverage |
| Cost metrics | Cost of testing, organizational cost of quality |
| Test progress report | Regular status reporting during testing |
| Test completion report | Summary of a completed testing stage |
| Progress report | Includes next-period testing plans |
| Completion report | Includes lessons learned and unmitigated risks |

---

# 18. Self-Assessment Checklist

- [ ] I can explain test monitoring.
- [ ] I can explain test control.
- [ ] I can differentiate monitoring and control.
- [ ] I understand when test completion occurs.
- [ ] I can identify all seven categories of test metrics.
- [ ] I can classify metrics into the correct categories.
- [ ] I understand the purpose of test progress reports.
- [ ] I understand the purpose of test completion reports.
- [ ] I can distinguish progress reports from completion reports.
- [ ] I know the typical contents of both reports.
- [ ] I understand why reporting should be tailored to the audience.
- [ ] I can identify appropriate methods of communicating test status.

**Recommended practice target: 16/20 or higher.**