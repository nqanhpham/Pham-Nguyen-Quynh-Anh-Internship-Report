---
title: "Blog 1"
date: 2026-11-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AUTOMATING MEDICAL CODING WITH STEP FUNCTIONS AND AMAZON BEDROCK AGENTCORE

Medical coding is the process of translating free-text clinical phrases such as `"migrane"` (a typo) or `"flutters in my chest sometimes"` into standardized codes within dictionaries like **MedDRA** (adverse events) and **WHODrug** (medications). This is a safety-critical task because an incorrect code can route an event into the wrong safety signal, yet most of the workload is repetitive and reviewed term-by-term by human coders. Handing the entire process over to a single agent makes the execution path dependent on model reasoning, which is difficult to audit and reproduce.

AWS introduces a sample solution that addresses this challenge by letting a workflow govern the execution order while restricting the agent to making judgments within a bounded step.

## Key points to know:

* **AWS Step Functions:** Orchestrates the process (Standard Workflow), where each execution handles a single term and retains execution history for auditing.
* **AWS Lambda:** Executes deterministic steps such as direct lookups and outcome persistence.
* **Amazon Bedrock AgentCore (harness and Gateway):** Runs the agent and exposes two tools via MCP: `search_dictionary` and `get_study_info`.
* **Amazon Aurora PostgreSQL + pgvector:** Stores reference dictionary data and vector embeddings in a single database.
* **Amazon Bedrock:** Provides **Claude Sonnet 5** for the agent and **Amazon Titan Text Embeddings V2** for search.


## Cost-Optimized Operational Workflow

The workflow follows a cost-optimization principle—prioritizing the lowest-cost processing method first and escalating to more complex components only when necessary:

1. **Direct Lookup:** The system matches the input against a dictionary database or predefined term list (for example, via the `CheckDirect` Lambda function), performing exact matches or synonym lookups to resolve straightforward cases upfront without invoking a large language model.
2. **Agentic Invocation:** Triggered only when the direct lookup fails. The Coding Agent on Amazon Bedrock AgentCore performs deeper analysis, searches for dictionary candidates, and invokes MCP tools to retrieve study metadata when needed to disambiguate complex options.
3. **Route on Confidence Score:** Processing decisions are categorized based on the agent's confidence score:
   - **0.90 and above:** Automatically process and code the term.
   - **0.70 to below 0.90:** Route to human-in-the-loop review.
   - **Below 0.70:** Leave open for further review.
4. **Outcome Persistence:** Before writing data (via the `WriteBack` Lambda function), the system validates that the selected code exists in the dictionary, then stores the hierarchical tree structure alongside a clear rationale explaining the decision.

## Routing and Context Highlights

A key advantage of this architecture is routing based on agent confidence rather than relying purely on raw embedding similarity:

- `"migrane"` has an embedding similarity of only **0.37** but an agent confidence of **0.97**, whereas `"flutters in my chest sometimes"` has a similarity of **0.65** but a confidence of only **0.75**—meaning raw similarity alone ranks these two cases in the wrong order.
- The same term `"cramps"` is coded as `"muscle spasms"` (**0.92**, auto-coded) in an oncology study, and as `"abdominal pain"` (**0.85**, routed to human review) in an acid reflux study, because the agent reads the study description via MCP.

## Takeaways and Design Considerations

- **Not for clinical use:** The sample is for illustration only; it must be validated against ground-truth datasets to measure accuracy and false auto-coding rates before real-world use.
- **Confidence score variance across runs:** Confidence scores can fluctuate between runs (for example, the oncology `"cramps"` case ranged from **0.75** to **0.92** across six runs—2 auto-coded, 4 routed to review—even though the selected code remained unchanged). Testing should evaluate the selected code itself and consider setting a threshold margin below `0.90`.
- **Retrieval bottlenecks:** The agent can only choose from candidates surfaced by the retrieval step; for instance, `"Palpitations"` ranked 19th and was never considered. Hybrid search is recommended.
- **Licensing, compliance, and cost:** MedDRA and WHODrug are licensed dictionaries requiring subscriptions, and health data requires signing a BAA for HIPAA-eligible AWS services. The largest cost driver is the **Aurora Serverless v2** cluster (minimum `0.5 ACU`, billed even while idle; no specific total cost is stated in the post).
- **Scope limitations:** This structured workflow pattern is not suited for open-ended conversations where the agent must freely decide the next step.

Personal takeaway: this is a clean architectural pattern—delegating contextual judgment to the agent while keeping execution order, thresholds, and audit trails firmly under workflow control.

![Automating Medical Coding with Step Functions and Amazon Bedrock AgentCore](https://nqanhpham.github.io/Pham-Nguyen-Quynh-Anh-Internship-Report/3-blogsposted/3.1-blog1/AmazonBedrockAgentCore.png)

- **Source:** Automate medical coding with Step Functions and Amazon Bedrock AgentCore — Sachin Doshi, Andrei Maksimov, Rostislav Markov, AWS Architecture Blog (October 21, 2026): https://aws.amazon.com/blogs/architecture/automate-medical-coding-with-step-functions-and-amazon-bedrock-agentcore/

`#AWS` `#FCAJ` `#AmazonBedrock` `#AgentCore` `#StepFunctions` `#GenerativeAI` `#AIAgents` `#MedicalCoding`