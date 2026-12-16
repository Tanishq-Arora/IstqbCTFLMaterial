# ISTQB CTFL v4.0.1 – Chapter 5, Module 1: Test Planning
---

# PART 1 – CONCEPTUAL NOTES

## 1. Purpose and Context of a Test Plan

### 1.1 What is a Test Plan?

A **test plan** describes the objectives, resources and processes for a test project.

It documents how the testing objectives will be achieved, including the required activities, responsibilities, resources and schedule.

### 1.2 Purpose of a Test Plan

A test plan serves several purposes:

1. **Documents the means and schedule**
    - Defines how test objectives will be achieved.
    - Identifies the activities and their timelines.

2. **Ensures testing meets established criteria**
    - Helps ensure that planned test activities satisfy the agreed requirements and quality expectations.

3. **Communication with stakeholders**
    - Acts as a communication mechanism between testers, developers, project managers and other stakeholders.

4. **Alignment with organizational policies**
    - Demonstrates how testing will adhere to the existing test policy and test strategy.
    - Explains any deviations from the organizational test policy or strategy.

### 1.3 Why is Test Planning Important?

Test planning guides testers' thinking and forces them to consider future challenges related to:

- Risks
- Schedules
- People
- Tools
- Costs
- Effort
- Test environments
- Test data

Preparing a test plan helps the team think through the effort required to achieve the test project objectives.

**Example:**

For an e-commerce application, test planning should consider:

- How many testers are required?
- Which browsers and devices must be tested?
- Which test environments are needed?
- What is the testing schedule?
- What are the major product and project risks?
- Which test activities can be automated?
- What are the entry and exit criteria?

### 1.4 Typical Contents of a Test Plan

| Component | Description | Example |
|---|---|---|
| Context of testing | Scope, objectives, constraints and test basis | Testing payment and checkout |
| Assumptions and constraints | Conditions and limitations affecting testing | Test environment available by Monday |
| Stakeholders | Roles, responsibilities and training needs | QA lead, developer, product owner |
| Communication | Communication methods and frequency | Daily stand-up, weekly status report |
| Risk register | Product risks and project risks | Payment failure, environment delay |
| Test approach | Test levels, types, techniques and deliverables | API, UI, regression testing |
| Entry and exit criteria | Conditions for starting and completing activities | Smoke tests passed |
| Metrics | Measurements to be collected | Test execution progress, defect count |
| Test data requirements | Data needed to execute tests | Valid and invalid customer accounts |
| Test environment requirements | Hardware, software and configuration | Staging environment, supported browsers |
| Budget and schedule | Financial and time allocation | Tester effort and release milestones |

**Important exam point:** A test plan is not limited to test cases. It also covers the broader management of testing, including resources, risks, communication, budget and schedule.

---

# 2. Tester's Contribution to Iteration and Release Planning

In iterative SDLCs, two kinds of planning typically occur:

1. Release planning
2. Iteration planning

## 2.1 Release Planning

Release planning looks ahead to the release of a product.

It:

- Defines and redefines the product backlog.
- May involve breaking larger user stories into smaller user stories.
- Provides the basis for the test approach and test plan across iterations.

### Tester's Contribution to Release Planning

Testers participate in:

1. Writing testable user stories.
2. Defining acceptance criteria.
3. Participating in project and quality risk analysis.
4. Estimating test effort associated with user stories.
5. Determining the test approach.
6. Planning testing for the release.

**Example:**

An e-commerce product has a release planned in three months.

The tester contributes by:
- Reviewing user stories for testability.
- Identifying payment and security risks.
- Estimating the testing effort.
- Identifying required test environments.
- Planning regression testing for the release.

## 2.2 Iteration Planning

Iteration planning looks ahead to the end of a single iteration.

It is concerned with the **iteration backlog**.

### Tester's Contribution to Iteration Planning

Testers participate in:

1. Detailed risk analysis of user stories.
2. Determining the testability of user stories.
3. Breaking user stories into tasks, particularly testing tasks.
4. Estimating test effort for all testing tasks.
5. Identifying and refining functional and non-functional aspects of the test object.

**Example:**

A two-week sprint includes a password-reset feature.

During iteration planning, testers:
- Review the story and acceptance criteria.
- Identify risks such as expired links and unauthorized access.
- Break testing into API, UI, negative and security-related tasks.
- Estimate the effort required.
- Identify test data and environment needs.

## 2.3 Release Planning vs Iteration Planning

| Basis | Release Planning | Iteration Planning |
|---|---|---|
| Focus | Entire product release | Single iteration |
| Planning horizon | Longer-term | Short-term |
| Backlog | Product backlog | Iteration backlog |
| Main objective | Plan what should be delivered in the release | Plan what should be completed in the iteration |
| Tester involvement | Testable user stories, acceptance criteria, risk analysis, effort estimation, test approach | Detailed risk analysis, testability, task breakdown, testing effort estimation |
| Output | Release-level plan and test approach | Iteration-level tasks and plan |

**Exam trap:**

- Release planning = product release and product backlog.
- Iteration planning = single iteration and iteration backlog.

---

# 3. Entry and Exit Criteria

## 3.1 Entry Criteria

Entry criteria define the **preconditions for undertaking a given activity**.

If entry criteria are not met, the activity may become:

- More difficult.
- More time-consuming.
- More costly.
- Riskier.

### Typical Entry Criteria

1. Availability of resources:
    - People
    - Tools
    - Environments
    - Test data
    - Budget
    - Time

2. Availability of testware:
    - Test basis
    - Testable requirements
    - User stories
    - Test cases

3. Initial quality level of the test object:
    - Example: All smoke tests have passed.

**Example:**

Before beginning system testing:

- Build is deployed successfully.
- Test environment is available.
- Test data is prepared.
- Required test cases are reviewed.
- Smoke tests have passed.

These are possible entry criteria.

## 3.2 Exit Criteria

Exit criteria define what must be achieved to declare an activity completed.

Entry and exit criteria should be defined for each test level and will differ according to the test objectives.

### Typical Exit Criteria

1. Measures of thoroughness:
    - Achieved level of coverage.
    - Number of unresolved defects.
    - Defect density.
    - Number of failed test cases.

2. Completion criteria:
    - Planned tests have been executed.
    - Static testing has been performed.
    - All defects found are reported.
    - Required regression tests have been automated, where applicable.

**Example:**

System testing can be considered complete when:

- 95% of planned test cases have been executed.
- Critical test cases have passed.
- No unresolved critical defects remain.
- Required coverage has been achieved.
- Defects have been reported.

The actual thresholds must be agreed upon for the project.

## 3.3 Entry Criteria vs Exit Criteria

