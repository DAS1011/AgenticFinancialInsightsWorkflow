### 1. Project Overview

This project demonstrates an agentic financial analysis workflow using Amazon Bedrock with deepseek.v3.2 foundational model.

The objective is to generate a plan, analyze synthetic financial transactions, categorize income and expenses, calculate financial Key Performance Indicators (KPIs), generate a monthly financial summary, and identify potential errors and improvements.

The goal is not to build a fully automated system, but to clearly document each reasoning stage and show how an AI model can support financial analysis in a step-by-step process. 

The project agentic workflow follows five stages:

PLAN → ACT → OBSERVE → SUMMARIZE → REFLECT

### 2. Project Folder Structure, Team Members and Responsibilities

The project is organized into a main folder named AgenticFinancialWorkflow.

data/ contains the synthetic financial transaction dataset (transactions.csv).

outputs/ stores the generated files from all five stages of the workflow, including plan.json, categorized.json, kpis_ai_output.json, kpis.json, summary.txt, and reflection.txt

prompts/ contains the draft transaction categorization prompt and plan prompt.

workflow.ipynb contains Python code for interacting with Amazon Bedrock and data validation.

README.md documents the project objective, architecture, dataset, prompts, team responsibilities, and lessons learned. 

/AgenticFinancialWorkflow

    data/
      - transactions.csv
      
    outputs/
      - plan.json 
      - categorized.json 
      - kpis_ai_output.json
      - kpis.json 
      - summary.txt 
      - reflection.txt 
      
    prompts/
      - draft_categorization_prompt.txt 
      - plan_final_prompt 
      
    README.md
    workflow.ipynb 
    
***Team Roles***:

Team Member: Agranil Das

This project is completed individually. I am responsible for the following roles:

Prompt Engineer: Agranil Das

Designs and refines prompts for the five agentic stages.

Data Engineer: Agranil Das

Prepares the dataset, manages files, and validates JSON outputs.

Financial Analyst: Agranil Das

Verifies KPI calculations, interprets results, and documents financial insights.

### 3. Dataset

The project uses transactions.csv, a synthetic dataset containing 27 financial transactions representing a fictional individual's financial activity during October 2026.

The dataset contains four fields:
date (datetime), merchant (String), amount (float), description (String)

date: records when the transaction occurred. Used to identify the reporting period and organize transactions chronologically.
merchant: identifies the business, organization, or income source associated with the transaction.
amount: represents the monetary value of transactions in USD. 
Positive amounts represent income, and negative amounts represent expenses.
description: provides additional information about the transaction. Helps the LLM identify the appropriate financial category.

Synthetic data is used to avoid exposing sensitive financial information.

### 4. Model and Region Selection

Amazon Bedrock Model: DeepSeek V3.2
Model ID: deepseek.v3.2
Bedrock Region: us-east-2


### 5. AWS Architecture and Tools

The project uses:

Amazon Bedrock Runtime: Provides access to a foundation model for financial analysis.

AWS IAM / Access Management: Controls authorized access to AWS services.

Python and Pandas: Load financial data, process transactions, and validate calculations.

JupyterLab: Provides the environment for executing Python code.


### 6. Agentic Workflow 

PLAN

Generate a structured five-step financial analysis plan using Amazon Bedrock.

Output: outputs/plan.json

ACT

Categorize transactions into Shopping, Dining, Utilities, Income, or Other.

Output: outputs/categorized.json

OBSERVE

Calculate total spending, total income, top three merchants by spending, and average expense amount.

Output: outputs/kpis.json

SUMMARIZE

Generate a financial summary containing no more than 100 words.

Output: outputs/summary.txt

REFLECT

Evaluate the previous outputs, identify at least two potential errors, and suggest improvements.

Output: outputs/reflection.txt




