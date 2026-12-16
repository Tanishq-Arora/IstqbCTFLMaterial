# ISTQB CTFL v4.0.1 — Chapter 5.4
# Configuration Management

## 1. Learning Objectives

After completing this section, you should be able to:

- Understand configuration management in software testing.
- Identify configuration items.
- Understand baselines and version control.
- Explain the relationship between configuration management and testing.
- Understand traceability between configuration items.
- Explain how configuration management supports test environments and testware.
- Understand the role of configuration management in CI/CD and DevOps.

---

# 2. What is Configuration Management?

## Definition

Configuration Management (CM) provides a discipline for identifying, controlling and tracking work products.

In software testing, these work products may include:

- Test plans.
- Test strategies.
- Test conditions.
- Test cases.
- Test scripts.
- Test results.
- Test logs.
- Test reports.

These work products are managed as configuration items.

### In simple terms

Configuration management ensures that the team knows:

- What items exist.
- Which version of each item is being used.
- What changes have been made.
- Which items are related.
- Which version was used for a particular testing activity.

### Example

Consider an automation framework with:

- Selenium test scripts.
- API test scripts.
- Test data.
- Application build.
- Configuration files.
- Test environment settings.

If a test fails, the team must know exactly which versions of these items were used.

Without configuration management, reproducing the failure may become difficult.

---

# 3. Configuration Items

## Definition

A configuration item is a work product or component that is identified and managed through configuration management.

Examples in testing:

| Configuration Item | Example |
|---|---|
| Test plan | System test plan |
| Test strategy | Automation strategy |
| Test condition | Validate user login |
| Test case | TC_LOGIN_001 |
| Test script | Selenium login automation |
| Test result | Execution result |
| Test log | Automation execution log |
| Test report | Regression test report |
| Test environment | QA environment configuration |
| Test data | User account test data |

### Why are configuration items important?

They help ensure:
- Identification.
- Version control.
- Change tracking.
- Traceability.
- Reproducibility.

---

# 4. Configuration Management for Complex Items

For a complex configuration item, such as a test environment, configuration management records:

1. The items it consists of.
2. Relationships between those items.
3. Their versions.

### Example: Test Environment

A test environment may contain:

- Operating system.
- Browser.
- Application build.
- Database version.
- API service version.
- Configuration files.
- Test data.

Suppose a defect occurs in an application.

To reproduce it, the team may need to know:

| Component | Version |
|---|---|
| Application | 3.2.1 |
| Browser | Chrome 140 |
| Database | PostgreSQL 16 |
| API service | 2.5 |
| Operating System | Windows 11 |

Configuration management records these components and their relationships.

This makes it easier to reproduce the same testing conditions.

---

# 5. Baseline

## Definition

A baseline is an approved version of a configuration item or a collection of configuration items that serves as a reference point.

According to the supplied material, when a configuration item is approved for testing, it becomes a baseline and can only be changed through a formal change control process.

### In simple terms

A baseline is an approved and controlled version.

Once established, it should not be changed informally.

### Example

A test team approves the following items for system testing:

- Test plan version 1.0.
- Test cases version 2.0.
- Application build 3.2.1.
- Test data version 1.5.

These approved items form the testing baseline.

If a requirement or test case must change, the change should follow the formal change control process.

### Why is a baseline important?

- Provides a stable reference.
- Prevents uncontrolled changes.
- Supports reproducibility.
- Helps maintain traceability.
- Allows comparison between versions.

---

# 6. Change Control

Once a configuration item becomes a baseline, changes should be made through a formal change control process.

### Example

A test case is approved and baselined.

Later, the business requests a change to the expected payment behaviour.

The team should not silently modify the approved test case.

Instead:

1. Raise a change request.
2. Review the proposed change.
3. Assess its impact.
4. Approve or reject the change.
5. Update the configuration item.
6. Create or update the baseline as appropriate.
7. Maintain the change history.

### Important distinction

| Baseline | Change Control |
|---|---|
| Approved reference version | Formal process for managing changes |
| Provides a stable point of reference | Controls changes to approved items |
| Supports reproducibility | Prevents uncontrolled modifications |

