# Metric Governance Framework Report
## CRISP, PRISM, and KPI Decision-Grade Indicators

**Organization Context:** Financial Technology Companies (Payment Systems, Trading, Regulated Fintech)  
**Regulatory Framework:** State Bank of Pakistan (SBP) Oversight  
**Report Date:** February 19, 2026

---

## PART 1: QUARTERLY PRODUCTION RISK REVIEW - EXECUTIVE METRICS

### Context
**Role:** Engineering Director  
**Stakeholders:** CTO, Chief Compliance Officer, Head of Operations  
**Systems:**
- Real-time payment engine (99.99% SLA)
- Customer onboarding & KYC platform
- Automated trading module (pre-launch)

**Challenge:** 10 raw metrics create confusion; need to select 3 for Executive Risk Dashboard using CRISP framework.

---

## Question 1: CRISP Metric Shortlisting

### Available Raw Metrics (10 Total)
1. Lines of code added
2. Pull requests merged
3. Code coverage %
4. Static analysis warnings
5. Defect density
6. Escaped defects (post-production bugs)
7. Mean Time to Recovery (MTTR)
8. Change failure rate
9. Build success rate
10. Deployment frequency

---

### Part 1A: CRISP Framework Applied

**CRISP Principles Explained:**
- **C (Composite):** Metric combines multiple data sources into a single indicator
- **R (Relative):** Metric compares performance across time periods or teams
- **I (Independent):** Metric is objective and not gameable by individual effort
- **S (Synchronized):** Metric aligns with business objectives
- **P (Proportional):** Metric correlates with actual business impact

---

### SHORTLISTED METRICS (3 Selected)

#### **METRIC 1: Escaped Defects (Post-Production Bugs)**

**CRISP Validation:**
- **Composite (✓):** Combines code review effectiveness, testing coverage, and deployment procedures
- **Relative (✓):** Measured per release cycle; compared across releases and teams
- **Independent (✓):** Objective count of production incidents; cannot be gamed
- **Synchronized (✓):** Directly indicates risk of revenue loss, regulatory exposure, customer churn
- **Proportional (✓):** Strong correlation with system reliability and customer satisfaction

**Why Selected:**
This is a **decision-grade leading indicator** of production risk. For payment engines with 99.99% SLA, a single escaped defect in core logic can cascade to revenue loss and regulatory scrutiny. Unlike post-mortem metrics (which react to problems), escaped defects trend **predicts** risk 4-6 weeks before impact.

**Executive Question Answered:**
"What indicates we are releasing software with hidden risks before customers experience failures?"

**Calculation Formula:**
```
Escaped Defects = Customer-reported bugs in production per 30-day period
                  ÷ Total deployments in same period
= Defects per Release

Threshold: 
  Green (Low Risk):    ≤ 1.0 defects/release
  Yellow (Medium):     1.0 - 2.5 defects/release
  Red (High Risk):     > 2.5 defects/release
```

**Why Executives Prefer This:**
- Payment systems cannot tolerate defects in security, concurrency, or financial calculations
- Regulatory bodies (SBP) expect incident tracking as proof of quality discipline
- Directly tied to customer trust and system availability

---

#### **METRIC 2: Change Failure Rate (CFR)**

**CRISP Validation:**
- **Composite (✓):** Combines deployment success, rollback incidents, and hotfix requirements
- **Relative (✓):** Measured per deployment wave; compared across teams
- **Independent (✓):** Objective ratio; calculated from deployment logs
- **Synchronized (✓):** Indicates delivery stability; aligns with "no production release increases systemic risk"
- **Proportional (✓):** Strong correlation with engineering maturity and testing effectiveness

**Why Selected:**
CFR is a **DORA metric** (DevOps Research & Assessment) that indicates whether changes are stabilizing the system or introducing instability. For a company tripling headcount in 18 months, CFR reveals if onboarding and processes are working or if new engineers are creating chaos.

**Executive Question Answered:**
"Are we releasing changes safely despite rapid headcount growth?"