| Entry Criteria | Exit Criteria |
|---|---|
| Preconditions for starting an activity | Conditions for completing an activity |
| Evaluated before starting | Evaluated before declaring completion |
| Focus on readiness | Focus on completion and thoroughness |
| Environment available | Required tests executed |
| Test data prepared | Required coverage achieved |
| Build passes smoke tests | Defect thresholds satisfied |

### 3.4 Definition of Ready (DoR) and Definition of Done (DoD)

In Agile software development:

**Definition of Ready (DoR):**
- Entry criteria that a user story must fulfil before development and/or testing activities can start.
- Ensures that the story is sufficiently understood and ready to be worked on.

**Definition of Done (DoD):**
- Exit criteria that define the team's objective metrics for a releasable item.
- Establishes when the work can be considered complete.

| Definition of Ready | Definition of Done |
|---|---|
| Before work starts | Before work is considered complete |
| Similar to entry criteria | Similar to exit criteria |
| Story is ready | Story is complete |
| Acceptance criteria are clear | Acceptance criteria are satisfied |

**Exam trap:** DoR is associated with readiness to start; DoD is associated with completion.

---

# 4. Estimation Techniques

## 4.1 What is Test Effort Estimation?

Test effort estimation involves predicting the amount of test-related work needed to meet the objectives of a test project.

Important points:

- Estimates are based on assumptions.
- Estimates are always subject to estimation error.
- Estimation for small tasks is usually more accurate than estimation for large tasks.
- Large tasks can be decomposed into smaller tasks and estimated individually.

### Two Types of Estimation Techniques

1. Metrics-based estimation
2. Expert-based estimation

## 4.2 Metrics-Based Estimation

Metrics-based estimation uses measurements collected from previous projects or the current project.

The techniques shown in the supplied material are:

- Estimation based on ratios.
- Extrapolation.

### A. Estimation Based on Ratios

Historical data from previous projects within the organization is used to derive standard ratios for similar projects.

The ratios from an organization's own projects are generally the preferred source.

**Example from the supplied material:**

Previous project:

Development-to-test effort ratio = 3:2

Current project:

Development effort = 600 person-days

Therefore:

Test effort:

\[
600 \times \frac{2}{3}=400
\]

Estimated test effort = **400 person-days**.

**Interpretation:**

For every three units of development effort, two units of test effort are expected.

### B. Extrapolation

Extrapolation uses measurements collected as early as possible in the current project to estimate the effort required for the remaining work.

Once sufficient observations are available, the remaining effort can be approximated by extrapolating the data, usually through a mathematical model.

It is particularly suitable for iterative SDLCs.

**Example:**

Testing effort in the last three iterations:

| Iteration | Test effort |
|---|---:|
| Iteration 1 | 40 hours |
| Iteration 2 | 50 hours |
| Iteration 3 | 45 hours |

Average effort:

\[
\frac{40+50+45}{3}=45
\]

Estimated effort for the next iteration = **45 hours**, assuming comparable work and conditions.

## 4.3 Expert-Based Estimation

Expert-based estimation uses the experience and knowledge of experts to estimate test effort.

The techniques shown in the supplied material are:

- Wideband Delphi.
- Three-point estimation.

### A. Wideband Delphi

Wideband Delphi is an iterative, expert-based estimation technique.

Process:

1. Each expert independently estimates the effort.
2. Estimates are collected.
3. Estimates outside agreed boundaries are discussed.
4. Experts review the feedback.
5. Each expert independently provides a revised estimate.
6. The process is repeated until consensus is reached.

**Important characteristics:**

- Experts initially estimate independently.
- Estimates are discussed when significant differences occur.
- Experts revise estimates based on feedback.
- The process continues until consensus is achieved.

### Planning Poker

Planning Poker is a variant of Wideband Delphi commonly used in Agile software development.

In Planning Poker:

- Team members use numbered cards.
- Each member selects a card representing the estimated effort.
- Estimates are revealed.
- Differences are discussed.
- The team repeats estimation until a consensus is reached.

**Example:**

A team estimates a user story using cards:

- Developer A: 3
- Developer B: 5
- Tester: 8
- Developer C: 5

The team discusses why the estimates differ and performs another round of estimation.

**Exam trap:** Planning Poker is a variant of Wideband Delphi, not a metrics-based estimation technique.

### B. Three-Point Estimation

Three-point estimation uses three estimates:

- `a` = Most optimistic estimate.
- `m` = Most likely estimate.
- `b` = Most pessimistic estimate.

The final estimate is the weighted arithmetic mean.

Formula:

\[
E=\frac{a+4m+b}{6}
\]

The standard deviation is:

\[
SD=\frac{b-a}{6}
\]

**Example from the supplied material:**

Given:

- a = 6 person-hours
- m = 9 person-hours
- b = 18 person-hours

Expected estimate:

\[
E=\frac{6+(4\times9)+18}{6}
\]

\[
E=\frac{60}{6}=10
\]

Standard deviation:

\[
SD=\frac{18-6}{6}
\]

\[
SD=2
\]

Final estimate:

\[
10\pm2
\]

Therefore, the estimated effort is between **8 and 12 person-hours** under this model.

### 4.4 Metrics-Based vs Expert-Based Estimation

| Basis | Metrics-Based | Expert-Based |
|---|---|---|
| Primary input | Historical or current project measurements | Expert knowledge and experience |
| Techniques | Estimation based on ratios, extrapolation | Wideband Delphi, three-point estimation |
| Main strength | Uses measurable data | Uses experience and judgment |
| Main limitation | Historical data may not match the current project | Estimates may vary between experts |
| Example | Development-to-test ratio | Planning Poker |

### 4.5 Estimation Techniques – Quick Comparison

| Technique | Key idea | Important clue |
|---|---|---|
| Estimation based on ratios | Use historical ratios from similar projects | Previous project data |
| Extrapolation | Predict remaining effort using early/current measurements | Iterations and observed trends |
| Wideband Delphi | Independent estimates, discussion and repeated revision | Expert consensus |
| Planning Poker | Team estimates using numbered cards | Agile estimation |
| Three-point estimation | Optimistic, most likely and pessimistic estimates | Weighted average formula |

---

# 5. Test Case Prioritization

## 5.1 What is Test Case Prioritization?

Once test cases and test procedures are specified and assembled into test suites, they can be arranged in a test execution schedule.

The schedule defines the order in which test cases are executed.

The objective is to decide which tests should be executed first.

### Common Test Case Prioritization Strategies

There are three commonly used strategies in the supplied material.

### A. Risk-Based Prioritization

The order of test execution is based on the results of risk analysis.

Test cases covering the most important risks are executed first.

**Example:**

An online banking application has these test cases:

| Test case | Risk | Priority |
|---|---|---|
| Fund transfer | Critical | High |
| Login | High | High |
| Profile picture update | Low | Low |
| Theme selection | Low | Low |

The fund transfer and login tests should be executed before lower-risk features.

### B. Coverage-Based Prioritization

The order of test execution is based on coverage.

For example:

- Statement coverage.
- Other relevant coverage objectives.

Test cases achieving the highest coverage are executed first.

#### Additional Coverage Prioritization

This is a variation of coverage-based prioritization.

Process:

1. Execute the test case that achieves the highest coverage.
2. Identify the remaining uncovered elements.
3. Execute the test case that achieves the highest additional coverage.
4. Repeat until the required coverage is achieved or no further useful coverage can be obtained.

**Example:**

| Test case | Statements covered |
|---|---|
| TC1 | A, B, C, D |
| TC2 | A, B, E |
| TC3 | C, D, F |

First, TC1 may be selected because it covers four statements.

After TC1, TC3 adds F, while TC2 adds E.

The next selection should be based on additional uncovered coverage, not simply the original total coverage.

### C. Requirements-Based Prioritization

The order of test execution is based on the priorities of requirements.

Requirement priorities are defined by stakeholders.

Test cases associated with the most important requirements are executed first.

**Example:**

| Requirement | Stakeholder priority | Related test case |
|---|---|---|
| Payment processing | High | TC01 |
| Login | High | TC02 |
| Profile update | Medium | TC03 |
| Theme selection | Low | TC04 |

TC01 and TC02 should be prioritized based on the requirement priorities.

## 5.2 Test Case Dependencies

Prioritization may not work as expected when test cases or the features being tested have dependencies.

If a high-priority test case depends on a lower-priority test case, the lower-priority test case must be executed first.

Two dependency types are highlighted in the supplied material:

- Technical dependency.
- Logical dependency.

### Technical Dependency

A test case requires another test case to execute first because of a technical prerequisite.

Example:

- T1 requires T2 to run first.
- T2 prepares the required technical setup.

Therefore, T2 must execute before T1.

### Logical Dependency

A test case depends on the outcome or business state established by another test case.

Example:

- A user must create an account before testing account closure.
- Account creation logically precedes account closure.

### 5.3 Dependency Example from the Supplied Material

| TCID | Priority | Technical Dependency | Logical Dependency |
|---|---|---|---|
| T1 | High | T2 | None |
| T2 | Medium | None | None |
| T3 | High | None | T2 |
| T4 | Low | None | None |

#### Execution Order 1 – Considering Priority Only

Possible execution order:

- T1, T3, T2, T4
- T3, T1, T2, T4

This order considers priority but ignores dependencies.

#### Execution Order 2 – Considering Priority and Technical Dependency

Possible execution order:

- T3, T2, T1, T4

T2 must execute before T1 because T1 has a technical dependency on T2.

#### Execution Order 3 – Considering Priority, Technical and Logical Dependency

Possible execution order:

- T2, T1, T3, T4
- T2, T3, T1, T4

T2 must execute before both T1 and T3.

**Important exam takeaway:**

Priority alone does not determine the final execution order. Dependencies may force a lower-priority test case to execute first.

---

# 6. Test Pyramid

## 6.1 What is the Test Pyramid?

The test pyramid is a model showing that different tests may have different levels of granularity.

It supports:

- Test automation.
- Test effort allocation.
- Selection of appropriate testing levels.
- Balancing fast, isolated tests with slower, broader tests.

The pyramid layers represent groups of tests.

The higher the layer:

- The lower the test granularity.
- The broader the test scope.
- The longer the typical execution time.

The lower the layer:

- The smaller the test scope.
- The greater the test isolation.
- The faster the execution.

## 6.2 Characteristics of Test Pyramid Layers

### Bottom Layer – Unit Tests

- Small and isolated.
- Fast execution.
- Check a small piece of functionality.
- Usually many tests are needed to achieve reasonable coverage.
- Commonly automated.

### Middle Layer – Integration / Service / Acceptance Tests

The exact naming and number of layers can vary between models.

These tests validate interactions between components or services and may verify acceptance-level behaviour.

### Top Layer – UI / End-to-End Tests

- Complex and high-level.
- Validate larger pieces of functionality.
- Generally slower than lower-layer tests.
- Usually fewer tests are required to achieve reasonable coverage.
- Can involve complete user journeys.

**Example:**

For an e-commerce application:

| Layer | Example |
|---|---|
| Unit | Calculate discount amount |
| Integration / Service | Verify order service communicates with payment service |
| UI / End-to-End | Login, add product, pay and confirm order |

## 6.3 Traditional vs Agile Test Pyramid

The supplied material illustrates two variations.

### Traditional Model

The diagram shows an inverted pyramid:

- Manual tests through UI at the top.
- Automation suites in the middle.
- Unit tests at the bottom.

It is associated in the supplied material with finding bugs.

### Agile Model

The diagram shows an upright pyramid:

- Unit tests at the bottom.
- Automated acceptance tests in the middle.
- Automated UI tests at the top.
- Exploratory testing is shown separately.

It is associated in the supplied material with preventing bugs.

**Important:** The number and naming of layers can differ across test pyramid models.

The original three-layer model commonly uses:

1. Unit tests.
2. Service tests.
3. UI tests.

Another popular model uses:

1. Unit/component tests.
2. Integration/component integration tests.
3. End-to-end tests.

Other test levels can also be used.

---

# 7. Testing Quadrants

## 7.1 What are Testing Quadrants?

The Testing Quadrants model was defined by Brian Marick.

It groups test levels with appropriate:

- Test types.
- Test activities.
- Test techniques.
- Work products.

The model supports test management by helping teams visualize which test types and test levels should be included in the SDLC.

It also helps stakeholders understand which types of testing are more relevant to particular test levels.

### Two Dimensions of Testing Quadrants

Tests can be classified using two viewpoints:

**Dimension 1 – Who or what is the test for?**

- Business-facing.
- Technology-facing.

**Dimension 2 – What is the purpose of the test?**

- Support the team (guide development).
- Critique the product (measure behaviour against expectations).

The combination produces four quadrants.

## 7.2 Quadrant Q1 – Technology-Facing, Supports the Team

Contains:

- Component testing.
- Component integration testing.

Characteristics:

- Technology-facing.
- Supports the development team.
- Focuses on technical quality.
- Should be automated.
- Included in the CI process.

**Example:**

- Unit tests for a payment calculation service.
- Integration tests between two backend components.

## 7.3 Quadrant Q2 – Business-Facing, Supports the Team

Contains:

- Functional testing.
- Examples.
- User story testing.
- User experience prototypes.
- API testing.
- Simulations.

Characteristics:

- Business-facing.
- Supports the team.
- Checks acceptance criteria.
- Can be manual or automated.

**Example:**

Testing whether a customer can successfully apply a discount coupon according to the acceptance criteria.

## 7.4 Quadrant Q3 – Business-Facing, Critiques the Product

Contains:

- Exploratory testing.
- Usability testing.
- User acceptance testing.

Characteristics:

- Business-facing.
- User-oriented.
- Evaluates the product from the user's perspective.
- Often manual.

**Example:**

A tester explores the checkout journey to identify confusing navigation or unexpected behaviour.

## 7.5 Quadrant Q4 – Technology-Facing, Critiques the Product

Contains:

- Smoke testing.
- Non-functional testing, except usability testing.

Characteristics:

- Technology-facing.
- Evaluates product characteristics.
- Often automated.

**Examples:**

- Performance testing.
- Reliability testing.
- Security testing.
- Compatibility testing.
- Smoke testing.

## 7.6 Testing Quadrants – Comparison Table

| Quadrant | Orientation | Purpose | Examples |
|---|---|---|---|
| Q1 | Technology-facing | Supports the team | Component, component integration |
| Q2 | Business-facing | Supports the team | Functional, user story, API testing |
| Q3 | Business-facing | Critiques the product | Exploratory, usability, UAT |
| Q4 | Technology-facing | Critiques the product | Smoke and non-functional testing |

### Easy Memory Technique

| Quadrant | Remember |
|---|---|
| Q1 | Technical + Support |
| Q2 | Business + Support |
| Q3 | Business + Critique |
| Q4 | Technical + Critique |

**Exam traps:**

- Q1 = Component and component integration testing.
- Q2 = Functional, user story, API and acceptance-criteria-oriented testing.
- Q3 = Exploratory, usability and user acceptance testing.
- Q4 = Smoke and non-functional testing, except usability testing.
- Usability testing belongs to Q3 in this model, not Q4.

---

# PART 2 – HIGH-VALUE COMPARISON TABLES

## 1. Release Planning vs Iteration Planning

| Release Planning | Iteration Planning |
|---|---|
| Product release focus | Single iteration focus |
| Product backlog | Iteration backlog |
| Test approach across iterations | Detailed testing tasks |
| Testable user stories | Testability of selected stories |
| Release-level risk analysis | Detailed risk analysis |
| Release test effort | Effort for testing tasks |

## 2. Entry Criteria vs Exit Criteria vs DoR vs DoD

| Term | Meaning | Timing |
|---|---|---|
| Entry criteria | Preconditions for an activity | Before starting |
| Exit criteria | Conditions to declare an activity complete | Before completion |
| Definition of Ready | Readiness conditions for a user story | Before work starts |
| Definition of Done | Completion conditions for a releasable item | Before declaring done |

## 3. Metrics-Based vs Expert-Based Estimation

| Metrics-Based | Expert-Based |
|---|---|
| Historical/current data | Experience and judgment |
| Ratios | Wideband Delphi |
| Extrapolation | Three-point estimation |
| Uses measurements | Uses expert estimates |

## 4. Test Prioritization Strategies

| Strategy | Basis | Execute first |
|---|---|---|
| Risk-based | Risk analysis | Tests covering highest risks |
| Coverage-based | Coverage achieved | Tests providing highest coverage |
| Additional coverage | Additional uncovered coverage | Test adding the most new coverage |
| Requirements-based | Stakeholder requirement priorities | Tests for highest-priority requirements |

## 5. Test Pyramid vs Testing Quadrants

| Test Pyramid | Testing Quadrants |
|---|---|
| Focuses on test granularity and automation allocation | Classifies tests by orientation and purpose |
| Helps decide the distribution of test types | Helps decide which types of testing are needed |
| Unit, integration/service, UI/E2E | Q1, Q2, Q3, Q4 |
| Supports test automation strategy | Supports Agile test management |

---

# PART 3 – FORMULAS AND NUMERICAL REVISION

## 1. Estimation Based on Ratios

Given:

- Development-to-test ratio = 3:2
- Development effort = 600 person-days

Test effort:

\[
600\times\frac{2}{3}=400
\]

**Answer: 400 person-days**

## 2. Extrapolation Using Average Effort

Previous iteration effort:

- 40 hours
- 50 hours
- 45 hours

Average:

\[
\frac{40+50+45}{3}=45
\]

**Estimated next iteration effort: 45 hours**

## 3. Three-Point Estimation

\[
E=\frac{a+4m+b}{6}
\]

\[
SD=\frac{b-a}{6}
\]

Given:

- a = 6
- m = 9
- b = 18

\[
E=10
\]

\[
SD=2
\]

Final estimate:

\[
10\pm2
\]

**Answer: 8–12 person-hours**

---

# PART 4 – SECTION A: USER-PROVIDED SAMPLE QUESTIONS

No sample-question screenshots were supplied in this upload. The uploaded material contains study slides and explanations, not examination questions.

Therefore, Section A is intentionally left empty rather than presenting newly generated questions as user-provided questions.

---

# PART 5 – SECTION B: ADDITIONAL PRACTICE QUESTIONS

*These are original ISTQB-style practice questions based on the supplied Chapter 5 Module 1 material. They are not official ISTQB examination questions.*

## Topic 1 – Purpose and Context of Test Plan

### Question 1

A test manager prepares a document describing the testing objectives, required resources, testing processes and schedule for a project.

Which document is being prepared?

A. Test report  
B. Test plan  
C. Defect report  
D. Test summary

**Correct Answer: B – Test plan**

**Explanation:**

A test plan describes the objectives, resources and processes for a test project.

It documents how the testing objectives will be achieved.

- A: A test report communicates testing results.
- C: A defect report records a defect.
- D: A test summary communicates the outcome of testing.

**Topic:** Purpose and Context of Test Plan

---

### Question 2

A test manager is preparing a test plan. The organization already has an established test policy and test strategy.

What should the test plan demonstrate?

A. That the project will ignore organizational testing standards.  
B. That testing will adhere to the existing policy and strategy or explain deviations.  
C. That developers will independently decide all testing activities.  
D. That testing will begin without considering organizational constraints.

**Correct Answer: B**

**Explanation:**

The test plan demonstrates how testing will adhere to the existing organizational test policy and test strategy, or explains why testing will deviate from them.

**Topic:** Purpose and Context of Test Plan

---

### Question 3

A project manager asks why test planning is required when the team already knows how to execute test cases.

Which is the BEST response?

A. Test planning is required only to document test cases.  
B. Test planning helps the team consider risks, schedules, resources, tools, costs and effort.  
C. Test planning eliminates project risks.  
D. Test planning replaces test execution.

**Correct Answer: B**