---

# 7. Version Control and Change Tracking

Configuration management keeps records of changed configuration items when a new baseline is created.

It also allows teams to revert to a previous baseline to reproduce earlier test results.

### Example

An automation framework has three versions:

| Version | Change |
|---|---|
| v1.0 | Initial automation scripts |
| v1.1 | Added API tests |
| v1.2 | Updated login test logic |

Suppose the test suite starts failing after version 1.2.

The team can compare versions and, where appropriate, revert to an earlier baseline to investigate the issue.

### Benefits

- Identifies what changed.
- Helps determine when a defect was introduced.
- Supports rollback.
- Helps reproduce previous test results.
- Maintains a history of configuration changes.

---

# 8. How Configuration Management Supports Testing

To properly support testing, configuration management ensures the following.

## 8.1 Unique Identification

All configuration items, including test items, are uniquely identified.

Examples:
- TC_LOGIN_001.
- TESTPLAN_2026_V1.
- BUILD_3.2.1.

## 8.2 Version Control

Configuration items are version controlled.

This ensures that the team knows which version is being used.

## 8.3 Change Tracking

Changes to configuration items are tracked.

This helps identify:
- What changed.
- When it changed.
- Which version was affected.
- Which other items may be affected.

## 8.4 Relationship Management and Traceability

Configuration items are related to other configuration items so that traceability can be maintained throughout the testing process.

Example:

Requirement → Test Condition → Test Case → Test Script → Test Result → Defect

This relationship helps the team trace a requirement through testing.

## 8.5 Unambiguous References

All identified documentation and software items are referenced unambiguously in test documentation.

Example:

Instead of writing:

"Execute the latest login test."

Use:

"Execute TC_LOGIN_001, version 2.0, against application build 3.2.1."

This removes ambiguity.

---

# 9. Configuration Management and Reproducibility

One of the most important benefits of configuration management is reproducibility.

### Scenario

A tester reports that a payment API failed yesterday.

Today, the same test passes.

Possible reasons:
- API version changed.
- Application build changed.
- Test data changed.
- Environment configuration changed.
- Database version changed.

With configuration management, the team can identify the exact configuration used during the original test execution.

It may also revert to a previous baseline to reproduce previous test results.

**Exam takeaway:** Configuration management supports reproducibility by recording configuration items, versions and relationships.

---

# 10. Configuration Management in CI/CD and DevOps

The supplied material highlights that:

- Continuous Integration (CI).
- Continuous Delivery (CD).
- Continuous Deployment.
- Associated testing.

are typically implemented as part of an automated DevOps pipeline.

Automated configuration management is normally included in such pipelines.

### Practical Example: GitLab CI/CD

A pipeline may use:

- Git repository for source code and test scripts.
- Versioned application artifacts.
- Docker images.
- Environment configuration files.
- Automated deployment scripts.
- Test execution reports.

Each pipeline execution should identify the relevant versions of the items used.

This helps reproduce failures and maintain consistent environments.

### Example

A GitLab pipeline executes automation against:

- Application build: 5.1.0.
- Docker image: qa-runner:2.3.
- Test scripts: commit abc123.
- Environment: QA.

If the pipeline fails, the team can use these details to investigate the exact configuration.

---

# 11. Configuration Management vs Version Control

These concepts are related but not identical.

| Configuration Management | Version Control |
|---|---|
| Broader discipline for identifying, controlling and tracking configuration items | Manages versions and changes to files or other items |
| Includes identification, relationships, baselines and change control | Focuses on version history and collaboration |
| Covers test plans, test cases, environments, test results and software items | Commonly used for source code, scripts and configuration files |
| Supports traceability and reproducibility | Supports tracking and retrieving previous versions |

**Remember:** Version control is an important part of configuration management, but configuration management covers more than version control.

---

# 12. Practical SDET Example

Consider a Selenium and Rest Assured automation framework integrated with GitLab CI/CD.

Configuration items include:

| Item | Example |
|---|---|
| Test framework | Selenium + TestNG |
| API framework | Rest Assured |
| Test scripts | Git repository |
| Application build | 5.1.0 |
| Test data | Versioned test data set |
| Docker image | qa-runner:2.3 |
| Test environment | QA |
| Test report | Execution report |

### Scenario

A regression suite starts failing after a new deployment.

Configuration management helps the team identify:

1. Which application build was tested.
2. Which test script version was used.
3. Which test data was involved.
4. Which environment configuration was active.
5. What changed between the previous and current baseline.

This helps reproduce and investigate the failure.

---

# 13. Common ISTQB Exam Traps

1. Configuration management identifies, controls and tracks work products.
2. Test plans, test cases, test scripts, test results, logs and reports can be configuration items.
3. An approved configuration item becomes a baseline.
4. A baseline can only be changed through formal change control.
5. Configuration management records changed items when a new baseline is created.
6. Previous baselines can be restored to reproduce previous test results.
7. Configuration items should be uniquely identified.
8. Configuration items should be version controlled and tracked for changes.
9. Relationships between configuration items support traceability.
10. Test documentation should refer to software and documentation items unambiguously.
11. Automated configuration management is normally included in DevOps pipelines.
12. Configuration management is broader than version control.

---

# 14. Section B — Additional Practice Questions

*Original ISTQB-style practice questions. These are not official ISTQB examination questions.*

## Q1. What is the primary purpose of configuration management in testing?

A. To execute all test cases automatically.
B. To identify, control and track work products.
C. To eliminate the need for defect reporting.
D. To guarantee that the software is defect-free.

**Correct Answer: B**

**Explanation:**
Configuration management provides a discipline for identifying, controlling and tracking work products.

---

## Q2. Which of the following can be treated as a configuration item?

A. Test plan.
B. Test case.
C. Test execution log.
D. All of the above.

**Correct Answer: D**

**Explanation:**
Test plans, test cases and test logs are all examples of configuration items.

---

## Q3. A test case has been reviewed and approved for testing. What does it become?

A. Defect.
B. Baseline.
C. Test execution result.
D. Test incident.

**Correct Answer: B**

**Explanation:**
According to the supplied material, an approved configuration item becomes a baseline.

---

## Q4. A baselined test plan needs to be modified because of a requirement change. What should happen?

A. The tester should modify it without informing anyone.
B. The change should follow a formal change control process.
C. The original baseline should be deleted.
D. The test plan should no longer be version controlled.

**Correct Answer: B**

**Explanation:**
Baselined configuration items should only be changed through a formal change control process.

---

## Q5. Why does configuration management maintain records of previous baselines?

A. To increase the number of test cases.
B. To reproduce previous test results.
C. To avoid all regression testing.
D. To eliminate test documentation.

**Correct Answer: B**

**Explanation:**
A previous baseline can be restored to reproduce earlier test results.

---

## Q6. Which of the following BEST supports traceability between requirements and testing?

A. Unrelated version numbers.
B. Relationships between configuration items.
C. Deleting previous test reports.
D. Keeping all test cases in one untracked document.

**Correct Answer: B**

**Explanation:**
Relationships between configuration items allow traceability to be maintained throughout the test process.

---

## Q7. A tester reports a defect but cannot identify the application build used during testing. Which configuration management practice would have helped?

A. Unique identification and version control.
B. Increasing test execution time.
C. Removing the test environment.
D. Deleting old baselines.

**Correct Answer: A**

**Explanation:**
Unique identification and version control help establish exactly which configuration was used.

---

## Q8. Which statement about configuration management is CORRECT?

A. It only manages source code.
B. It only manages test scripts.
C. It identifies, controls and tracks relevant work products.
D. It replaces the need for test reporting.

**Correct Answer: C**

**Explanation:**
Configuration management applies to multiple work products, including test plans, test cases, scripts, results, logs and reports.

---

## Q9. A team needs to reproduce a failure that occurred two weeks ago. Which configuration management capability is MOST useful?

A. Reverting to a previous baseline.
B. Deleting previous test results.
C. Rewriting all test cases.
D. Increasing test priority.

**Correct Answer: A**