**Calculation Formula:**
```
Change Failure Rate = (Failed Deployments + Rollbacks + Hotfixes)
                      ÷ Total Deployments
                      × 100%

Example:
  Total deployments:     50 per month
  Failed/rolled back:    5
  Hotfixes required:     2
  CFR = (5 + 2) ÷ 50 × 100% = 14%

Threshold:
  Green (Low Risk):      < 10%
  Yellow (Medium):       10% - 20%
  Red (High Risk):       > 20%
```

**Why Executives Prefer This:**
- Fintech regulators expect controlled, stable release processes
- High CFR indicates insufficient testing or integration procedures
- Regulatory audits specifically examine deployment logs and incident patterns
- For trading platforms, a single failed deployment can cascade to regulatory fines

---

#### **METRIC 3: Mean Time to Recovery (MTTR)**

**CRISP Validation:**
- **Composite (✓):** Combines incident detection, diagnosis, fix deployment, and verification
- **Relative (✓):** Measured per incident type; compared across service teams
- **Independent (✓):** Objective time measurement; extracted from incident tracking system
- **Synchronized (✓):** Directly indicates operational resilience; core SLA measure
- **Proportional (✓):** Strong inverse correlation with customer impact; minutes of downtime = direct revenue loss

**Why Selected:**
For payment systems with 99.99% SLA (52 minutes/year allowable downtime), MTTR is the **operational hedge** against unavoidable failures. A system cannot be 100% defect-free; MTTR measures how quickly teams detect and fix problems. This is a **reactive metric** that prevents a single error from becoming a catastrophe.

**Executive Question Answered:**
"When something breaks, how quickly do we restore customer services?"

**Calculation Formula:**
```
MTTR = Sum of (Resolution Time - Detection Time) for all incidents
       ÷ Number of incidents per month

Calculation Method:
  Detection: Automated alert triggers (monitoring system)
  Resolution: Change deployed to production
  MTTR = Time from alert to fix deployed

Example:
  Incident 1: Alert 14:05, Fixed 14:17 = 12 minutes
  Incident 2: Alert 08:30, Fixed 08:43 = 13 minutes
  Incident 3: Alert 19:22, Fixed 19:28 = 6 minutes
  MTTR = (12 + 13 + 6) ÷ 3 = 10.3 minutes

Threshold (Payment Engine):
  Green (Excellent):     < 15 minutes
  Yellow (Acceptable):   15 - 30 minutes
  Red (At Risk):         > 30 minutes
```

**Why Executives Prefer This:**
- SLA compliance depends on MTTR as much as defect count
- Compliance officers verify incident response procedures through MTTR data
- Payment networks (like SBP oversight) expect sub-minute recovery for critical operations
- Quantifies the cost of incidents in customer impact hours

---

### Part 1B: REJECTED METRICS (7 NOT Selected)

#### **METRIC: Lines of Code Added** ❌

**CRISP Violations:**
- **Fails Proportional:** More LOC ≠ more value; common anti-pattern in software engineering
- **Fails Independent:** Easily gamed; developers could add unnecessary code to appear productive
- **Fails Synchronized:** No correlation with business outcomes (security, reliability, revenue)

**Why Unsafe for Executives:**
- Incentivizes code bloat and technical debt accumulation
- Penalizes refactoring and simplification (reducing LOC)
- Encourages copy-paste over reuse
- **Danger:** In payment systems, unnecessary code multiplies testing burden and increases attack surface

**Business Impact:**
"If we reward LOC, developers write 1000 lines to handle edge cases that could be managed by a simple utility. This increases maintenance cost by 10x and introduces security vulnerabilities."

---

#### **METRIC: Pull Requests Merged** ❌

**CRISP Violations:**
- **Fails Independent:** Easily gamed; small, trivial PRs could inflate numbers
- **Fails Synchronized:** No correlation with system reliability or feature value
- **Fails Proportional:** Quantity ≠ quality; one PR could introduce critical defect