### Phase 2: Plan Stage - Plan Prompt  
```
You are a financial analysis agent.

Given transaction data (date, merchant, amount, description),
outline a clear 5-step plan to analyze this month's financial
activity. Output your plan in JSON format.

The plan must:
- Include data validation.
- Categorize transactions into Shopping, Dining, Utilities,
  Income, or Other only.
- Calculate total spending, total income, top 3 merchants
  by spending, and average expense amount.
- Generate a financial summary of no more than 100 words.
- Review results, identify at least two potential errors,
  and suggest improvements.
  
Transaction data:
{transactions}

Include exactly five steps. Do not perform any calculations. 
```
### Phase 2: Plan Stage - Plan Prompt Explanation
This was the initial plan prompt. It asks to outline a clear 5-step plan to analyse the financial activity. But the problem with the prompt was that it did not ask to outline a agentic workflow that follows the agentic reasoning pattern PLAN -> ACT -> OBSERVE -> SUMMARIZE -> REFLECT. It was reflected on the output as it did not name the steps as Plan, Act, Observe, Summarize, or Reflect. End goal of RISEN framework was missing from the prompt.   

### Phase 2: Plan Stage - Plan Prompt Revised
```
You are a financial analysis agent.

Given transaction data (date, merchant, amount, description),
outline a clear 5-step analysis workflow that follows the agentic reasoning pattern:
- Plan → Act → Observe → Summarize → Reflect to analyze this month's financial
activity. Output your plan in JSON format.

The plan must:
- Include data validation.
- Categorize transactions into Shopping, Dining, Utilities,
  Income, or Other only.
- Calculate total spending, total income, top 3 merchants
  by spending, and average expense amount.
- Generate a financial summary of no more than 100 words.
- Review results, identify at least two potential errors,
  and suggest improvements.
  
Transaction data:
{transactions}

Include exactly five steps. Do not perform any calculations. 
```
### Phase 2: Plan Stage - Plan Prompt Revised Explanation
This was the revised plan prompt. It was a improvement from the initial prompt since this time, it was asked to outline a clear 5-step analysis workflow that follows the agentic reasoning pattern: Plan → Act → Observe → Summarize → Reflect to analyze financial
activity. The instructions include steps. The prompt includes constraints. The output this time includes all the phases name but problem was as mentioned by Professor Ali Raza in the phase 2's feedback that json schema did need have same keys everytime you run it, so plan prompt was changed again in the final phase. The reason the prompt is not too good because End goal of RISEN is missing from the prompt.      

### Phase 2: Act Stage - Categorization draft 
```
You are a financial analysis agent responsible for categorizing financial transactions during the ACT stage.

Using the analysis plan generated during the PLAN stage and the synthetic financial transaction dataset containing four fields (date, merchant, amount, and description), categorize each transaction into exactly one of the following five categories: Shopping, Dining, Utilities, Income, or Other.

Categorization Rules

Shopping: Purchases of goods, groceries, clothing, and household products.

Dining: Restaurant meals, coffee shops, and prepared food purchases.

Utilities: Electricity, water, gas, internet, and other utility bills.

Income: Money received from employment, freelance work, or other income sources.

Other: Transactions that do not fit the above categories, including rent, transportation, subscriptions, and miscellaneous expenses.

Instructions

Follow the transaction categorization guidance in the provided analysis plan, while prioritizing the five predefined categories.

Use the merchant name, transaction description, and amount to determine the most appropriate category.

Positive amounts represent income, while negative amounts represent expenses. Use the transaction description to confirm the nature of each transaction rather than relying only on its sign.

Assign exactly one of the five predefined categories to each transaction.

If a transaction is ambiguous, use the description and merchant information to select the most appropriate category. If insufficient information is available, classify it as Other rather than inventing details.

Preserve the original date, merchant, and amount values without modification.

Do not add, remove, reorder, or duplicate transactions.

Ensure that the number of categorized transactions equals the number of input transactions.

Do not calculate financial KPIs or generate financial summaries during this stage.

Required Output Format

Return only valid JSON using the following structure:

{
  "categorized": [
    {
      "date": "",
      "merchant": "",
      "amount": 0,
      "category": ""
    }
  ]
}

Each transaction must contain exactly four fields: date, merchant, amount, and category.

The amount field must remain numeric, and the category field must contain exactly one of the five allowed category names.

Input

Analysis Plan:

[Insert contents of plan.json]

Transaction Data:

[Insert transaction records from transactions.csv]

Output Constraints

Return only a single valid JSON object containing the categorized array. Include every input transaction exactly once. Do not include Markdown formatting, code fences, comments, or additional explanations outside the JSON.
```