**Explanation:**

Test planning guides testers' thinking and forces them to consider future challenges related to risks, schedules, people, tools, costs and effort.

**Topic:** Purpose and Context of Test Plan

---

### Question 4

Which of the following is a typical component of a test plan?

A. Only source code and technical design  
B. Context of testing, assumptions, stakeholders, communication, risk register, test approach, budget and schedule  
C. Only executed test cases  
D. Only defects found during execution

**Correct Answer: B**

**Explanation:**

A test plan contains management and planning information, including context, assumptions, stakeholders, communication, risks, test approach, budget and schedule.

**Topic:** Typical Contents of a Test Plan

---

## Topic 2 – Release Planning and Iteration Planning

### Question 5

A team is planning the next product release. The team reviews the product backlog, breaks large user stories into smaller stories and establishes the overall test approach.

Which planning activity is being performed?

A. Iteration planning  
B. Release planning  
C. Test execution  
D. Test closure

**Correct Answer: B – Release planning**

**Explanation:**

Release planning looks ahead to the product release and defines or redefines the product backlog.

It also provides the basis for the test approach and test plan across iterations.

**Topic:** Release Planning

---

### Question 6

A tester participates in defining testable user stories, acceptance criteria and quality risks for an upcoming product release.

Which activity is the tester contributing to?

A. Release planning  
B. Test execution  
C. Test closure  
D. Defect confirmation

**Correct Answer: A**

**Explanation:**

Testers contribute to release planning by writing testable user stories and acceptance criteria, participating in risk analysis, estimating effort and determining the test approach.

**Topic:** Tester Contribution to Release Planning

---

### Question 7

A team has selected user stories for a two-week sprint. The tester breaks them down into testing tasks and estimates the effort for each task.

Which activity is being performed?

A. Release planning  
B. Iteration planning  
C. Product deployment  
D. Test closure

**Correct Answer: B – Iteration planning**

**Explanation:**

Iteration planning focuses on a single iteration and its iteration backlog.

Testers help break down user stories into tasks, determine testability and estimate testing effort.

**Topic:** Iteration Planning

---

### Question 8

Which of the following is MOST closely associated with iteration planning?

A. Defining and redefining the product backlog for the next release  
B. Determining the test approach across all iterations  
C. Performing detailed risk analysis of selected user stories  
D. Planning the complete product release

**Correct Answer: C**

**Explanation:**

Detailed risk analysis of selected user stories is part of the tester's contribution to iteration planning.

**Topic:** Iteration Planning

---

## Topic 3 – Entry and Exit Criteria

### Question 9

A team is about to begin system testing. However, the test environment is unavailable and the test data has not been prepared.

Which statement is MOST appropriate?

A. Exit criteria have been satisfied.  
B. Entry criteria may not have been satisfied.  
C. Testing must begin regardless of readiness.  
D. The test plan is no longer required.

**Correct Answer: B**

**Explanation:**

Availability of resources such as environments and test data is a typical entry criterion.

If these preconditions are not met, testing may become more difficult, time-consuming, costly and risky.

**Topic:** Entry Criteria

---

### Question 10

Which of the following is an example of an exit criterion?

A. Test environment is available.  
B. Test data has been prepared.  
C. Required test coverage has been achieved.  
D. Testing tools have been installed.

**Correct Answer: C**

**Explanation:**

Exit criteria define what must be achieved before an activity can be declared complete.

Achieved coverage is a typical measure of test thoroughness.

**Topic:** Exit Criteria

---

### Question 11

In an Agile project, a user story must have clear acceptance criteria before development begins.

Which concept does this represent?

A. Definition of Done  
B. Definition of Ready  
C. Test completion report  
D. Test summary

**Correct Answer: B – Definition of Ready**

**Explanation:**

Definition of Ready represents the entry criteria that a user story must fulfil before development and/or testing activities start.

**Topic:** Definition of Ready

---

### Question 12

A team agrees that a user story is complete only when the implementation is finished, acceptance criteria are satisfied and required testing is completed.

Which concept does this represent?

A. Definition of Ready  
B. Definition of Done  
C. Entry criteria  
D. Test basis

**Correct Answer: B – Definition of Done**

**Explanation:**

Definition of Done defines the team's objective metrics for considering an item complete and releasable.

**Topic:** Definition of Done

---

### Question 13

Which statement BEST differentiates entry criteria and exit criteria?

A. Entry criteria define completion; exit criteria define readiness.  
B. Entry criteria define preconditions; exit criteria define what must be achieved to complete an activity.  
C. Both have exactly the same purpose.  
D. Entry criteria are used only in Agile projects.

**Correct Answer: B**

**Explanation:**

Entry criteria determine whether an activity is ready to begin.

Exit criteria determine whether the activity has achieved the required completion conditions.

**Topic:** Entry and Exit Criteria

---

## Topic 4 – Estimation Techniques

### Question 14

An organization uses historical project data to derive a standard development-to-testing effort ratio.

Which estimation technique is being used?

A. Extrapolation  
B. Estimation based on ratios  
C. Wideband Delphi  
D. Three-point estimation

**Correct Answer: B**

**Explanation:**

Estimation based on ratios uses historical measurements from previous projects to derive standard ratios for similar projects.

**Topic:** Metrics-Based Estimation

---

### Question 15

A previous project had a development-to-test effort ratio of 4:3.

The current project has an estimated development effort of 800 person-days.

What is the estimated test effort?

A. 400 person-days  
B. 500 person-days  
C. 600 person-days  
D. 800 person-days

**Correct Answer: C – 600 person-days**

**Explanation:**

Development-to-test ratio = 4:3

Development effort = 800 person-days

Test effort:

\[
800\times\frac{3}{4}=600
\]

**Topic:** Estimation Based on Ratios

---

### Question 16

A team uses test effort measurements from the first three iterations to estimate the testing effort required for the next iteration.

Which technique is being used?

A. Estimation based on ratios  
B. Extrapolation  
C. Wideband Delphi  
D. Three-point estimation

**Correct Answer: B – Extrapolation**

**Explanation:**

Extrapolation uses measurements collected during the current project to approximate the effort required for remaining work.

It is particularly suitable for iterative SDLCs.

**Topic:** Metrics-Based Estimation

---

### Question 17

A team has recorded the following testing effort:

- Iteration 1: 30 hours
- Iteration 2: 40 hours
- Iteration 3: 50 hours

Using the average of the previous three iterations, what is the estimated effort for the next iteration?

A. 30 hours  
B. 35 hours  
C. 40 hours  
D. 50 hours

**Correct Answer: C – 40 hours**

**Explanation:**

\[
\frac{30+40+50}{3}=\frac{120}{3}=40
\]

