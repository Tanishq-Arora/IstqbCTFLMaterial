# Chapter 5 – Managing Test Activities
---

# 5.2.1 Introduction to Risk Management

## 1. What is Risk Management?

Organizations face internal and external factors that create uncertainty about whether and when they will achieve their objectives.

According to ISO 31000, risk management helps organizations:

- Increase the likelihood of achieving objectives.
- Improve the quality of products.
- Increase stakeholders' confidence and trust.
- Identify and address uncertainties that may negatively affect objectives.

In software testing, risk management helps the team identify potential problems, assess their importance, and take appropriate actions to reduce their impact.

### Main Risk Management Activities

Risk management consists of two major activities:

| Activity | Components | Purpose |
|---|---|---|
| Risk Analysis | Risk identification + Risk assessment | Identify risks and determine their significance |
| Risk Control | Risk mitigation + Risk monitoring | Take action to reduce risks and monitor their status |

**Remember the sequence:**

1. Identify risks.
2. Assess risks.
3. Mitigate risks.
4. Monitor risks.

**Exam Tip:** Risk identification and risk assessment belong to risk analysis, whereas risk mitigation and risk monitoring belong to risk control.

---

# 5.2.2 Risk Definition and Risk Attributes

## 2. What is a Risk?

A risk is a potential event, hazard, threat, or situation whose occurrence causes an adverse effect.

A risk is characterized by two main attributes:

### A. Risk Likelihood

- The probability that a risk will occur.
- It represents the possibility of the risk materializing.
- Its value is greater than zero and less than one when expressed as a probability.

Example:
- There is a 70% probability that the payment gateway will become unavailable during peak traffic.

### B. Risk Impact

- The consequences or harm caused if the risk occurs.
- It represents the severity of the outcome.

Example:
- If the payment gateway becomes unavailable, customers may be unable to complete purchases, resulting in revenue loss.

### Risk Level

Risk likelihood and risk impact together determine the risk level.

A higher risk level indicates that the risk requires more attention and treatment.

**Quantitative approach:**

Risk Level = Risk Likelihood × Risk Impact

Example:

| Attribute | Value |
|---|---:|
| Likelihood | 4 |
| Impact | 5 |
| Risk Level | 20 |

The risk level is 20 using this scoring model.

**Important:** The multiplication model is used in quantitative risk assessment. Qualitative risk assessment can use a risk matrix to determine risk levels.

---

# 5.2.3 Types of Risks in Software Testing

Software testing generally deals with two major categories of risks:

1. Project Risks
2. Product Risks

## A. Project Risks

Project risks are related to the management and control of a project.

They can affect the project's ability to achieve its objectives within the planned time, cost, scope, and resources.

### Categories of Project Risks

| Category | Examples |
|---|---|
| Organizational issues | Delays in work-product delivery, inaccurate estimates, cost-cutting |
| People issues | Insufficient skills, conflicts, communication problems, staff shortages |
| Technical issues | Scope creep, poor tool support |
| Supplier issues | Third-party delivery failure, bankruptcy of a supporting company |

### Practical Examples

- The automation team does not have sufficient Appium expertise.
- The test environment is delivered two weeks late.
- The organization reduces the testing budget.
- A third-party API provider fails to deliver the required integration.

These are project risks because they affect project execution and management.

## B. Product Risks

Product risks are related to the quality characteristics of the software product.

They represent the possibility that the product may fail to satisfy stakeholder expectations or requirements.

### Examples of Product Risks

- Missing or incorrect functionality.
- Incorrect calculations.
- Runtime errors.
- Poor software architecture.
- Inefficient algorithms.
- Inadequate response time.
- Poor user experience.
- Security vulnerabilities.

### Consequences of Product Risks

When product risks occur, they may lead to:

1. User dissatisfaction.
2. Loss of revenue.
3. Loss of customer trust and reputation.
4. Damage to third parties.
5. High maintenance costs.
6. Increased helpdesk workload.
7. Criminal penalties.
8. Physical damage, injuries, or even death in extreme cases.