### Final phase: Plan Stage - Revised Plan Prompt Based on Phase 2 Feedback  
```
You are a financial analysis agent.

Given transaction data (date, merchant, amount, description),
outline a clear 5-step analysis workflow that follows the agentic reasoning pattern:
- Plan → Act → Observe → Summarize → Reflect to analyze this month's financial
activity. Output your plan in JSON format.

The plan must:
- Include data validation.
- Categorize transactions into Shopping, Dining, Utilities,
  Income, or Other only.
- Calculate total spending, total income, top 3 merchants
  by spending, and average expense amount.
- Generate a financial summary of no more than 100 words.
- Review results, identify at least two potential errors,
  and suggest improvements.
  
Transaction data:
{transactions}

Return only valid JSON using this structure:

{{
    "workflow": [
        {{
            "step": 1, 
            "phase": "Plan", 
            "action": "..."
        }},
        {{
            "step": 2, 
            "phase": "Act", 
            "action": "..."
        }},
        {{
            "step": 3, 
            "phase": "Observe", 
            "action": "..."
        }},
        {{
            "step": 4, 
            "phase": "Summarize", 
            "action": "..."
        }},
        {{
            "step": 5, 
            "phase": "Reflect", 
            "action": "..."
        }}
    ]
}}

Describe only the tasks that will be performed during each stage. Ensure each stage has a distinct responsibility. Act Stage should not do any calculations, only categorize. 
Do not execute the workflow, calculate financial figures, generate a financial summary, or perform the reflection. 
Do not include any transaction specific numerical results. Include exactly five steps.
```
### Final phase: Plan Stage - Revised Plan Prompt Based on Phase 2 Feedback Explanation

This is the final plan prompt that was modified based on phase 2 feedback. The prompt follows RISEN framework. This time, it include the End goal of RISEN. The prompt asks to return only valid JSON using the specified structure. Also Narrowing is more detailed now by asking to not perform any calculations and to not include any results. 

