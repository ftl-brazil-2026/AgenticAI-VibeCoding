# Practical AI Operations Lab - Monitoring Costs, Latency & Quality

**📅 Date & Time:** December 2, 2026 at 15:40 (3:40 PM UTC)  
**👨‍🏫 Presenter:** Seth Odhiambo Onyango  
**🎯 Session Type:** Hands-On Lab - Jupyter Notebook  
**⏱️ Duration:** 37 minutes 59 seconds

---

## Overview

This practical lab demonstrates how to monitor an AI application by tracking three critical metrics: costs, latency, and quality. Using a Jupyter notebook with a small LLM2 model, participants run six production-relevant questions through the AI and collect telemetry data to understand if the system is performing well enough.

---

## The Core Concept

**Analogy:** Imagine you hire someone to answer customer calls for your business. After a few weeks, you want to know:
- Are responses fast or do customers wait too long? (Latency)
- Did they give good answers or confusing ones? (Quality)
- How much did it cost? (Cost)

**In the Lab:** Instead of a person answering calls, it's an AI. Instead of listening to every call, the computer automatically tracks the data for you.

---

## What is a Jupyter Notebook?

A document that mixes two types of content:
- **Text (Instructions):** Readable explanations
- **Code (Commands):** Code that computers run
- **Organization:** Split into cells/boxes that you can run individually

**Think of it:** Like a recipe book where you can run individual steps and see the results

---

## Lab Structure

The lab follows this workflow:

1. **Install tools** - Load libraries needed
2. **Load AI model** - Download and prepare LLM2
3. **Define test questions** - Six production-relevant questions
4. **Send questions to AI** - Track telemetry while AI responds
5. **Calculate metrics** - Analyze what we collected
6. **Define alerts** - Set thresholds for action
7. **Review failures** - Examine what went wrong

---

## Cell 1: Setup & Model Loading

### **What It Does**
Installs and loads the dependencies and AI model

### **Key Components**

**Transformers Library**
- Library that lets you work with AI models
- Provides tools to interact with LLMs

**Torch (PyTorch)**
- The engine that runs the models
- Handles the computation

**LLM2 Model** (from Hugging Face)
- Small language model from Huggingface
- Doesn't need GPU to run
- Sufficient for demonstration

### **Setup Process**
1. Download transformers and torch (may take 1-3 minutes)
2. Download LLM2 model from Hugging Face
3. Load model into memory
4. Print status: "device: CPU" or "device: GPU"

### **What to Expect**
- Warnings are normal
- Look for messages: "Loading Hugging Face" or "Loading open source model"
- Final output: "device: CPU" or "device: GPU"

---

## Cell 2: Define Production Requests

### **The Six Test Questions**

