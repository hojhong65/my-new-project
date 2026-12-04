# my-new-project
Building AI course project
<!-- This is the markdown template for the final project of the Building AI course, 
created by Reaktor Innovations and University of Helsinki. 
Copy the template, paste it to your GitHub README and edit! -->

# SS Project

Final project for the Building AI course

## Summary

It is a company-wide workflow automation project designed to have AI agents handle Solbit's repetitive, standardized administrative tasks first, allowing employees to focus on review, approval, and exception handling. "Building AI course project"

The project consists of five modules built on a single, unified data and AI platform:

1. AI Personal Assistant: Classifies and summarizes emails, extracts to-dos with reminders, and drafts replies and reports.

2. AI Customer Service: Integrates with the website and CSR system to handle initial sales and service inquiries and route them to the appropriate representatives.

3. Sales Activity Support: Organizes leads, prepares meeting materials, drafts proposals and quotes, and sends follow-up reminders.

4. Billing, Collection & Cash Flow Management: Tracks accounts receivable (AR), matches incoming payments, drafts payment reminder emails, and forecasts cash flow.

5. Automated Maintenance Invoicing: Generates recurring tax invoices based on contract terms and issues them upon approval.

The core principle is "AI drafts, humans confirm" (Human-in-the-loop).

<img src="https://github.com/hojhong65/my-new-project/blob/main/MainDashboard.png">

## Background

While a significant portion of Solbit’s administrative tasks repeat daily, weekly, and monthly in the same format, employees still handle them manually across multiple systems. The SS Project is an initiative designed to eliminate this "repetitive busywork," enabling key talent to dedicate more time to clients and core business growth.

Key Problems to Solve

* Information Overload: Tasks are scattered across emails, messengers, CSR systems, and Excel spreadsheets, making it easy for critical requests or deadlines to get buried.

* Delayed Customer Response: Initial responses to website and CSR inquiries are delayed outside business hours or when staff are unavailable, while agents repeatedly answer the same types of questions.

* Missed Sales Opportunities: Leads and follow-up schedules rely on individual memory and personal notes, causing potential opportunities to slip through the cracks.

* Manual Financial Operations: Monthly tasks—such as invoicing, payment verification, accounts receivable tracking, and cash flow statement updates—are cross-checked manually in Excel, creating risks of errors and omissions.

* Recurring Billing Burden: Even though maintenance contracts have fixed amounts, billing cycles, and clients, staff must manually check contracts and issue invoices one by one every month.

How Common and Frequent It Is
These challenges are not unique to SolBit; they are shared by most small and medium-sized IT and service companies with lean administrative teams. Organizing emails and to-dos happens daily, responding to customer inquiries occurs constantly, reconciling billing and collections takes place weekly, and issuing maintenance invoices alongside reviewing cash flow repeats monthly. High frequency and standardized formats make these tasks ideal candidates for automation.

Personal Motivation
As a business leader, I do not want the company's growth to be bottlenecked by administrative overhead that forces us to simply hire more staff. By cutting down the time spent on repetitive tasks, the same team can serve more customers faster, while members focus on work requiring human judgment and relationship-building.

Why It Is Important and Compelling
As Generative AI and business system integration technologies (such as APIs and MCP) mature, SMEs can now adopt enterprise-grade workflow automation at a low cost. In particular, because cash flow and accounts receivable (AR) management are directly tied to an SME's survival, the impact of automation goes beyond cost reduction—it translates directly into operational stability.

## How is it used?

The SS Project operates directly within the tools your team already uses—such as email, messenger, CSR (Customer Service Request) systems, and accounting software—following a human-in-the-loop workflow where employees review and approve AI-generated outputs. Rather than forcing your team to learn yet another new program, the goal is to seamlessly embed an "AI coworker" into your existing workflows.

### Who Uses It and When
<img src="https://github.com/hojhong65/my-new-project/blob/main/SS%20Project%20image.png">

Perspectives of Impacted Stakeholders
* Employees: While repetitive tasks decrease, anxiety over whether "AI will replace my job" may arise. You must clarify from the outset that the goal of automation is not workforce reduction, but task reallocation and upskilling, and jointly decide how to utilize the saved time.
* Customers: They welcome fast responses, but trust can erode if they do not realize they are interacting with an AI. Clearly disclose that the response is AI-generated and guarantee an option to connect with a human representative at any time.
* Finance & Admin Staff: In tasks involving invoices and money, the cost of a single mistake is high. AI should only provide drafts and supporting data, while final execution—such as issuing invoices or transferring funds—must always require human approval.
* Partners & Vendors: Automated dunning emails or notices can damage relationships if they feel robotic, so the person in charge must be able to adjust the tone and sending schedule.
* Executives: In exchange for near-real-time business metrics, leadership must establish a governance framework for data security and accountability regarding AI errors.
* Dunning Emails: Formal reminders or notices sent to customers or clients to collect overdue payments.
* Governance Framework: A structured system of rules, policies, and accountability used to manage risks, security, and decision-making within an organization.

