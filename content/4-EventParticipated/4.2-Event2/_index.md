---
title: "Event 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “First Cloud AI Journey Meetup at Bitexco”

### Event Objectives

- Attend the "First Cloud AI Journey" meetup on the 26th floor of Bitexco Financial Tower to learn from Tech Leads and practicing engineers
- Explore real-world production architectures for Cloud and AI Agents across five back-to-back technical sessions
- Understand practical strategies for AI security guardrails, memory and token management, and shifting security left in cloud workflows

### Speakers

- **Kiệt Trần** – Revve AI
- **Long Huỳnh** – Styl Solution   
- **Thịnh Nguyễn** – Styl Solution
- **Xuân An** - Leader AWS Student Builder Group HCMUTE
- **Khoa Kiều** - Tech Lead ACB 
- **Nghi Danh** - AWS Community Builder

### Event Overview

On Saturday morning, October 24, I headed up to the 26th floor of the Bitexco Financial Tower for the "First Cloud AI Journey" meetup. Packed into just three hours (from 9:00 AM to 12:00 PM), the event featured five back-to-back sessions on Cloud and AI Agents led by Tech Leads and engineers actively working in the industry.

As a student, I went in simply to listen and get a feel for the space. The atmosphere was relaxed, yet the moment a live demo or Q&A began, the entire room fell dead silent as everyone started furiously taking notes.

### Key Highlights

#### The Voice AI Demo

- **Vietnamese voice call center on AWS**: Built with a strong focus on low latency, as even a split-second delay makes a conversation feel unnatural
- **Live phone screening demo**: The AI placed a real phone call to conduct an initial screening interview for a cloud engineer role in Vietnamese, proving the technology has moved beyond slide decks into production

#### Two Sessions on Security

- **Cross-account resource sharing**: Managing resource access within an AWS Organization using strict permission boundaries so no user exceeds their intended scope
- **Shifting infrastructure security left**: Scanning Infrastructure-as-Code (IaC) right at the pull request stage and deploying an adversarial user-persona agent to probe staging environments before going live
- **Core security takeaway**: The earlier you catch a risk in the lifecycle, the cheaper it is to fix

#### Taking Agents to Production

- **Amazon Bedrock AgentCore**: Walkthrough of running AI Agents reliably in production environments
- **Agent memory management**: Separating short-term and long-term memory so the agent retains relevant user context across interactions

#### Kiro Crew and the Closing Q&A

- **Continuous AI Agents in engineering workflows**: Using Kiro Crew to assist with code reviews and system checks
- **Practical production operations (Q&A)**: Speakers shared how they handle full context windows, track token consumption per component, prune stale memory to control costs, and enforce guardrails so AI never accidentally deletes infrastructure or leaks sensitive data

### Applying to Work

- **Enforce strong guardrails and least privilege**: Audit all access keys in my small coding-assistant project, ensure zero secrets sit inside the repository, and restrict tool permissions to the bare minimum
- **Manage context and memory as expensive resources**: Break tasks into smaller pieces, open fresh sessions per task, and feed in only strictly relevant context instead of pasting massive chunks of data
- **Move security checks to the start of the workflow**: Review infrastructure configurations and permission lists before every single deployment—even for test builds—rather than fixing security after getting things working
- **Learn from production builders**: Pick one topic from the meetup—such as building a lightweight agent with proper logging—and document what I learn along the way
- **Be more proactive about networking**: Ask at least one question during Q&A and introduce myself to two new people at future community events

### Event Experience

#### Engineering mindset over specific tools
I left Bitexco with my head slightly overloaded, in the best possible way. What stuck with me wasn't a specific tool, but an engineering mindset: getting AI to work is only step one; keeping it secure, cost-effective, and under control is the real job.

#### Key takeaways on practice and growth
- **Safety-first design**: Serious practitioners always ask *"What if it goes wrong?"* before asking *"What can it do?"*
- **Lean context discipline**: Bloated context both burns money and easily derails model accuracy.
- **Early risk detection**: Catching configuration and permission flaws before deployment prevents costly mistakes later.
- **Bridging classroom and production**: Hearing engineers share real bottlenecks highlights the practical habits needed beyond academic assignments.

#### Next Steps

This week, I am starting with two concrete actions: auditing permissions and secrets in my current project, and practicing leaner context management whenever I work with AI. For anyone just starting their cloud journey, attending a local meetup like this packs tremendous practical value into a single morning.

#### Some event photos
![First Cloud AI Journey Meetup at Bitexco - Photo 1](FCJ.jpg)
![First Cloud AI Journey Meetup at Bitexco - Photo 2](FCJ1.jpg) 

> Overall, those three hours on a Saturday morning at Bitexco reshaped how I approach AI engineering—shifting my focus from merely making demos work to building systems that are secure, cost-aware, and controllable in production.