**Why Unsafe for Executives:**
- Process metric, not outcome metric
- Highly variable by team culture (some teams merge 100/week, others 10/week)
- Does not indicate whether changes improve or degrade system
- **Danger:** Compliance auditors would see PR count meaningless for risk assessment

**Example Misuse:**
Team A merges 50 PRs/week → CEO assumes high productivity  
Reality: 45 are one-line documentation fixes, 5 are actual features, 0 are tested

---

#### **METRIC: Code Coverage %** ❌

**CRISP Violations:**
- **Fails Proportional:** 100% code coverage ≠ 100% defect-free; false confidence
- **Fails Independent:** Can be gamed by writing trivial tests that execute code without validating behavior
- **Fails Synchronized:** Does not align with customer safety; a 100%-covered function can still fail in production

**Why Unsafe for Executives:**
- **Golden Metric Trap:** Sounds good (100% coverage), but masks poor test quality
- False confidence leads to risky decisions
- Diverts resources from testing critical paths to achieving numbers
- **Danger in Fintech:** Payment processing code could have 100% code coverage but miss critical race conditions or decimal precision edge cases

**Real Example:**
```csharp
// 100% code coverage, but defective logic
public decimal CalculateDiscount(decimal amount) {
    if (amount > 1000) return amount * 0.9;  // ← Tested
    return amount;                            // ← Tested
}
// BUG: No test for negative amounts, overflow on very large values
// 100% code coverage achieved, but critical defects remain
```

---

#### **METRIC: Static Analysis Warnings** ❌

**CRISP Violations:**
- **Fails Independent:** Team can temporarily disable warnings to improve metric
- **Fails Proportional:** Warning count ≠ defect count; many warnings are false positives
- **Fails Synchronized:** Warnings are code style issues, not reliability indicators

**Why Unsafe for Executives:**
- Process metric (code quality practice), not outcome metric (production reliability)
- Different tools produce different warning counts for same code
- Does not predict production defects
- **Danger:** Team optimizes static analysis score while actual bugs in KYC logic go undetected

**Example Misuse:**
```
Team reports: "We fixed 500 static analysis warnings!"
Reality: Code still has same production defects; 
         only styling changed (variable naming, spacing)
SBP Compliance Review: "Nice warnings, but KYC validation still has bypass vulnerability"
```

---

#### **METRIC: Build Success Rate** ❌

**CRISP Violations:**
- **Fails Proportional:** Successful builds ≠ working software; passes all builds, fails in production
- **Fails Synchronized:** Builds pass even if logic is broken
- **Fails Independent:** Developers can commit broken code that breaks builds; metric penalizes CI system, not engineering quality

**Why Unsafe for Executives:**
- Prerequisite metric (builds must pass), not goal metric
- Does not indicate deployed software works
- **Danger:** Trading platform could have 100% build success rate but trade logic could have off-by-one bug costing Rs 10 crores

**Context:**
Build = Code compiles  
Deployed = Code runs  
Safe = Code produces correct results  
Build success rate measures only step 1.

---

#### **METRIC: Deployment Frequency** ❌

**CRISP Violations:**
- **Fails Proportional:** More frequent deploys ≠ better outcomes; could be harmful
- **Fails Synchronized:** Does not align with risk minimization for payment systems
- **Fails Independent:** Can be gamed by deploying trivial changes

**Why Unsafe for Executives:**
- For regulated systems, slower deployments are safer
- High deployment frequency increases risk exposure without corresponding quality improvements
- **Danger in Fintech:** Deploying trading logic 5x/day increases complexity, reduces testing window, increases incident probability
- SBP expects **deliberate** deployment cadence with regulatory approval, not high-frequency ad-hoc changes

**Example:**
Startup mentality: Deploy to production 20x/day (modern DevOps)  
Regulated fintech: Deploy to production 1x/week with compliance approval  
**Both can be correct** depending on risk tolerance; deployment frequency alone is misleading.

