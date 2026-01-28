\# Small Business Administration (SBA) Loan Analysis



\## Overview

This project analyzes \*\*U.S. Small Business Administration (SBA) loan data from 1987–2014\*\* to uncover patterns in loan approvals, disbursements, and repayment outcomes. The analysis includes data cleaning, exploratory analysis, feature importance evaluation, and predictive modeling.  



Key outcomes include:  

\- \*\*XGBoost\*\* achieved the best performance in predicting loan repayment status (ROC-AUC = 0.977, Accuracy = 94%).  

\- Gradient Boosting provided the lowest RMSE for predicting approval amounts.  

\- Critical factors influencing repayment include loan term, bank affiliation, industry type, and approved amounts.  



The study demonstrates how predictive analytics can inform \*\*data-driven lending decisions\*\* and mitigate loan default risks.



---



\## Background

Small businesses are essential for economic growth, job creation, and local development. Many rely on SBA-backed loans for starting, expanding, or recovering from setbacks.  



The SBA guarantees a portion of loans issued by banks, but defaults can lead to losses for lenders and the SBA. Loans are categorized as:  

\- \*\*Paid in Full (PIF)\*\*  

\- \*\*Charged Off (CHGOFF)\*\*  



Analyzing historical SBA data helps identify \*\*risk factors, uncover trends, and build predictive models\*\* for better lending decisions.



---



\## Research Problem

Despite extensive historical data, many lenders rely on \*\*broad rules or manual evaluations\*\*, which can miss subtle patterns. The challenge is to leverage this data to:  



1\. Identify financial, demographic, and temporal factors affecting repayment.  

2\. Predict loan outcomes and key attributes like approval amount and loan term.  

3\. Support proactive, data-driven decision-making in SBA lending.



---



\## Objectives

1\. Explore and describe patterns in the SBA dataset.  

2\. Identify factors influencing loan repayment outcomes.  

3\. Develop classification models to predict whether loans will be \*\*PIF or CHGOFF\*\*.  

4\. Develop regression models to predict \*\*SBA-approved loan amounts\*\*.



---



\## Data Description

\- \*\*Source:\*\* \[SBA loan dataset](https://pengdsci.github.io/datasets)  

\- \*\*Period:\*\* Jan 1987 – Dec 2014  

\- \*\*Observations:\*\* 899,164  

\- \*\*Variables:\*\* 27 (categorical and numerical)  

\- \*\*Target Variable:\*\* `MIS\_Status` (PIF or CHGOFF)  



The dataset includes borrower details, loan information, bank information, and loan performance outcomes.



\*\*Notes:\*\*  

\- Data may contain historical formatting inconsistencies.  

\- Loans included are issued under SBA guarantee programs with eligibility criteria.



---



\## Variable Summary



| Variable Name   | Data Type | Description |

|-----------------|-----------|-------------|

| LoanNr\_ChkDgt   | Text      | Loan Identifier (Primary Key) |

| Name            | Text      | Borrower Name |

| City            | Text      | Borrower City |

| State           | Text      | Borrower State |

| Zip             | Text      | Borrower Zip Code |

| Bank            | Text      | Bank Name |

| BankState       | Text      | Bank State |

| NAICS           | Text      | Industry Classification (NAICS code) |

| ApprovalDate    | Date      | Date SBA Commitment Issued |

| ApprovalFY      | Text      | Fiscal Year of Commitment |

| Term            | Number    | Loan Term (months) |

| NoEmp           | Number    | Number of Business Employees |

| NewExist        | Text      | 1 = Existing, 2 = New Business |

| CreateJob       | Number    | Number of Jobs Created |

| RetainedJob     | Number    | Number of Jobs Retained |

| FranchiseCode   | Text      | Franchise Code (00000 or 00001 = No Franchise) |

| UrbanRural      | Text      | 1 = Urban, 2 = Rural, 0 = Undefined |

| RevLineCr       | Text      | Revolving Line of Credit (Y = Yes) |

| LowDoc          | Text      | LowDoc Loan Program (Y/N) |

| ChgOffDate      | Date      | Loan Charged Off Date |

| DisbursementDate| Date      | Loan Disbursement Date |

| DisbursementGross | Currency | Amount Disbursed |

| BalanceGross    | Currency | Gross Outstanding Balance |

| MIS\_Status      | Text      | Loan Status (PIF or CHGOFF) |

| ChgOffPrinGr    | Currency  | Charged-Off Amount |

| GrAppv          | Currency  | Gross Loan Amount Approved |

| SBA\_Appv        | Currency  | SBA Guaranteed Approved Amount |



---



\## Project Highlights

\- \*\*Data Cleaning:\*\* Handling missing values, inconsistencies, and formatting issues.  

\- \*\*Exploratory Analysis:\*\* Trends by year, industry, and state; distribution of loan outcomes.  

\- \*\*Predictive Modeling:\*\* Classification (PIF vs CHGOFF) and regression (loan amounts) using machine learning.  

\- \*\*Feature Importance:\*\* Identified key drivers of loan repayment.  



---



\## Usage

Clone the repository and run the Jupyter notebooks to reproduce the analysis and models. Ensure the dataset is placed in the correct directory as referenced in the notebooks.



```bash

git clone <repository-url>

cd sba-analysis



