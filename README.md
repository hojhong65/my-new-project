# my-new-project
Building AI course project
<!-- This is the markdown template for the final project of the Building AI course, 
created by Reaktor Innovations and University of Helsinki. 
Copy the template, paste it to your GitHub README and edit! -->

# Project Title

Final project for the Building AI course

## Summary

It is a company-wide workflow automation project designed to have AI agents handle Solbit's repetitive, standardized administrative tasks first, allowing employees to focus on review, approval, and exception handling. "Building AI course project"

The project consists of five modules built on a single, unified data and AI platform:

1. AI Personal Assistant: Classifies and summarizes emails, extracts to-dos with reminders, and drafts replies and reports.

2. AI Customer Service: Integrates with the website and CSR¹ system to handle initial sales and service inquiries and route them to the appropriate representatives.

3. Sales Activity Support: Organizes leads, prepares meeting materials, drafts proposals and quotes, and sends follow-up reminders.

4. Billing, Collection & Cash Flow Management: Tracks accounts receivable (AR)², matches incoming payments, drafts payment reminder emails, and forecasts cash flow.

5. Automated Maintenance Invoicing: Generates recurring tax invoices based on contract terms and issues them upon approval.

The core principle is "AI drafts, humans confirm" (Human-in-the-loop)³.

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
As Generative AI¹ and business system integration technologies (such as APIs² and MCP³) mature, SMEs⁴ can now adopt enterprise-grade workflow automation at a low cost. In particular, because cash flow and accounts receivable (AR)⁵ management are directly tied to an SME's survival, the impact of automation goes beyond cost reduction—it translates directly into operational stability.

## How is it used?

The SS Project operates directly within the tools your team already uses—such as email, messenger, CSR (Customer Service Request) systems, and accounting software—following a human-in-the-loop workflow where employees review and approve AI-generated outputs. Rather than forcing your team to learn yet another new program, the goal is to seamlessly embed an "AI coworker" into your existing workflows.

Who Uses It and WhenUserUse CaseWhat AI DoesWhat Humans DoCEOs & ExecutivesRight after arriving at work, while on the moveMorning briefings covering emails, schedules, accounts receivable (AR), and cash balancesSet priorities, approve replies to key emailsSales RepresentativesBefore/after meetings, upon quote requestsSummarize customer history, draft proposals/quotes, send follow-up remindersRefine content, build customer relationshipsTech Support & Service StaffUpon receiving a CSR inquiryCategorize inquiries, search similar cases, draft responses, create ticketsMake technical judgments, finalize responsesFinance & Admin StaffWeekly collection checks, monthly invoicingDraft invoices, match payments, generate AR reports, forecast cash flowApprove and issue invoices, handle exceptionsCustomersWhen submitting website or CSR inquiriesProvide 24/7 initial responses, confirm receipt, share progress updatesRequest direct communication with a representative when needed



Images will make your README look nice!
Once you upload an image to your repository, you can link link to it like this (replace the URL with file path, if you've uploaded an image to Github.)
![Cat](https://upload.wikimedia.org/wikipedia/commons/5/5e/Sleeping_cat_on_her_back.jpg)

If you need to resize images, you have to use an HTML tag, like this:
<img src="https://upload.wikimedia.org/wikipedia/commons/5/5e/Sleeping_cat_on_her_back.jpg" width="300">

This is how you create code examples:
```
def main():
   countries = ['Denmark', 'Finland', 'Iceland', 'Norway', 'Sweden']
   pop = [5615000, 5439000, 324000, 5080000, 9609000]   # not actually needed in this exercise...
   fishers = [1891, 2652, 3800, 11611, 1757]

   totPop = sum(pop)
   totFish = sum(fishers)

   # write your solution here

   for i in range(len(countries)):
      print("%s %.2f%%" % (countries[i], 100.0))    # current just prints 100%

main()
```


## Data sources and AI methods
Where does your data come from? Do you collect it yourself or do you use data collected by someone else?
If you need to use links, here's an example:
[Twitter API](https://developer.twitter.com/en/docs)

| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |

## Challenges

What does your project _not_ solve? Which limitations and ethical considerations should be taken into account when deploying a solution like this?

## What next?

How could your project grow and become something even more? What kind of skills, what kind of assistance would you  need to move on? 


## Acknowledgments

* list here the sources of inspiration 
* do not use code, images, data etc. from others without permission
* when you have permission to use other people's materials, always mention the original creator and the open source / Creative Commons licence they've used
  <br>For example: [Sleeping Cat on Her Back by Umberto Salvagnin](https://commons.wikimedia.org/wiki/File:Sleeping_cat_on_her_back.jpg#filelinks) / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
* etc
