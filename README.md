# Reducing Home Loan Application Delays

**Business analysis case study | Fictional retail bank | Azura May Soe**

## Project overview

Home loan applicants in a property-partner channel waited several days for a meaningful update in this fictional scenario. The branch forwarded applications to Head Office Credit, where files could sit in a shared inbox and be returned for missing documents or inconsistent information. Each return meant more follow-up for branch staff and potentially another review by Credit.

I mapped the current intake process, identified likely causes of delay, and designed a workflow in which the branch checks completeness before routing and owns the first substantive customer update.

**Scope.** One home loan product, one branch, and one property-partner channel. The process begins when the branch receives the application and ends when the branch sends either a consolidated request for information or confirmation that Credit has started review. Credit assessment, lending decisions, loan agreements, and disbursement are outside the project scope.

## Analysis and proposed workflow

| Issue in the scenario | Proposed change |
| --- | --- |
| Credit returns incomplete or inconsistent files | Use one product-specific checklist. Capture income fields and resolve logged discrepancies before routing. |
| Cases wait in a shared inbox with limited visibility | Record receipt time, named branch owner, status, and latest status-change timestamp. Route complete files to a tracked Credit queue. |
| Applicants and property partners call for updates | Send one consolidated information request when intake issues surface. For a complete file, send confirmation once Credit marks it Under Credit Review. Log either message. |

The branch checks whether the required information is present and consistent. Head Office Credit assesses eligibility. The case study documents the needs of applicants, the property partner, branch officers, the branch manager, and Credit analysts.

## Validation and pilot measures

Six must-have requirements (R-01–R-06) map to six user acceptance testing (UAT) cases (UAT-01–UAT-06). The cases cover missing documents, blank income fields, discrepancies, case tracking, and both customer-update paths. All cases are **Not run**.

| Measure | Illustrative pilot target |
| --- | --- |
| Median time to first substantive customer update | Within 1 business day |
| First-pass completeness | At least 90% |
| Median Credit queue wait time | 25% below baseline |
| Applicants who contact the branch before the first substantive update | 30% below baseline |

Validate the root-cause hypotheses and establish a pre-pilot baseline before adopting targets. The case study presents a proposed design and illustrative targets. It contains no implementation results.

## Portfolio files

| File | What it contains |
| --- | --- |
| [Full project report](02.%20home-loan-intake-project-report.pdf) | Project overview, stakeholder needs, as-is and to-be process maps, root-cause analysis, business requirements, UAT cases, and pilot success measures |
| [Five-slide case study](03.%20home-loan-intake-case-study.pdf) | A short overview of the intake problem, proposed workflow, UAT plan, and pilot measures |

## About this case study

I developed this portfolio case study using a fictional retail bank scenario. I mapped the current and proposed intake workflows and developed the business requirements, UAT cases, and pilot success measures.

Please credit Azura May Soe and link to the original project when referencing this work. For permission to reproduce or adapt the materials, please contact me.