The estimated effort is 40 hours, assuming comparable work and conditions.

**Topic:** Extrapolation

---

### Question 18

Several experts independently estimate testing effort. Their estimates are collected, differences are discussed and experts revise their estimates until consensus is reached.

Which technique is being used?

A. Estimation based on ratios  
B. Extrapolation  
C. Wideband Delphi  
D. Boundary Value Analysis

**Correct Answer: C – Wideband Delphi**

**Explanation:**

Wideband Delphi is an iterative expert-based estimation technique involving independent estimates, discussion, feedback and repeated estimation until consensus is reached.

**Topic:** Expert-Based Estimation

---

### Question 19

An Agile team estimates user stories using numbered cards representing effort size.

Which technique is being used?

A. Extrapolation  
B. Planning Poker  
C. Estimation based on ratios  
D. Three-point estimation

**Correct Answer: B – Planning Poker**

**Explanation:**

Planning Poker is a variant of Wideband Delphi commonly used in Agile software development.

Team members use numbered cards to estimate effort.

**Topic:** Wideband Delphi

---

### Question 20

A tester estimates a task using:

- Optimistic estimate = 4 hours
- Most likely estimate = 7 hours
- Pessimistic estimate = 10 hours

What is the expected effort using three-point estimation?

A. 6 hours  
B. 7 hours  
C. 8 hours  
D. 10 hours

**Correct Answer: B – 7 hours**

**Explanation:**

\[
E=\frac{a+4m+b}{6}
\]

\[
E=\frac{4+(4\times7)+10}{6}
\]

\[
E=\frac{42}{6}=7
\]

**Topic:** Three-Point Estimation

---

### Question 21

Using the same three-point estimation values:

- Optimistic = 4 hours
- Pessimistic = 10 hours

What is the standard deviation?

A. 1 hour  
B. 2 hours  
C. 3 hours  
D. 6 hours

**Correct Answer: B – 1 hour**

**Explanation:**

The correct calculation is:

\[
SD=\frac{b-a}{6}
\]

\[
SD=\frac{10-4}{6}=1
\]

**Correct answer: A – 1 hour**

**Topic:** Three-Point Estimation

---

### Question 22

Which of the following statements about test effort estimation is TRUE?

A. Estimates are always exact.  
B. Estimates do not depend on assumptions.  
C. Small tasks are generally easier to estimate accurately than large tasks.  
D. Estimation error can always be eliminated.

**Correct Answer: C**

**Explanation:**

Small tasks are generally easier to estimate accurately than large tasks.

Large tasks can be broken down into smaller tasks, which can then be estimated.

Estimates are based on assumptions and are always subject to estimation error.

**Topic:** Test Effort Estimation

---

## Topic 5 – Test Case Prioritization

### Question 23

A tester executes payment-related test cases before profile customization test cases because payment failure has a much higher business impact.

Which prioritization strategy is being used?

A. Coverage-based prioritization  
B. Requirements-based prioritization  
C. Risk-based prioritization  
D. Random prioritization

**Correct Answer: C – Risk-based prioritization**

**Explanation:**

Risk-based prioritization orders test execution according to risk analysis.

Test cases covering the most important risks are executed first.

**Topic:** Risk-Based Prioritization

---

### Question 24

A test manager executes the test case that covers the largest number of previously untested statements.

Which prioritization strategy is being used?

A. Risk-based prioritization  
B. Additional coverage prioritization  
C. Requirements-based prioritization  
D. Random prioritization

**Correct Answer: B – Additional coverage prioritization**

**Explanation:**

Additional coverage prioritization selects the test case that provides the highest additional coverage of elements not yet covered by previously executed test cases.

**Topic:** Coverage-Based Prioritization

---

### Question 25

Stakeholders assign the highest priority to payment processing. The tester executes payment-related test cases before lower-priority requirements.

Which strategy is being used?

A. Risk-based prioritization  
B. Coverage-based prioritization  
C. Requirements-based prioritization  
D. Technical dependency prioritization

**Correct Answer: C**

**Explanation:**

Requirements-based prioritization uses requirement priorities defined by stakeholders.

Test cases associated with the most important requirements are executed first.

**Topic:** Requirements-Based Prioritization

---

### Question 26

A test case has high priority but requires test data that is prepared by another test case.

What should the tester do?

A. Execute the high-priority test case first regardless of dependency.  
B. Ignore the dependency.  
C. Execute the prerequisite test case first.  
D. Remove both test cases from the test suite.

**Correct Answer: C**

**Explanation:**

Test-case dependencies can override the preferred priority order.

If a higher-priority test depends on another test case, the prerequisite must be executed first.

**Topic:** Test Case Dependencies

---

### Question 27

Test case T1 has high priority but technically depends on T2, which has medium priority.

Which test case should execute first?

A. T1  
B. T2  
C. Both simultaneously  
D. Neither

**Correct Answer: B – T2**

**Explanation:**

T1 cannot execute successfully until its technical prerequisite T2 has been completed.

Therefore, T2 must execute first even though it has lower priority.

**Topic:** Technical Dependency

---

### Question 28

A user account must be created before the account-closure test can be performed.

What type of dependency does this represent?

A. Technical dependency  
B. Logical dependency  
C. Coverage dependency  
D. Risk dependency

**Correct Answer: B – Logical dependency**

**Explanation:**

Account creation logically precedes account closure because the account must exist before it can be closed.

**Topic:** Logical Dependency

---

## Topic 6 – Test Pyramid

### Question 29

Which statement BEST describes the test pyramid?

A. A model showing that all tests should be performed manually.  
B. A model showing different levels of test granularity and supporting test automation and effort allocation.  
C. A model used only for performance testing.  
D. A model describing defect severity.

**Correct Answer: B**

**Explanation:**

The test pyramid shows that different tests have different levels of granularity and execution characteristics.

It helps teams allocate testing effort and automation across test layers.

**Topic:** Test Pyramid

---

### Question 30

Which type of test is generally found at the bottom of the test pyramid?

A. End-to-end UI tests  
B. Manual acceptance tests  
C. Unit tests  
D. Exploratory tests

**Correct Answer: C – Unit tests**

**Explanation:**

Unit tests are generally at the bottom because they are small, isolated and fast.

They check a small piece of functionality.

**Topic:** Test Pyramid

---

### Question 31

A team has a large number of slow UI tests and very few unit tests.

Which change would generally make the test pyramid healthier?

A. Add more slow UI tests.  
B. Increase the number of small, isolated unit tests.  
C. Remove all integration tests.  
D. Perform all tests manually.

**Correct Answer: B**

**Explanation:**

The test pyramid generally recommends a strong foundation of fast, isolated lower-level tests and fewer slower, broader high-level tests.