### Final phase: Act Stage - Categorization prompt 
```
You are a financial analysis agent responsible for categorizing financial transactions during the ACT stage.

Using the analysis plan generated during the PLAN stage and the synthetic financial transaction dataset containing four fields (date, merchant, amount, and description), categorize each transaction into exactly one of the following five categories: Shopping, Dining, Utilities, Income, or Other.

Categorization Rules

Shopping: Purchases of goods, groceries, clothing, and household products.

Dining: Restaurant meals, coffee shops, and prepared food purchases.

Utilities: Electricity, water, gas, internet, and other utility bills.

Income: Money received from employment, freelance work, or other income sources.

Other: Transactions that do not fit the above categories, including rent, transportation, subscriptions, and miscellaneous expenses.

Instructions

Follow the transaction categorization guidance in the provided analysis plan, while prioritizing the five predefined categories.

Use the merchant name, transaction description, and amount to determine the most appropriate category.
Positive amounts represent income, while negative amounts represent expenses. Use the transaction description to confirm the nature of each transaction rather than relying only on its sign.

Assign exactly one of the five predefined categories to each transaction.

If a transaction is ambiguous, use the description and merchant information to select the most appropriate category. If insufficient information is available, classify it as Other rather than inventing details.

Preserve the original date, merchant, and amount values without modification.

Do not add, remove, reorder, or duplicate transactions.

Ensure that the number of categorized transactions equals the number of input transactions.

Do not calculate financial KPIs or generate financial summaries during this stage.

Required Output Format

Return only valid JSON using the following structure:

{{
  "categorized": [
    {{
      "date": "",
      "merchant": "",
      "amount": 0,
      "category": ""
    }}
  ]
}}

Each transaction must contain exactly four fields: date, merchant, amount, and category.

The amount field must remain numeric, and the category field must contain exactly one of the five allowed category names.

Input

Analysis Plan:

{plan_data}

Transaction Data:

{transactions}

Output Constraints

Return only a single valid JSON object containing the categorized array. Include every input transaction exactly once. Do not include Markdown formatting, code fences, comments, or additional explanations outside the JSON.
```
### Final Phase: Observe Stage - KPIs Prompt
```
You are a financial analysis agent responsible for
computing financial KPIs during the OBSERVE stage.

Using the categorized financial transactions provided,
calculate the following four KPIs:

1. Total Spending: Sum the absolute values of all negative
   transaction amounts. Report spending as a positive number.

2. Total Income: Sum all positive transaction amounts.

3. Top 3 Merchants: Identify the three merchants with the
   highest total spending. Aggregate multiple expense
   transactions from the same merchant. Exclude income sources.
   Rank merchants from highest to lowest total spending.

4. Average Expense Amount: Divide total spending by the
   number of expense transactions.

Round monetary results to two decimal places. Leave the trailing zero (eg. 34.40)

Categorized Transactions:
{json.dumps(categorized_data, indent=2)}

Return only valid JSON using this structure:

{{
    "kpis": {{
        "total_spend": 0,
        "total_income": 0,
        "top_merchants": [],
        "average_expense": 0
    }}
}}

The top_merchants field must contain an array of exactly
three merchant names, ordered by total spending.

Do not include Markdown formatting or explanations.
```
### Final Phase: Observe Stage - KPIs Prompt Revised
```
You are a financial analysis agent responsible for
computing financial KPIs during the OBSERVE stage.

Using the categorized financial transactions provided,
calculate the following four KPIs:

1. Total Spending: Sum the absolute values of all negative
   transaction amounts. Report spending as a positive number.

2. Total Income: Sum all positive transaction amounts.

3. Top 3 Merchants: Identify the three merchants with the
   highest total spending. Aggregate multiple expense
   transactions from the same merchant. Exclude income sources.
   Rank merchants from highest to lowest total spending.

4. Average Expense Amount: Divide total spending by the
   number of expense transactions.

Round monetary results to two decimal places. Leave the trailing zero (eg. 34.40)

Categorized Transactions:
{json.dumps(categorized_data, indent=2)}

Return only valid JSON using this structure:

{{
    "kpis": {{
        "total_spend": 0,
        "total_income": 0,
        "top_merchants": [],
        "average_expense": 0
    }}
}}

The top_merchants field must contain an array of exactly
three merchant names, ordered by total spending. Do not include Markdown formatting or explanations. 
Double check the total_spend, total_income, top_merchants, and average_expense before generating to make sure output is correct.
```
The difference from the last kpis prompt is that here I ask the model to double check all the KPIs calculation. The output was still incorrect. Therefore, I used verified kpis calculated using pandas for kpis.json. The AI output was stored in kpis_ai_output.json. 