### Practical Example

Consider an e-commerce application:

- Incorrect discount calculation: Product risk.
- Payment gateway response time is too high: Product risk.
- Automation engineers lack payment testing skills: Project risk.
- Test environment delivery is delayed: Project risk.

## Project Risks vs Product Risks

| Project Risks | Product Risks |
|---|---|
| Related to project management and control | Related to product quality |
| Affect project execution | Affect the quality of the delivered product |
| May cause delays, budget overruns, or resource shortages | May cause defects, failures, security issues, or poor performance |
| Example: Lack of skilled testers | Example: Incorrect payment calculation |

**Exam Trap:** A lack of skilled testers is a project risk, not a product risk. An incorrect calculation in the application is a product risk.

---

# 5.2.4 Product Risk Analysis

## 3. Purpose of Product Risk Analysis

From a testing perspective, the goal of product risk analysis is to create awareness of product risks and focus testing effort in a way that minimizes the residual level of product risk.

Product risk analysis should ideally begin early in the SDLC.

It consists of two activities:

1. Risk Identification
2. Risk Assessment

## A. Risk Identification

Risk identification involves generating a comprehensive list of potential risks.

Stakeholders can identify risks using different techniques and tools.

### Techniques Used for Risk Identification

| Technique | Description |
|---|---|
| Brainstorming | Team members collectively identify possible risks |
| Workshops | Stakeholders discuss and identify risks together |
| Interviews | Relevant individuals provide information about potential risks |
| Cause-and-effect diagrams | Help identify possible causes of a risk or problem |

### Example

For an online banking application, stakeholders may identify:

- Unauthorized access to customer accounts.
- Incorrect fund transfers.
- Transaction failures.
- Slow response during peak hours.
- Loss of transaction data.

The objective is to generate a comprehensive list of possible risks.

## B. Risk Assessment

Risk assessment involves evaluating the identified risks to determine their significance and decide how they should be handled.

It includes:

1. Categorization of identified risks.
2. Determining risk likelihood.
3. Determining risk impact.
4. Determining risk level.
5. Prioritizing risks.
6. Proposing ways to handle risks.

### Why is Risk Categorization Important?

Categorization helps assign suitable mitigation actions.

Risks belonging to the same category can often be mitigated using similar approaches.

Example:

- Security-related risks may require security testing.
- Performance-related risks may require performance testing.
- Usability-related risks may require usability testing.

## Quantitative and Qualitative Risk Assessment

Risk assessment can use a quantitative approach, a qualitative approach, or a combination of both.

### A. Quantitative Risk Assessment

In quantitative risk assessment, the risk level is calculated by multiplying risk likelihood and risk impact.

Formula:

Risk Level = Risk Likelihood × Risk Impact

Example:

| Risk | Likelihood | Impact | Risk Level |
|---|---:|---:|---:|
| Payment failure | 5 | 5 | 25 |
| Incorrect product image | 2 | 2 | 4 |
| Slow page loading | 4 | 3 | 12 |

The numerical scores help compare and prioritize risks.

### B. Qualitative Risk Assessment

In qualitative risk assessment, the risk level is determined using a risk matrix.

A risk matrix generally classifies risks into categories such as:

- Low
- Medium
- High

Example:

| Likelihood / Impact | Low Impact | Medium Impact | High Impact |
|---|---|---|---|
| High Likelihood | Medium | High | High |
| Medium Likelihood | Low | Medium | High |
| Low Likelihood | Low | Low | Medium |

The exact classification depends on the risk matrix adopted by the organization.

### Quantitative vs Qualitative Assessment

| Quantitative | Qualitative |
|---|---|
| Uses numerical values | Uses descriptive categories |
| Risk level is calculated using a scoring model | Risk level is determined using a risk matrix |
| Example: Likelihood × Impact = 20 | Example: High risk |
| Useful for numerical comparison | Useful for relative classification |

**Exam Trap:** A risk matrix is associated with qualitative risk assessment. Multiplying likelihood and impact is the quantitative approach described in the study material.