**Topic:** Test Pyramid

---

### Question 32

Which statement about test pyramid layers is TRUE?

A. All test pyramid models must have exactly three layers.  
B. The naming and number of layers may differ between models.  
C. UI tests must always be at the bottom.  
D. Unit tests are always the slowest tests.

**Correct Answer: B**

**Explanation:**

The number and naming of test pyramid layers may differ.

Examples include:
- Unit, service and UI tests.
- Unit/component, integration and end-to-end tests.

**Topic:** Test Pyramid

---

## Topic 7 – Testing Quadrants

### Question 33

A team performs component and component integration testing to support development and validate technical behaviour.

Which testing quadrant is most appropriate?

A. Q1  
B. Q2  
C. Q3  
D. Q4

**Correct Answer: A – Q1**

**Explanation:**

Q1 is technology-facing and supports the team.

It includes component and component integration testing.

**Topic:** Testing Quadrants

---

### Question 34

A tester validates whether a user story satisfies its acceptance criteria using functional tests.

Which testing quadrant is most appropriate?

A. Q1  
B. Q2  
C. Q3  
D. Q4

**Correct Answer: B – Q2**

**Explanation:**

Q2 is business-facing and supports the team.

It includes functional tests, examples, user story tests, API testing and simulations.

**Topic:** Testing Quadrants

---

### Question 35

A group of end users evaluates whether an application is easy to navigate and understand.

Which quadrant is most appropriate?

A. Q1  
B. Q2  
C. Q3  
D. Q4

**Correct Answer: C – Q3**

**Explanation:**

Q3 is business-facing and critiques the product.

It includes exploratory testing, usability testing and user acceptance testing.

**Topic:** Testing Quadrants

---

### Question 36

A team performs performance testing to evaluate the application's response time under load.

Which testing quadrant is most appropriate?

A. Q1  
B. Q2  
C. Q3  
D. Q4

**Correct Answer: D – Q4**

**Explanation:**

Q4 is technology-facing and critiques the product.

It includes smoke testing and non-functional testing, except usability testing.

**Topic:** Testing Quadrants

---

### Question 37

Which of the following is associated with Q3?

A. Component testing  
B. Component integration testing  
C. Usability testing  
D. Performance testing

**Correct Answer: C – Usability testing**

**Explanation:**

Q3 is business-facing and critiques the product.

It includes exploratory testing, usability testing and user acceptance testing.

**Topic:** Testing Quadrants

---

### Question 38

Which statement about Q2 testing is TRUE?

A. It is technology-facing and critiques the product.  
B. It is business-facing and supports the team.  
C. It contains only non-functional tests.  
D. It contains only exploratory testing.

**Correct Answer: B**

**Explanation:**

Q2 is business-facing and supports the team.

It contains functional tests, examples, user story tests, user experience prototypes, API testing and simulations.

**Topic:** Testing Quadrants

---

# PART 6 – MIXED SCENARIO-BASED QUESTIONS

## Question 39 – Test Planning and Entry Criteria

A new build is delivered to the QA team. The test environment is ready, but the build fails the smoke test.

What is the MOST appropriate action?

A. Begin complete system testing immediately.  
B. Treat the failed smoke test as evidence that the initial quality-level entry condition may not be satisfied.  
C. Declare system testing complete.  
D. Ignore the failure because the environment is ready.

**Correct Answer: B**

**Explanation:**

The initial quality level of the test object can be part of entry criteria.

The supplied material gives the example that all smoke tests have passed.

If smoke tests fail, the team should evaluate whether the test activity is ready to begin.

**Topic:** Entry Criteria

---

## Question 40 – Planning and Estimation

A testing team is working on a new product with no reliable historical project data.

The team has several experienced testers who can independently estimate the testing effort and discuss differences.

Which technique is MOST suitable?

A. Estimation based on ratios  
B. Extrapolation  
C. Wideband Delphi  
D. Coverage-based prioritization

**Correct Answer: C**

**Explanation:**

Wideband Delphi is an expert-based technique that uses independent estimates, discussion and repeated revision until consensus is reached.

**Topic:** Expert-Based Estimation

---

## Question 41 – Estimation and Uncertainty

A tester estimates a task as:

- Optimistic: 5 hours
- Most likely: 8 hours
- Pessimistic: 17 hours

What is the expected estimate and standard deviation?

A. 9 hours and 2 hours  
B. 10 hours and 3 hours  
C. 8 hours and 2 hours  
D. 11 hours and 4 hours

**Correct Answer: A – 9 hours and 2 hours**

**Explanation:**

Expected estimate:

\[
E=\frac{5+(4\times8)+17}{6}
\]

\[
E=\frac{54}{6}=9
\]

Standard deviation:

\[
SD=\frac{17-5}{6}=2
\]

**Topic:** Three-Point Estimation

---

## Question 42 – Prioritization with Dependencies

The following test cases are available:

| Test case | Priority | Dependency |
|---|---|---|
| TC1 | High | TC2 |
| TC2 | Medium | None |
| TC3 | Low | None |

Which is a valid execution order that respects priority and dependency?

A. TC1, TC2, TC3  
B. TC2, TC1, TC3  
C. TC3, TC1, TC2  
D. TC1, TC3, TC2

**Correct Answer: B**

**Explanation:**

TC1 has high priority but depends on TC2.

Therefore, TC2 must execute first.

After TC2, TC1 can execute, followed by TC3.

**Topic:** Test Case Prioritization and Dependencies

---

## Question 43 – Testing Quadrants Classification

A tester performs exploratory testing to evaluate the application's behaviour from the user's perspective.

Which classification is correct?

A. Q1 – Technology-facing, supports the team  
B. Q2 – Business-facing, supports the team  
C. Q3 – Business-facing, critiques the product  
D. Q4 – Technology-facing, critiques the product

**Correct Answer: C**

**Explanation:**

Exploratory testing is included in Q3 in the supplied Testing Quadrants model.

Q3 is business-facing and critiques the product.

**Topic:** Testing Quadrants

---

## Question 44 – Test Pyramid and Automation

A team wants to automate a large number of small, isolated checks that execute quickly and validate individual pieces of functionality.

Which layer should receive the greatest emphasis?

A. UI tests  
B. End-to-end tests  
C. Unit tests  
D. Manual exploratory tests

**Correct Answer: C – Unit tests**

**Explanation:**

Unit tests form the bottom layer of the test pyramid.

They are small, isolated and fast, making them suitable for a large number of automated checks.

**Topic:** Test Pyramid

---

## Question 45 – Release vs Iteration Planning

A tester is asked to identify whether a user story is testable, break it into testing tasks and estimate the effort for each testing task in the upcoming sprint.

Which activity is being performed?