These questions are production-relevant (from yesterday's theory session):

1. **Explain why prompt versioning matters in production**
2. **What should we monitor after deploying an AI assistant?**
3. **How can evals help prevent bad AI releases?**
4. **What is the rollback plan for an LLM app?**
5. **How do we reduce cost without reducing quality?**
6. **What risks come from giving tools to an AI agent?**

### **Why These Questions?**
- Drawn from yesterday's theory session
- Cover real operational concerns
- Test if AI understands production concepts

---

## Cell 3: Generate Responses & Capture Telemetry

### **What is Telemetry?**

**Definition:** Data collected while something is happening

**Example:** Your phone tracking steps while operating → that's telemetry

**In This Lab:** We collect data about each AI response:
- How long it took (latency)
- How many words it used (token count)
- Whether it answered properly (quality)

### **System Prompt**

```
You are an AI operations instructor.
Answer in one practical paragraph.
Mention concrete production concerns when relevant.
Consider: monitoring, rollback, cost, latency, quality.
```

This tells the AI what role to play and what to focus on.

### **The Loop (Pseudo-Code)**

```
For each of the 6 questions:
  1. Record start time
  2. Send question to AI, get answer
  3. Calculate latency = end_time - start_time (in milliseconds)
  4. Estimate tokens used = approximate word count
  5. Calculate estimated cost = tokens × cost_per_token
  6. Check if answer is longer than 20 characters
  7. Check if answer mentions operational topics
  8. Store all data
```

### **Key Metrics Collected**

**Latency** (in milliseconds):
- Time from request to response
- 1000 milliseconds = 1 second

**Token Count**:
- Words/units the model used
- Directly impacts cost
- Estimated, not actual API billing

**Estimated Cost**:
- Rough calculation of what this would cost in production
- Based on token count × rate
- Helps predict operational expenses

**Quality Checks**:
- Is response longer than 20 characters? (not gibberish)
- Does it mention operational concepts?

---

## Cell 4: Calculate Monitoring Metrics

### **Key Metrics Computed**

**1. Number of Requests**
- Count: How many requests ran? (6 in this lab)

**2. P50 Latency (Median)**
- Middle response time
- If you sort all responses by speed, P50 is the middle one
- Example: 50% faster, 50% slower

**3. P95 Latency (95th Percentile)** ⭐ **MOST IMPORTANT**
- Slowest 5% of responses
- **Represents worst user experience**
- If 1 in 20 users waits 30 seconds, that's the problem
- **Watch P95 more than average**

**Example:** 5 friends order food
- Friend 1: 10 min
- Friend 2: 12 min
- Friend 3: 11 min
- Friend 4: 13 min
- Friend 5: 45 min (this is P95—the worst experience)
- Average: ~18 min (hides the problem)

**4. Mean Latency (Average)**
- Sum all response times ÷ number of responses
- Less important than P95 (can hide outliers)

**5. Total Estimated Cost**
- Sum of all estimated costs for 6 requests
- Helps predict monthly/annual cost at scale

**6. Format Compliance Rate**
- % of responses passing format check
- Example: "Did response exceed 20 characters?"
- Target: 100%

**7. Operational Relevance Rate**
- % of responses mentioning ops topics
- Example: Did they mention "monitoring," "rollback," or "cost"?
- Target: 80%+

### **Example Output**

```
Requests: 6
P50 Latency: 13,957 ms (average)
P95 Latency: 14,500 ms (worst 5%)
Mean Latency: 13.45 seconds
Total Estimated Cost: $0.00123 to $0.00236
Format Compliance: 100% (all 6 passed)
Operational Relevance: 83.3% (5 out of 6)
```

---

## Cell 5: Define Alerts & Thresholds

### **Why Alerts Matter**

Alerts connect to decisions:
- Investigate
- Rollback
- Adjust prompts
- Improve evaluations

### **Alert Rules**

**1. Latency Alert**
- **Threshold:** P95 must be < 45 seconds (45,000 ms)
- **If triggered:** Investigate performance, optimize prompt, consider caching
- **Action:** "Investigate latency degradation"

**2. Format Compliance Alert**
- **Threshold:** At least 95% of responses must pass format check
- **If triggered:** Revise prompt, add structured outputs
- **Action:** "Revise prompt, enforce structured outputs"

**3. Operational Relevance Alert**
- **Threshold:** At least 80% must mention ops topics
- **If triggered:** Improve prompt with better instructions
- **Action:** "Improve prompt, expand evaluation criteria"

### **Important Understanding**

**An alert doesn't mean everything is broken.**
- It means something needs attention
- Like a check engine light on your car dashboard
- You don't panic, just address what's needed

**Each alert includes a recommendation:**
- Alert without recommendation = useless
- Alerts guide your decisions

---

## Cell 6: Review Failed Responses

### **Why This Matters**

Metrics can say "83% quality," but numbers hide reality.
- **Important skill:** Know the limits of measurement
- **Critical step:** Read what the AI actually said

### **What to Do**

Print any response that failed the relevance check:
- AI answered but didn't mention ops topics
- Read what the AI actually said
- Understand WHY it failed

### **Example**

Question: "What risks come from giving tools to an AI agent?"

Failed Response:
> "When giving tools to an AI agent, several risks can arise. One major concern is potential misuse, which can lead to data breach, IP theft, or social engineering. Another risk is AI-generated misinformation, propaganda, or hate speech."

**Why it failed:** Didn't mention "monitoring," "rollback," or other ops topics specified in the system prompt.

---

## Practical Exercise

### **Assignment**

Create a short monitoring report with:
1. **One latency metric** - Which latency to report?
2. **One quality metric** - What quality looks like?
3. **One cost metric** - Is cost acceptable?
4. **One recommendation** - What action if quality drops?

### **Think About**

- What would you alert on?
- Which metric matters most?
- What would trigger a rollback?
- How would you improve it next?

---

## Key Concepts

### **Telemetry**
Data collected automatically while system operates. Used to understand performance and quality.

### **P95 vs. Average**
- **Average** can hide problems
- **P95** shows the worst experience users get
- Always watch P95 for user experience

### **Thresholds & Alerts**
- Set clear boundaries
- Alert when exceeded
- Include recommendations for action

### **Quality Gates**
- Format check (is response properly formatted?)
- Relevance check (does it answer the question?)
- Operational check (does it mention what matters?)

### **Metrics Drive Decisions**
- Continue: All metrics healthy
- Investigate: One metric drifting
- Revise: Root cause found, change ready
- Rollback: Crisis, return to previous version

---

## Real-World Application

This lab pattern applies to:
- **Customer service chatbots** - Monitor response quality and speed
- **Document processing** - Track accuracy and latency
- **Data analysis assistants** - Measure useful output vs. hallucinations
- **Code generation** - Quality of generated code vs. cost
- **Any LLM application** - Understand if it's doing a good job

---

## Tools Used

- **Jupyter Notebook** - Interactive coding environment
- **Python** - Programming language
- **Transformers** - Library for working with LLMs
- **PyTorch** - Deep learning framework
- **Hugging Face** - Model repository (LLM2 model)

---

## Session Outcomes

By end of lab, you can:

✓ Set up and run a Jupyter notebook  
✓ Load an open-source LLM  
✓ Design tests for AI quality  
✓ Collect telemetry data  
✓ Calculate operational metrics  
✓ Understand P95 latency  
✓ Define alerts for decisions  
✓ Review and interpret results  
✓ Understand what "monitoring" actually means  

---

## Key Takeaway

> **Monitoring isn't about collecting numbers. It's about collecting the RIGHT numbers so you can answer: "Is my AI doing a good job?"**

The numbers you collect should directly drive decisions: continue operating, investigate a problem, revise the approach, or rollback to something that worked.

---

**Next Steps:**
Apply this monitoring pattern to your own AI applications. Start with the metrics that matter most for your use case, set thresholds, define alerts, and review what actually happens.