This is how you create code examples:
```
import pandas as pd
from datetime import date
from rapidfuzz import process, fuzz

# 1) 유지보수 계약 마스터 (가상 데이터)
contracts = pd.DataFrame({
    "customer": ["(주)한빛테크", "대성정밀", "미래로지스"],
    "monthly_fee": [1_100_000, 550_000, 2_200_000],
    "cycle": ["monthly", "quarterly", "monthly"],
    "start": ["2025-01-01", "2025-03-01", "2026-06-01"],
    "end":   ["2027-12-31", "2026-12-31", "2027-05-31"],
})

today = date(2026, 12, 1)

def is_due(row):
    start, end = pd.to_datetime(row.start).date(), pd.to_datetime(row.end).date()
    if not (start <= today <= end):
        return False
    if row.cycle == "monthly":
        return True
    months = (today.year - start.year) * 12 + today.month - start.month
    return months % 3 == 0  # quarterly

due = contracts[contracts.apply(is_due, axis=1)].copy()
due["supply"] = due.monthly_fee.where(due.cycle == "monthly", due.monthly_fee * 3)
due["vat"] = (due.supply * 0.1).round()
print("이번 달 계산서 초안 (승인 대기):")
print(due[["customer", "supply", "vat"]])

# 2) 은행 입금 내역과 거래처 퍼지 매칭
deposits = ["한빛테크", "미래로지스틱스", "김대성"]
for name in deposits:
    match, score, _ = process.extractOne(name, contracts.customer, scorer=fuzz.WRatio)
    status = "자동 매칭" if score >= 85 else "담당자 확인 필요"
    print(f"{name} -> {match} ({score:.0f}점, {status})")
```

## Data sources and AI methods
Rather than generating new data, the SS Project connects and utilizes SolBit's existing operational data. Consequently, its success depends more on data connectivity and quality—particularly the accuracy of contract and client master data—than on the AI model itself.

### Data Sources
<img src="https://github.com/hojhong65/my-new-project/blob/main/Data%20Source.png">

### AI Techniques to Leverage
<img src="https://github.com/hojhong65/my-new-project/blob/main/AI%20Technique.png">

For structured tasks (such as invoice issuance and payment matching), rules and data integrity matter more than AI, whereas LLMs (Large Language Models) excel at unstructured tasks (such as email and inquiry responses). Blending both approaches in the right places is the core design principle of this project.

## Challenges

The SS Project only reduces repetitive tasks with clear rules; it cannot replace work that requires judgment and accountability. Below are areas the project cannot solve or that require special attention.

* AI Errors (Hallucinations): LLMs (Large Language Models) can generate plausible-sounding but incorrect answers. Pull critical information—such as pricing, contract terms, and technical specifications—only from verified data, and have humans review outbound customer responses for an initial period.
* Dependence on Data Quality: If contract or client data is wrong, automation generates errors faster and at greater scale. Clean up master data before automating.
* Unstructured & Exception Tasks: Contract renegotiations, disputed claims, emotionally charged customer responses, and new-business decisions are out of scope for automation.
* Legal Liability & Regulatory Compliance: Tax invoice issuance, personal data handling, and sending customer data to external AI services must align with applicable laws—such as the Personal Information Protection Act and Value-Added Tax Act—and customer contract terms. Final legal liability rests with the company and the person in charge.
* Security: Because AI accesses email, accounting, and banking data, establish policies for access permissions, access logs, and data storage locations.
* System Integration Constraints: If legacy CSR, ERP (Enterprise Resource Planning), or accounting systems lack APIs (Application Programming Interfaces), integration becomes difficult or costly.
* Organizational Change Management: Even strong tools fail if staff do not adopt them. Shifting workflows and training people can prove harder than the technology itself.
* Costs & Maintenance: AI service fees, integration development costs, and ongoing prompt and rule maintenance apply, so measure impact by module to set investment priorities.
* Limits of Cash Flow Forecasting: Forecasts rely on past patterns and cannot capture exceptional events such as large wins, customer insolvencies, or macroeconomic shifts.

## What next?

The SS Project starts with low-risk, high-impact tasks and expands into subsequent areas only as the results of each phase are verified. If a phase fails to pass its stage gate, the project does not advance to the next step.
<img src="https://github.com/hojhong65/my-new-project/blob/main/What%20Next.png">

## Acknowledgments

* "Building AI" Course (University of Helsinki & MinnaLearn): Inspired the structure and problem-definition approach of this proposal. Available at buildingai.elementsofai.com.
* pandas (BSD 3-Clause License): Used for processing contract and billing data in the demo. Information at pandas.pydata.org.
* RapidFuzz (MIT License): Used for fuzzy matching of depositor names to client accounts in the demo. Repository at github.com/rapidfuzz/RapidFuzz.
* Model Context Protocol (MCP) (Anthropic Open Standard): Referenced for the method of connecting AI to email, CSR, and accounting systems. Details at modelcontextprotocol.io.
* Large Language Model (LLM) Services: The foundational technology enabling email summarization, inquiry responses, and document drafting.
* SolBit Team Members: Our colleagues whose insights into on-site operational inefficiencies formed the starting point for this project.

All data used in the demo code is entirely fictional and does not contain actual customer information.