A. Release planning  
B. Iteration planning  
C. Test closure  
D. Test monitoring

**Correct Answer: B – Iteration planning**

**Explanation:**

Determining the testability of user stories, breaking them into tasks and estimating testing effort are contributions to iteration planning.

**Topic:** Iteration Planning

---

# PART 7 – ANSWER KEY

| Question | Answer | Topic |
|---|---|---|
| 1 | B | Test Plan |
| 2 | B | Test Policy and Strategy |
| 3 | B | Purpose of Planning |
| 4 | B | Test Plan Contents |
| 5 | B | Release Planning |
| 6 | A | Tester Contribution to Release Planning |
| 7 | B | Iteration Planning |
| 8 | C | Iteration Planning |
| 9 | B | Entry Criteria |
| 10 | C | Exit Criteria |
| 11 | B | Definition of Ready |
| 12 | B | Definition of Done |
| 13 | B | Entry vs Exit Criteria |
| 14 | B | Estimation Based on Ratios |
| 15 | C | Estimation Based on Ratios |
| 16 | B | Extrapolation |
| 17 | C | Extrapolation |
| 18 | C | Wideband Delphi |
| 19 | B | Planning Poker |
| 20 | B | Three-Point Estimation |
| 21 | A | Three-Point Estimation |
| 22 | C | Estimation Principles |
| 23 | C | Risk-Based Prioritization |
| 24 | B | Additional Coverage Prioritization |
| 25 | C | Requirements-Based Prioritization |
| 26 | C | Test Dependencies |
| 27 | B | Technical Dependency |
| 28 | B | Logical Dependency |
| 29 | B | Test Pyramid |
| 30 | C | Unit Tests |
| 31 | B | Test Pyramid |
| 32 | B | Test Pyramid |
| 33 | A | Q1 |
| 34 | B | Q2 |
| 35 | C | Q3 |
| 36 | D | Q4 |
| 37 | C | Q3 |
| 38 | B | Q2 |
| 39 | B | Entry Criteria |
| 40 | C | Wideband Delphi |
| 41 | A | Three-Point Estimation |
| 42 | B | Dependencies |
| 43 | C | Q3 |
| 44 | C | Test Pyramid |
| 45 | B | Iteration Planning |

---

# PART 8 – EXAM TRAPS AND LAST-MINUTE REVISION

## 1. Test Plan

- Test plan describes objectives, resources and processes.
- It documents the means and schedule for achieving test objectives.
- It supports communication with stakeholders.
- It demonstrates adherence to organizational test policy and strategy or explains deviations.
- It includes risks, stakeholders, communication, test approach, budget and schedule.

## 2. Release and Iteration Planning

- Release planning looks ahead to the product release.
- Release planning concerns the product backlog.
- Iteration planning looks ahead to one iteration.
- Iteration planning concerns the iteration backlog.
- Testers contribute to both planning activities.

## 3. Entry and Exit Criteria

- Entry = Preconditions.
- Exit = Completion conditions.
- DoR = Readiness to start.
- DoD = Completion of work.

## 4. Estimation

- Ratios = Historical project data.
- Extrapolation = Current project measurements.
- Wideband Delphi = Independent expert estimates and consensus.
- Planning Poker = Agile variant of Wideband Delphi.
- Three-point = Optimistic, most likely and pessimistic estimates.

## 5. Test Case Prioritization

- Risk-based = Highest risks first.
- Coverage-based = Highest coverage first.
- Additional coverage = Highest additional uncovered coverage first.
- Requirements-based = Highest stakeholder-priority requirements first.
- Dependencies may override priority order.

## 6. Test Pyramid

- Bottom = Small, isolated and fast tests.
- Top = Broad, complex and slower tests.
- More tests are generally found at lower levels.
- Pyramid layer names and numbers can differ.

## 7. Testing Quadrants

- Q1 = Technology-facing + supports the team.
- Q2 = Business-facing + supports the team.
- Q3 = Business-facing + critiques the product.
- Q4 = Technology-facing + critiques the product.

---

# PART 9 – SELF-ASSESSMENT CHECKLIST

Before moving to the next module, ensure that you can:

- [ ] Explain the purpose of a test plan.
- [ ] Identify typical test plan contents.
- [ ] Explain why test planning is important.
- [ ] Differentiate release planning and iteration planning.
- [ ] Explain the tester's contribution to release planning.
- [ ] Explain the tester's contribution to iteration planning.
- [ ] Differentiate entry criteria and exit criteria.
- [ ] Differentiate Definition of Ready and Definition of Done.
- [ ] Explain test effort estimation.
- [ ] Differentiate metrics-based and expert-based estimation.
- [ ] Calculate estimation based on ratios.
- [ ] Explain extrapolation with an example.
- [ ] Explain Wideband Delphi.
- [ ] Explain Planning Poker.
- [ ] Calculate three-point estimation.
- [ ] Calculate standard deviation in three-point estimation.
- [ ] Differentiate risk-based, coverage-based and requirements-based prioritization.
- [ ] Explain additional coverage prioritization.
- [ ] Identify technical and logical dependencies.
- [ ] Explain the test pyramid.
- [ ] Differentiate traditional and Agile test pyramid illustrations.
- [ ] Explain all four Testing Quadrants.
- [ ] Classify examples into Q1, Q2, Q3 and Q4.

---

# FINAL REVISION MEMORY MAP

| Concept | One-line memory |
|---|---|
| Test Plan | Objectives + Resources + Processes |
| Release Planning | Product release + Product backlog |
| Iteration Planning | Single iteration + Iteration backlog |
| Entry Criteria | Preconditions to start |
| Exit Criteria | Conditions to complete |
| DoR | Ready to start |
| DoD | Ready to declare done |
| Ratio Estimation | Historical project ratios |
| Extrapolation | Current project measurements |
| Wideband Delphi | Independent expert estimates + consensus |
| Planning Poker | Cards + Agile estimation |
| Three-Point Estimation | Optimistic + Most likely + Pessimistic |
| Risk-Based Prioritization | Highest risk first |
| Coverage-Based Prioritization | Highest coverage first |
| Requirements-Based Prioritization | Highest requirement priority first |
| Technical Dependency | Technical prerequisite |
| Logical Dependency | Business/process prerequisite |
| Test Pyramid | Granularity + automation allocation |
| Q1 | Technical + Support |
| Q2 | Business + Support |
| Q3 | Business + Critique |
| Q4 | Technical + Critique |

**Preparation advice:** Prioritize numerical questions on ratios and three-point estimation, scenario-based questions on release versus iteration planning, entry versus exit criteria, prioritization with dependencies, and classification questions on the Testing Quadrants. These topics are especially suitable for application-based examination questions.