### Final Phase: Summarize Stage - Summary Prompt
```
You are a financial analysis agent responsible for
writing a short (maximum 100 words) financial summary describing this month’s spending and income by using the provided categorized transactions and KPIs.
The summary must:
  1. Highlight major spending categories
  2. Mention total income and total spend
  3. Identify the top three merchants
  4. Provide a meaningful insight into the overall
     financial activity for October 2026.
  
Categorized Transactions:
{json.dumps(categorized_data, indent=4)}

Kpis:
{json.dumps(verified_kpis, indent=4)}

Produce a concise, readable, and professional monthly financial summary that helps the reader 
understand income, spending patterns, and overall financial activity.

Return only the financial summary in plain text, without JSON, Markdown formatting, or additional commentary.
Use only the provided data and KPIs. Do not invent financial information or calculations. Do not make unsupported claims.
```
### Final Phase: Reflect Stage - Reflection Prompt
```
You are a financial analysis agent responsible for critically
evaluating an agentic financial insights workflow during the
REFLECT stage. 

The PLAN, ACT, OBSERVE, and SUMMARIZE stages of the agentic financial insights workflow have been completed. 
Your task is to perform the REFLECT stage by critically reviewing your previous prompts, outputs, and financial results.

Review the provided transaction dataset, original and revised
prompts, AI-generated outputs, verified KPIs, and financial
summary to evaluate the accuracy, consistency, and reliability
of the financial analysis workflow.

1. Review the original transactions and categorized output.
   Identify any incorrect or questionable categories and
   explain why they may be inaccurate or ambiguous.

2. Identify at least two potential weaknesses or errors in
   the workflow. Examine KPI calculation errors and
   inconsistencies by comparing the original and revised
   AI-generated results with the Python-verified KPIs.

3. Suggest specific improvements to the categorization
   rules to improve transaction classification accuracy.

4. Recommend specific modifications to the KPI prompts
   to improve calculation accuracy and consistency.

5. Evaluate the PLAN stage outputs and determine whether
   the prompt revisions improved JSON structure and
   workflow consistency.

6. Review the financial summary for numerical accuracy,
   consistency with verified KPIs, and unsupported
   financial conclusions.

7. For each identified issue, explain the supporting
   evidence, why it may be a problem, and how the
   workflow could be improved.

Workflow Data and Evidence:

Transaction Dataset: 
{transactions}

Initial Plan Stage Prompt: 
{plan_prompt}

Initial Plan Stage Output:
{{
  "plan": [
    {{
      "step": 1,
      "title": "Data Validation and Preparation",
      "description": "Validate the transaction data for completeness, correct date format, and non-zero amounts. Ensure all required fields (date, merchant, amount, description) are present. Flag any transactions with missing data or unusual amounts for review."
    }},
    {{
      "step": 2,
      "title": "Transaction Categorization",
      "description": "Categorize each transaction into one of the five predefined categories: Shopping, Dining, Utilities, Income, or Other. Use merchant names and descriptions to assign categories (e.g., 'Walmart' as Shopping, 'Starbucks' as Dining, 'Electric Utility' as Utilities, 'Employer' as Income)."
    }},
    {{
      "step": 3,
      "title": "Key Metric Calculation",
      "description": "Calculate the following metrics: total spending (sum of all negative amounts), total income (sum of all positive amounts), top 3 merchants by total spending amount, and the average expense amount (mean of all negative transaction amounts)."
    }},
    {{
      "step": 4,
      "title": "Financial Summary Generation",
      "description": "Generate a concise textual summary (≤100 words) of the month's financial activity. Include total income, total spending, net change, primary spending categories, and notable observations (e.g., frequent dining expenses)."
    }},
    {{
      "step": 5,
      "title": "Review and Improvement Suggestions",
      "description": "Review the results for consistency and potential errors. Identify at least two potential issues (e.g., uncategorized transactions, data entry errors, unusual spending patterns). Suggest specific improvements for future data collection or analysis processes."
    }}
  ]
}}

Revised Plan Stage Input:

You are a financial analysis agent.

Given transaction data (date, merchant, amount, description),
outline a clear 5-step analysis workflow that follows the agentic reasoning pattern:
- Plan → Act → Observe → Summarize → Reflect to analyze this month's financial
activity. Output your plan in JSON format.

The plan must:
- Include data validation.
- Categorize transactions into Shopping, Dining, Utilities,
  Income, or Other only.
- Calculate total spending, total income, top 3 merchants
  by spending, and average expense amount.
- Generate a financial summary of no more than 100 words.
- Review results, identify at least two potential errors,
  and suggest improvements.
  
Transaction data:
{transactions}

Include exactly five steps. Do not perform any calculations. 


Revised Plan Stage Output:
{{
  "workflow": [
    {{
      "step": 1,
      "phase": "Plan",
      "action": "Define analysis objectives and validate input data. Objectives: categorize transactions, calculate totals, top merchants, and average expense. Validation: check for missing fields, correct date format (October 2026), and consistent numeric amounts."
    }},
    {{
      "step": 2,
      "phase": "Act",
      "action": "Process the data: 1) Apply categorization rules (Shopping, Dining, Utilities, Income, Other) to each transaction based on merchant/description. 2) Separate income and expense transactions. 3) Aggregate spending by merchant."
    }},
    {{
      "step": 3,
      "phase": "Observe",
      "action": "Calculate metrics from the processed data: total spending, total income, top 3 merchants by total spending amount, and average expense amount (mean). Compile results into a structured dataset."
    }},
    {{
      "step": 4,
      "phase": "Summarize",
      "action": "Generate a concise financial summary (≤100 words) for October 2026. Include net cash flow, spending by category, and notable patterns or observations based on the calculated metrics."
    }},
    {{
      "step": 5,
      "phase": "Reflect",
      "action": "Review the results and process. Identify at least two potential errors or inconsistencies (e.g., miscategorizations, outlier amounts, data gaps). Suggest specific improvements for future data collection or analysis rules."
    }}
  ]
}}

Final Plan Stage Input Following Professor's Feedback (to give JSON fixed schema):
{plan_prompt_revised}

Final Plan Stage Input Following Professor's Feedback:
{plan_data}

Act Stage: Categorization Prompt: 
{categorization_prompt}

Act Stage: Categorization Output:
{categorized_data}

Initial KPIs Prompt:
{kpis_prompt}

Initial KPIs Output: 
{{
    "kpis": {{
        "total_spend": 2291.58,
        "total_income": 4985.00,
        "top_merchants": ["Apartment Leasing Office", "Walmart", "Amazon"],
        "average_expense": 88.14
    }}
}}

Revised KPIs Prompt:
{kpis_prompt_revised}

Revised KPIs Output:
{ai_kpis}

Correct KPIs Output:
{verified_kpis}

Financial Summary Prompt:
{summary_prompt}

Financial Summary Output:
"October 2026 saw total income of $4,985.00 against total spending of $2,326.53, resulting in a positive net cash flow. Major spending categories were Shopping and Other, which includes a large rent payment. The top three merchants by spend were Apartment Leasing Office, Walmart, and Grocery Market. The financial activity was healthy, with income significantly exceeding expenses. The average transaction expense was $96.94, indicating several substantial purchases alongside routine smaller ones."

Produce a clear, professional, evidence-based reflection
that evaluates the reliability of the five-stage financial
analysis workflow.

Identify at least two potential weaknesses or errors.
Explain the findings using the provided evidence and
recommend specific improvements for future analysis.

The reflection should demonstrate how reviewing previous
outputs can improve the accuracy, consistency, and
reliability of the workflow.

Use only the provided transaction data, prompts,
and workflow outputs.

Do not invent errors, financial figures, or unsupported
conclusions. Distinguish confirmed errors from potential
weaknesses or ambiguous classifications.

Compare AI-generated KPI results with the Python-verified
KPIs. Do not assume the original AI calculations are correct.

Do not claim that a transaction category is incorrect
without sufficient evidence from the merchant or description.

Keep the five required categories unchanged:
Shopping, Dining, Utilities, Income, and Other.

Distinguish the saved PLAN output used in the workflow
from later prompt revisions and experimental results.

Return only a professional plain-text reflection.
Organize the reflection into clear sections addressing
categorization, KPI errors, prompt improvements, and
overall workflow evaluation.

Do not return JSON, Markdown code fences, or unrelated
commentary.
```