---

#### **METRIC: Defect Density** ❌

**CRISP Violations:**
- **Fails Proportional:** Defect count ÷ LOC is misleading; 1 critical defect in 100 LOC worse than 10 minor defects in 10,000 LOC
- **Fails Independent:** Easily manipulated; spray code across more lines to dilute defect density
- **Fails Synchronized:** Does not prioritize severity; regulatory defects weighted same as cosmetic bugs

**Why Unsafe for Executives:**
- Averages hide critical issues
- Team could have excellent defect density while security defect remains undetected
- **Danger:** "We have 0.1 defects/KLOC (excellent!)" masks critical payment validation bypass

**Example:**
```
Traditional code (100 KLOC):
  - 5 minor bugs (typos, UI formatting)
  - 1 critical bug (transaction double-count)
  - Defect density: 6 defects ÷ 100 KLOC = 0.06 defects/KLOC

New code (5 KLOC):
  - 0 bugs (well-tested)
  - Defect density: 0 ÷ 5 = 0.0 defects/KLOC (better on metric, but contains the critical bug)
```

---

### Part 1C: Scenario Alignment - Why Not Code Coverage or Velocity?

**Executive Question:** "Why can't we use Code Coverage or Velocity? They look higher."

**Response (3-4 sentences, plain English):**

Code Coverage and Velocity are supporting signals that show engineering is following good practices, but they don't measure whether our **customers are safe**. A team could have 100% code coverage while the untested transaction concurrency logic allows duplicate payments; they could deliver 500 story points per sprint while introducing security vulnerabilities in the KYC platform. Our Escaped Defects, Change Failure Rate, and MTTR metrics directly measure whether we're achieving the Board's mandate—"no production release increases systemic risk"—because they track what actually matters: how many bugs customers discover, how often our changes break production, and how fast we fix critical issues when they occur.

---

## Part 2: PRISM KPI Governance Design

### PRISM Framework Explained

**PRISM = Predictive Risk Indicator System for Monitoring**

Components:
- **P (Predictive):** Leading indicator; forecasts future risk
- **R (Risk-Aligned):** Maps to specific business risk categories
- **I (Integrated):** Combines multiple data sources
- **S (Systematic):** Governance process, not ad-hoc
- **M (Monitored):** Continuous measurement with escalation procedures

---

### PRISM KPI Definition: "Escaped Defects Rate"

**Governed KPI Name:** **Production Defect Escape Rate (PDER)**

#### Definition
```
PDER = (Customer-reported defects in production) 
       ÷ (Total deployments in time period)
       × 100

Measurement Period: 30-day rolling window
Target Audience: CTO, Chief Compliance Officer, VP Product
Escalation Threshold: > 2 defects/deployment
```

#### Stakeholder Alignment

| Stakeholder | Concern | How PDER Answers It |
|-------------|---------|-------------------|
| **Chief Compliance Officer** | "Are we trending toward unsafe releases?" | PDER trend shows defect introduction rate; 3-month uptrend triggers compliance review |
| **CTO** | "Are our engineering practices working?" | PDER correlates with code review effectiveness, test automation, deployment gate controls |
| **Product Lead** | "Will this release damage customer trust?" | PDER provides risk score for release decision; high PDER = delay release until root causes fixed |
| **Board** | "Can we deploy faster without more risk?" | PDER demonstrates whether increased velocity increases defect escape; data-driven risk assessment |

#### Governance Procedures

**Data Collection:**
- Source: Production incident tracking system (Jira, ServiceNow)
- Definition: Customer-reported bugs (excludes internal findings)
- Time window: Deployment timestamp to bug report date
- Owner: Engineering Manager or QA Lead

**Review Cadence:**
- Weekly: Engineering team reviews PDER trend
- Bi-weekly: CTO reviews KPI with team leads
- Monthly: Compliance Officer reviews KPI in risk dashboard
- Quarterly: Board receives PDER in risk report