**Explanation:**
Restoring a previous baseline can help reproduce previous test results.

---

## Q10. Which of the following is NOT a typical responsibility of configuration management?

A. Identifying configuration items.
B. Tracking changes.
C. Maintaining relationships between configuration items.
D. Guaranteeing that every defect is fixed.

**Correct Answer: D**

**Explanation:**
Configuration management supports control and traceability but does not guarantee defect resolution.

---

## Q11. A test environment consists of an application build, browser version, database version and configuration files. What should configuration management record?

A. Only the application name.
B. The components, their relationships and versions.
C. Only the tester's name.
D. Only the number of test cases.

**Correct Answer: B**

**Explanation:**
For a complex configuration item, configuration management records its constituent items, their relationships and versions.

---

## Q12. Which practice helps ensure that test documentation refers to the correct version of a test case?

A. Using ambiguous names.
B. Referencing configuration items unambiguously.
C. Removing test case identifiers.
D. Avoiding version control.

**Correct Answer: B**

**Explanation:**
Unambiguous references help identify the exact software and documentation items used in testing.

---

## Q13. Which statement about configuration management in DevOps is CORRECT?

A. It is never used in automated pipelines.
B. Automated configuration management is normally included in DevOps pipelines.
C. It replaces continuous integration.
D. It eliminates the need for version control.

**Correct Answer: B**

**Explanation:**
The supplied material states that automated configuration management is normally included in DevOps pipelines.

---

## Q14. A test execution fails after an application deployment. The team compares the previous and current application builds and test script versions. Which configuration management capability is being used?

A. Change tracking.
B. Test estimation.
C. Defect prioritization.
D. Test completion.

**Correct Answer: A**

**Explanation:**
Change tracking helps identify modifications between configuration versions.

---

## Q15. Which statement BEST describes the relationship between configuration management and version control?

A. They are exactly the same.
B. Version control is broader than configuration management.
C. Version control is one part of the broader configuration management discipline.
D. Configuration management does not involve versions.

**Correct Answer: C**

**Explanation:**
Configuration management includes identification, control, tracking, relationships and baselines. Version control is one important supporting practice.

---

# 15. Answer Key

| Question | Answer | Topic |
|---|---|---|
| 1 | B | CM purpose |
| 2 | D | Configuration items |
| 3 | B | Baseline |
| 4 | B | Change control |
| 5 | B | Previous baselines |
| 6 | B | Traceability |
| 7 | A | Identification and version control |
| 8 | C | CM scope |
| 9 | A | Reproducibility |
| 10 | D | CM responsibilities |
| 11 | B | Complex configuration items |
| 12 | B | Unambiguous references |
| 13 | B | DevOps |
| 14 | A | Change tracking |
| 15 | C | CM vs version control |

---

# 16. Quick Revision Sheet

| Term | Meaning |
|---|---|
| Configuration Management | Identifying, controlling and tracking work products |
| Configuration Item | A work product managed through CM |
| Baseline | Approved reference version |
| Change Control | Formal process for managing changes to baselines |
| Version Control | Managing versions and changes |
| Traceability | Maintaining relationships between configuration items |
| Reproducibility | Ability to reproduce previous test results using the relevant configuration |

## Must Remember

- Test plans, test cases, scripts, logs and reports can be configuration items.
- Approved configuration items become baselines.
- Baselined items require formal change control.
- Previous baselines can be restored.
- Configuration items should be uniquely identified.
- Version control and change tracking are essential.
- Relationships between configuration items support traceability.
- Automated configuration management is normally included in DevOps pipelines.

---

# 17. Self-Assessment Checklist

- [ ] I understand configuration management.
- [ ] I can identify configuration items.
- [ ] I understand baselines.
- [ ] I understand formal change control.
- [ ] I can explain version control and change tracking.
- [ ] I understand how configuration management supports traceability.
- [ ] I understand how configuration management supports reproducibility.
- [ ] I can explain configuration management for complex test environments.
- [ ] I understand the role of CM in CI/CD and DevOps.
- [ ] I can distinguish configuration management from version control.

**Recommended practice target: 12/15 or higher.**