### 7. Step-by-Step Implementation Notes

This section explains how each file in outputs/ is produced.

1. PLAN – plan.json

- Prompt: PLAN Prompts (see above). Two prompts were written in phase 2 (see above). The first prompt did not return a good output, but the second prompt returned a better answer. Still, there was a problem since it lacked a consistent JSON schema, so in phase 3, the prompt was modified again for the final time.     
- It was run using AWS Bedrock (Deepseek V3.2 model) through AWS CLI and jupyter lab. AWS CLI was used to authenticate through the terminal using aws login. After authentication, Python code in JupyterLab used the boto3 SDK and Converse API to send prompts to Amazon Bedrock.  
- The LLM returned a JSON object containing five workflow steps. The JSON structure was validated using Python to verify the required keys. 
- Saved as: outputs/plan.json.

2. ACT – Categorization – categorized.json

- Prompt: Phase 2 and Final Phase – Categorization Prompt (see above).  
- Input: data/transactions.csv and plan.json  
- Deepseek V3.2 assigned each transaction exactly one category from: Shopping, Dining, Utilities, Income, Other.  
- Returned a JSON output, and it was validated to match the schema:
```
    {
      "categorized": [
        {
          "date": "",
          "merchant": "",
          "amount": 0,
          "category": ""
        }
      ]
    }
```
- Saved as: outputs/categorized.json.