---

# 5.2.5 How Product Risk Analysis Influences Testing

Product risk analysis directly influences the scope and thoroughness of testing.

Its results are used to:

1. Determine the scope of testing to be carried out.
2. Determine the particular test levels and propose test types to be performed.
3. Determine the test techniques to be employed and the coverage levels to be achieved.
4. Estimate the test effort required for each task.
5. Prioritize testing to find critical defects as early as possible.
6. Determine whether activities in addition to testing could be employed to reduce risk.

### Practical Example: E-commerce Application

Suppose an e-commerce application has the following identified risks:

| Identified Risk | Risk Level | Testing Response |
|---|---|---|
| Payment failure | High | Extensive payment and integration testing |
| Unauthorized account access | High | Security testing |
| Incorrect discount calculation | High | Functional and boundary testing |
| Slow product listing page | Medium | Performance testing |
| Minor UI alignment issue | Low | Basic UI validation |

The team allocates more testing effort to high-risk areas.

**Key Point:** Risk-based testing focuses testing effort on the areas with the highest product risk.

---

# 5.2.6 Product Risk Control

## 4. What is Product Risk Control?

Product risk control comprises all measures taken in response to identified and assessed product risks.

It consists of two major activities:

1. Risk Mitigation
2. Risk Monitoring

## A. Risk Mitigation

Risk mitigation involves implementing the actions proposed during risk assessment to reduce the risk level.

Possible risk response options include:

| Response | Meaning | Example |
|---|---|---|
| Risk mitigation | Take action to reduce the risk | Perform additional security testing |
| Risk acceptance | Accept the risk without taking further mitigation action | Accept a minor cosmetic issue |
| Risk transfer | Transfer responsibility or consequences to another party | Use an external provider with contractual responsibility |
| Contingency plan | Prepare an alternative action if the risk occurs | Switch to a backup payment gateway |

**Important:** Risk acceptance does not mean that the risk does not exist. It means the stakeholders decide to accept it.

## B. Risk Monitoring

Risk monitoring aims to:

1. Ensure that mitigation actions are effective.
2. Obtain further information to improve risk assessment.
3. Identify emerging risks.

Example:

A team identifies slow payment processing as a high product risk and introduces performance testing.

During subsequent testing, the team monitors response times to determine whether the mitigation action has reduced the risk.

If response times remain unacceptable, further actions may be required.

## Risk Mitigation vs Risk Monitoring

| Risk Mitigation | Risk Monitoring |
|---|---|
| Implements actions to reduce risk | Checks whether mitigation actions are effective |
| Focuses on reducing the risk level | Focuses on tracking risk and identifying changes |
| Example: Conduct security testing | Example: Monitor security test findings and emerging vulnerabilities |

---

# 5.2.7 Actions to Mitigate Product Risks Through Testing

The following actions can be used to mitigate product risks through testing:

1. **Select appropriate testers:** Choose testers with the right level of experience and skills for the given risk type.

2. **Apply testing independence:** Use an appropriate level of independence in testing.

3. **Conduct reviews and static analysis:** Identify defects without executing the software.

4. **Apply appropriate test techniques:** Select suitable test techniques and coverage levels.

5. **Apply appropriate test types:** Perform test types that address the affected quality characteristics.

6. **Perform dynamic testing:** Execute the software, including regression testing.

### Practical Example

For a high-risk payment module:

| Risk Mitigation Action | Example |
|---|---|
| Appropriate testers | Assign testers experienced in payment systems |
| Testing independence | Arrange independent testing of critical payment functionality |
| Reviews and static analysis | Review payment requirements and analyze code |
| Test techniques | Use decision tables and boundary value analysis where appropriate |
| Test types | Perform functional, integration, security, and performance testing |
| Dynamic testing | Execute payment scenarios and regression tests |

**Exam Tip:** Risk mitigation is not limited to dynamic testing. Reviews and static analysis can also help reduce product risks.

---