**Thresholds & Escalation:**
```
PDER ≤ 1.0     → Green (Acceptable)    → Continue normal operations
       1.0-2.0 → Yellow (Caution)       → Engineering retrospective required
       > 2.0   → Red (High Risk)        → Release freeze, investigation, remediation
```

**Root Cause Analysis (RCA) Trigger:**
When PDER exceeds 1.5 for 2 consecutive weeks:
1. Team identifies common factors (feature area, developer seniority, test coverage gap)
2. Proposes preventive measures (additional code review, test automation, pair programming)
3. Implements changes
4. Re-measures PDER after 2 weeks

#### PRISM Integration with Compliance

**SBP Audit Defensibility:**
- ✓ Precise definition: Defects counted only if customer-reported
- ✓ Verifiable data: Extracted from incident tracking system with audit trail
- ✓ Consistent measurement: Same formula across all teams
- ✓ Historical records: 12-month trend data available
- ✓ Clear ownership: QA Lead assigned; reviewed weekly
- ✓ Documented thresholds: Red/Yellow/Green with escalation procedures
- ✓ Governance logs: Every decision to release despite high PDER documented

**Regulatory Report:** Monthly compliance report includes PDER trend with commentary on any exceedances.

---

## Part 3: Failure Modes & Metric Abuse

### Scenario: Change Failure Rate (CFR) Gaming

**Assumption:** CFR is selected as governed KPI. Team improves metric without improving system safety.

#### Gaming Strategy 1: Reduce Deployment Frequency

**Attack:**
```
Measurement: CFR = (Failed + Rollback + Hotfix) ÷ Total Deployments

Old Behavior:
  50 deployments/month
  5 failures = 10% CFR

Gaming Strategy:
  Bundle changes; deploy only 10 times/month
  Still have same 5 failures BUT
  5 failures ÷ 10 deployments = 50% CFR ... wait, that makes it worse

Actually, Real Gaming:
  Deploy only large, thoroughly tested batches
  Quality looks better (fewer denominator), but...
  Release cycle extends to 2 weeks per deployment
  Mean time to recovery INCREASES (changes larger and riskier)
  Risk window expands (weeks of unreleased code accumulates)
```

**Control 1: Include Lead Time in Dashboard**

Monitor alongside CFR:
- **Lead Time for Change:** Time from code commit to production deployment
- Red flag if CFR improves but Lead Time increases
- Formula: Higher lead time + improved CFR = gaming detected
- **SBP Audit Evidence:** Both metrics must improve together for genuine quality improvement

**Control 2: Normalize by Deployment Size**

```
Adjusted CFR = Failures ÷ (Deployments × Average Lines Changed)

This prevents: Bundling large changes into fewer deployments
Detects: When CFR improves only because deployments become larger/riskier
```

---

#### Gaming Strategy 2: Classify Failures Differently

**Attack:**
```
Definition: CFR = (Failed + Rollback + Hotfix) ÷ Total Deployments

Team's Gaming:
  Real incident: Trading system displays wrong balance
  Team classifies as: "UI rendering issue, not a deployment failure"
  Classification: Bug fix in next deployment, not a failure of this one
  
Reality:
  - System released with defect to 1000 customers
  - Customer trades based on wrong balance
  - Compliance incident reported to SBP
  - But metric looks clean!
```

**Control 2: Integrate with Incident Severity Weighting**

```
Weighted CFR = (Failed×Critical + Rollback×High + Hotfix×Medium) 
               ÷ Total Deployments

Weight by:
  Critical (system unavailable, data loss): Weight = 1.0
  High (feature degraded, customer impact): Weight = 0.7
  Medium (minor issue, limited impact): Weight = 0.3

This prevents:
  Classifying critical incidents as minor
  Teams are incentivized to fix root causes, not hide incidents
```

---

### Scenario: False Confidence with Healthy CFR

**Situation:** CFR looks healthy (8%), yet a SEV-1 incident occurs.

**What CFR Could Not See:**