3. OBSERVE – KPIs – kpis.json

- Prompts: Final Phase - Observe Stage: KPIs prompt (see above): Two prompts were written. The second prompt differed from the first prompt because, in the second prompt, it was asked to double check before generating output. LLM was asked to use the categorized transactions from Act stage, and was asked to compute:
  - total_spend
  - total_income
  - top_merchants
  - average_expense
    
JSON structure was given in the prompt too.
- Expected JSON structure:

    {
      "kpis": {
        "total_spend": 0,
        "total_income": 0,
        "top_merchants": [],
        "average_expense": 0
      }
    }

- After generation, it was found that Deepseek V3.2 found the wrong total spending and average expense, and the top 3 merchants (only in the initial prompt). It failed to pass the verification. The AI response was saved in outputs/kpis_ai_output.json and the verified KPIs (Python verification) were saved in outputs/kpis.json. 

Saved as: outputs/kpis.json.

4. SUMMARIZE – Financial Summary – summary.txt

- Prompt: Summarization Prompt (see above).  
- Input: verified KPIs and categorized transactions from the previous two stages.  
- Deepseek V3.2 returned ≤100 words of plain text describing spending, income, top merchants, and overall financial health of the fictional individual's finances from the 27 categorized transactions.    
- Saved as: outputs/summary.txt.

5. REFLECT – Self-Evaluation – reflection.txt

- Prompt: Reflection Prompt (see above).  
- Input: the overall workflow context and output (dataset, plan, categorized JSON, KPIs JSON, summary).  
- DeepSeek V3.2 identified potential categorization issues (a transaction at "Pharmacy" for "Shampoo and soap" was categorized as "Shopping" but it could have been categorized as Other because personal care products were not explicitly mentioned in my categorization rules, so they could potentially be interpreted as Other), KPI calculation inconsistencies, and unsupported financial conclusions. It also suggested improvements to categorization rules and KPI prompts.  
- Saved as: outputs/reflection.txt.

### 8. Lessons Learned
This project demonstrated that LLMs can support financial analysis by generating structured plans, categorizing transactions, and producing financial summaries. However, the OBSERVE stage showed that LLM (DeepSeek V3.2) could generate incorrect KPI calculations even when the prompt contained clear instructions.

I learned that Python and Pandas are important for independently verifying AI-generated financial results. I also learned that using a fixed JSON schema improves output consistency and that prompt revisions do not always guarantee more accurate results. In the summary stage, Deepseek wrote that "the financial activity was healthy, with income significantly exceeding expenses" but it cannot be determine overall financial health from just one month of transactions. We would need additional information about savings, debt, and long-term financial activity.

The REFLECT stage shows the importance of reviewing questionable transaction categories and unsupported financial conclusions. Future improvements could include automated KPI validation and more specific categorization rules. 