# 5.2.8 Complete Risk Management Flow

The following sequence summarizes the entire process:

1. **Risk Identification**
    - Generate a comprehensive list of potential risks.
    - Techniques: Brainstorming, workshops, interviews, cause-and-effect diagrams.

2. **Risk Assessment**
    - Categorize risks.
    - Determine likelihood and impact.
    - Determine risk level.
    - Prioritize risks.
    - Propose ways to handle risks.

3. **Risk Mitigation**
    - Implement the proposed actions.
    - Reduce the risk level.

4. **Risk Monitoring**
    - Check whether mitigation actions are effective.
    - Gather further information.
    - Identify emerging risks.

---

# 5.2.9 Important Comparisons for the Exam

| Concept | Remember |
|---|---|
| Risk Analysis | Risk identification + Risk assessment |
| Risk Control | Risk mitigation + Risk monitoring |
| Risk Likelihood | Probability of risk occurrence |
| Risk Impact | Consequences if the risk occurs |
| Risk Level | Measure determined using likelihood and impact |
| Project Risk | Related to project management and control |
| Product Risk | Related to product quality |
| Risk Identification | Generates a comprehensive list of risks |
| Risk Assessment | Categorizes, evaluates, prioritizes, and proposes responses |
| Quantitative Assessment | Uses numerical calculation |
| Qualitative Assessment | Uses a risk matrix |
| Risk Mitigation | Implements actions to reduce risk |
| Risk Monitoring | Checks effectiveness and identifies emerging risks |

---

# 5.2.10 Exam Traps and Key Takeaways

1. Do not confuse project risks with product risks.
2. Lack of skilled testers is a project risk.
3. Incorrect calculations in the application are product risks.
4. Risk identification is about generating a comprehensive list of risks.
5. Risk assessment involves evaluating and prioritizing identified risks.
6. Risk analysis consists of identification and assessment.
7. Risk control consists of mitigation and monitoring.
8. Risk likelihood represents probability, not severity.
9. Risk impact represents consequences, not probability.
10. Quantitative assessment uses numerical calculation.
11. Qualitative assessment can use a risk matrix.
12. Product risk analysis should ideally begin early in the SDLC.
13. Risk analysis influences testing scope, test levels, test types, techniques, coverage, effort, and prioritization.
14. Risk mitigation implements actions to reduce risk.
15. Risk monitoring checks mitigation effectiveness and identifies emerging risks.
16. Risk acceptance, risk transfer, and contingency plans are possible risk response options.
17. Reviews and static analysis can help mitigate product risks; risk mitigation is not limited to executing tests.

---

# 5.2.11 Quick Revision Checklist

Before moving to the next module, make sure you can answer these questions:

- [ ] What is risk management?
- [ ] What are the four main risk management activities?
- [ ] What is the difference between risk likelihood and risk impact?
- [ ] What is the difference between project risks and product risks?
- [ ] What are the categories of project risks?
- [ ] What are examples of product risks?
- [ ] What is the difference between risk identification and risk assessment?
- [ ] What is the difference between quantitative and qualitative risk assessment?
- [ ] How does product risk analysis influence testing?
- [ ] What is the difference between risk mitigation and risk monitoring?
- [ ] What are risk acceptance, risk transfer, and contingency plans?
- [ ] Which testing activities can mitigate product risks?

---

# 5.2.12 One-Minute Revision

**Risk Management = Risk Analysis + Risk Control**

**Risk Analysis**
- Risk Identification
- Risk Assessment

**Risk Control**
- Risk Mitigation
- Risk Monitoring

**Risk Attributes**
- Likelihood = Probability
- Impact = Consequence

**Risk Categories**
- Project Risk = Project management and control
- Product Risk = Product quality

**Risk Assessment**
- Quantitative = Numerical calculation
- Qualitative = Risk matrix

**Risk Responses**
- Mitigation
- Acceptance
- Transfer
- Contingency plan

**Remember:** The objective of risk-based testing is to focus testing effort on areas with higher product risk and minimize residual product risk.