CFR measures: "Do deployments break things?"  
CFR cannot measure: "Are we testing the right things?"

```
Example Incident:
  KYC Platform SEV-1: Duplicate customer verification
  
  CFR metrics:
    ✓ Deployments had < 5% failure rate (GREEN)
    ✓ No rollbacks (GREEN)
    ✓ No hotfixes on KYC changes (GREEN)
  
  What happened:
    Code review passed (change looked fine)
    Unit tests passed (module-level tests OK)
    Integration tests passed (systems connected correctly)
    Load tests passed (system handles traffic)
    ✗ Edge case not tested: Concurrent verification requests
    
  Root cause:
    Two verification requests arrive simultaneously
    Race condition: Both query sees unverified status
    Both mark customer as verified
    Result: Customer verified twice, compliance violation
    
  CFR was healthy because:
    - No deployment actually failed
    - System did accept and process changes
    - Tests that existed passed perfectly
    - The hidden test gap (concurrency) not captured by CFR
```

**Supporting Metric to Monitor Alongside CFR:**

#### **Metric: Test Coverage by Risk Category**

```
Risk-Weighted Test Coverage = 
  (Test cases for critical functions / Total critical functions) × 100%

Apply to:
  Critical: Payment logic, KYC verification, authentication
  High: Order processing, inventory, reporting
  Medium: UI, non-critical features

Example:
  KYC Verification Function:
    Line coverage: 95% (CFR happy)
    ✓ Sequential happy path tested
    ✓ Error cases tested
    ✗ Concurrency edge cases NOT tested
    
  Test Coverage Score: 95% (metrics says "good")
  Risk-Weighted Score: 60% (not testing critical concurrent scenarios)
  
  Alerts when:
    Risk-Weighted Coverage < 80% for critical functions
    Even if line coverage is high
```

---

## Part 4: Metric Governance Checklist for SBP Compliance

**For all shortlisted metrics, verify SBP audit readiness:**

| Criterion | Requirement | PDER | CFR | MTTR |
|-----------|-------------|------|-----|------|
| Precise Definition | Unambiguous calculation formula | ✓ | ✓ | ✓ |
| Verifiable Data | System-generated, audit trail | ✓ | ✓ | ✓ |
| Consistent Measurement | Same method across all teams | ✓ | ✓ | ✓ |
| Historical Records | 12+ month trend data | ✓ | ✓ | ✓ |
| Clear Ownership | Named owner, review cadence | ✓ | ✓ | ✓ |
| Documented Thresholds | Green/Yellow/Red with escalation | ✓ | ✓ | ✓ |
| Manipulation Detection | Controls against gaming | ✓ | ✓ | ✓ |
| Supporting Metrics | Prevents false confidence | ✓ | ✓ | ✓ |

---

## CONCLUSION

**Summary of Metric Governance Framework:**

1. **CRISP Shortlisting** selected 3 metrics that directly measure production risk:
   - Escaped Defects (leading indicator of quality)
   - Change Failure Rate (indicator of stability)
   - Mean Time to Recovery (operational resilience)

2. **PRISM KPI Governance** for Escaped Defects includes:
   - Precise definition with data source
   - Weekly/Monthly review cadence
   - Clear thresholds with escalation procedures
   - Controls against gaming and false confidence

3. **Regulatory Alignment** ensures metrics survive SBP compliance audits:
   - Objective, verifiable data
   - Consistent measurement across teams
   - Documented governance procedures
   - Risk-weighted with supporting indicators

This framework enables the Chief Compliance Officer to answer: **"What KPI tells me we are trending toward unsafe releases, not just reacting after incidents?"**

**Answer:** A combination of Escaped Defects (predicts), Change Failure Rate (detects), and MTTR (recovers). Together, they provide predictive risk visibility aligned with regulatory requirements.

---

**Report Prepared By:** Engineering Leadership Team  
**For:** State Bank of Pakistan (SBP) Compliance Review  
**Effective Date:** February 19, 2026
