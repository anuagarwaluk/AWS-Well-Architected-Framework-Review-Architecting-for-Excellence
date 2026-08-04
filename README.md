# AWS Well-Architected Framework Review: Architecting for Excellence
 
A hands-on architecture review of an encrypted Amazon S3 workload, assessed against all six pillars of the AWS Well-Architected Framework using the AWS Well-Architected Tool.
 
 
## Overview
 
Most engineers treat an architecture review as a security review. This challenge proved that assumption wrong.
 
The objective was to take a pre-deployed, encrypted S3 storage workload and evaluate whether it was architected for long-term excellence. Rather than grading the design, the AWS Well-Architected Framework forced me to defend it: to justify every decision across operations, security, reliability, performance, cost, and sustainability, and to document the reasoning behind each trade-off.
 
**Workload under review:** a secure S3 bucket with server-side encryption, deployed in a single region and treated as a production workload for the purpose of the review.
 
**Tooling:** AWS Well-Architected Tool (workload definition, pillar-by-pillar review, risk identification, improvement plan, milestone tracking).
 
## What I Did
 
1. **Defined the workload** in the AWS Well-Architected Tool, capturing its environment, region, and business context.
2. **Reviewed the workload against all six pillars**, answering the framework's questions honestly rather than aspirationally.
3. **Identified risks** and let the tool classify them by severity (High, Medium, Low).
4. **Generated an improvement plan** that prioritises high-risk items and maps each to AWS best practices.
5. **Saved a milestone** ("Initial Architecture Review") to baseline the workload so future reviews can measure real progress.
## The Six Pillars Applied to an S3 Workload
 
The value of the framework is that it turns a simple storage bucket into a series of pointed questions. These are the areas I assessed for each pillar.
 
### 1. Operational Excellence
- Is activity visible through CloudTrail and CloudWatch (logging, metrics, alerts)?
- Can the workload be redeployed repeatably through infrastructure as code?
- Are operational events automated rather than handled manually?
### 2. Security
- Is data encrypted at rest (SSE) and in transit (TLS)?
- Is S3 Block Public Access enforced?
- Do IAM policies and bucket policies follow least privilege?
- Are secure operations (key management, access reviews) in place?
### 3. Reliability
- Does the design use S3 durability (11 nines) intentionally rather than accidentally?
- Is versioning enabled to protect against accidental deletion or overwrite?
- Are recovery expectations defined, and would cross-region replication be justified?
### 4. Performance Efficiency
- Is the storage class matched to the actual access pattern?
- Would Transfer Acceleration or request parallelism benefit the workload?
- Are performance assumptions tested rather than presumed?
### 5. Cost Optimization
- Are lifecycle policies moving data to cheaper tiers as it ages?
- Would Intelligent-Tiering remove the need for manual class decisions?
- Is spend visible through tools such as S3 Storage Lens?
### 6. Sustainability
- Can cold data move to lower-energy storage classes?
- Is the region choice appropriate for the workload's footprint?
- Is redundant or stale data being pruned?
## Key Findings and Focus Areas
 
The review structured its output as a risk register rather than a pass or fail verdict. For this workload, the highest-value focus areas were:
 
| Area | Focus |
|---|---|
| **Security** | Access permissions, encryption coverage, data protection, secure operations |
| **Cost Optimization** | Storage class selection, lifecycle management, cost visibility |
| **Reliability** | Durability, availability, recovery expectations, protection against accidental data loss |
 
This is where architecture becomes practical. Instead of concluding that "the design looks good," the review produced specific risks with assigned severity and a prioritised improvement plan.
 
## Architecture Is About Trade-offs
 
The biggest lesson from this challenge: good architecture is not about chasing perfection. It is about making informed trade-offs and documenting them.
 
| Trade-off | Tension |
|---|---|
| Cost vs Reliability | Single-region storage keeps cost low; cross-region replication raises resilience at higher spend |
| Security vs Operational Simplicity | More controls (KMS, policies, logging) harden the workload but add operational overhead |
| Performance vs Cost | Premium storage classes and Transfer Acceleration cut latency, but only pay off when the access pattern justifies them |
| Automation vs Effort | More automation reduces operational risk but requires upfront engineering investment |
 
The role of a Solutions Architect is to make these tensions visible, record the reasoning, and align the final decision with business priorities. The Well-Architected Tool enforces exactly that discipline.
 
## Continuous Review, Not a One-off Audit
 
The challenge ended by saving a milestone, and that step matters more than it looks. A Well-Architected review is living documentation, designed to be repeated as the workload and the business evolve:
 
```
Design → Review → Identify risks → Prioritise improvements → Implement → Re-review
```
 
Saving milestones turns each review into a measurable baseline, so teams can demonstrate that the architecture is genuinely improving rather than assuming it is.
 
## Key Takeaways
 
- The Well-Architected Framework is a thinking framework, not a checklist. It surfaces risk and forces you to justify decisions.
- There are six pillars. Sustainability (added in 2021) is the one most people forget, and scalability is not a pillar at all; it lives within Reliability.
- Even a single S3 bucket generates meaningful architectural questions across all six pillars.
- The framework gives teams a common language for risk, cost, resilience, security, and business value. It turns cloud architecture from opinion-based design into structured, evidence-based decision-making.
## Skills Demonstrated
 
- AWS Well-Architected Framework (all six pillars) and the AWS Well-Architected Tool
- Amazon S3 architecture: encryption, access control, versioning, lifecycle policies, storage classes, replication
- Risk identification, severity assessment, and improvement planning
- Trade-off analysis and architectural decision documentation
- Continuous review practice through milestone baselining
## Repository Contents
 
```
.
├── README.md                                    # This review write-up
└── assets/
    └── AWS_Well-Architected_Six_Pillars_Neon.png # Architecture review diagram
```
 
## Connect
 
*Built and measured by Anu Agarwal — [linkedin.com/in/agarwalanu](https://www.linkedin.com/in/agarwalanu)*

<img width="732" height="56" alt="image" src="https://github.com/user-attachments/assets/6d6d2775-4fcf-45af-a872-aa3b19b7db72" />
 
**LinkedIn:** [linkedin.com/in/agarwalanu](https://www.linkedin.com/in/agarwalanu)
