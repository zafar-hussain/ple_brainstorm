# The Context Engineering Blueprint mini eBook



## Page 1

C o m p letes th e w o rkﬂow  b y sh ow in g  h ow  to  d eﬁn e m etrics
an d  system atically evalu ate th e q u ality, accu racy,
an d  co n sisten cy o f an  LLM  ap p licatio n
TH E  C O N TE X T
E N G IN E E R IN G
B LU E P R IN T
LLM s
Serj Smorodinsky    Brett Kennedy
Tomaž Bratanic    Oskar Hane
Tomaž Bratanic
Tomaž Bratanic    Oskar Hane
Ben Auffarth
Boni García
Richard Davies    Rafael Fischer

## Page 2

Get all 5 ebooks for $99.99, here.
Save 50% on 2 or more of these books, here.
Save 45% on any one of the books listed below by using the code CEBLUE45 at checkout.

## Page 3

The Context Engineering Blueprint
Design, ground, evaluate, refine
Copyright 2027 Manning Publications

## Page 4

For online information and ordering of this and other Manning books, please visit www.manning.com. 
The publisher offers discounts on this book when ordered in quantity.
For more information, please contact
Special Sales Department
Manning Publications Co.
20 Baldwin Road
PO Box 761
Shelter Island, NY 11964
Email: orders@manning.com
© 2027 Manning Publications Co. All rights reserved.
No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form 
or by means electronic, mechanical, photocopying, or otherwise, without prior written permission of the 
publisher.
Many of the designations used by manufacturers and sellers to distinguish their products are claimed as 
trademarks. Where those designations appear in the book, and Manning Publications was awware of a 
trademark claim, the designations have been printed in initial caps or all caps.
Recognizing the importance of preserving what has been written, it is Manning’s policy to have the books 
we publish printed on acid- free paper, and we exert our best efforts to that end. Recognizing also our 
responsibility to conserve the resources of our planet, Manning books are printed on paper that is at 
least 15 percent recycled and processed without the use of elemental chlorine.
∞
The author and publisher have made every effort to ensure that the information in this book was correct 
at press time. The author and publisher do not assume and hereby disclaim any liability to any party for 
any loss, damage, or disruption caused by errors or omissions, whether such errors or omissions result 
from negligence, accident, or any other cause, or from any usage of the information herein.
 Manning Publications Co. 
20 Baldwin Road
PO Box 761 
Shelter Island, NY 11964
ISBN 9781638359166 
Printed in the United States of America

## Page 5

iii
contents
introduction iv
Prompt patterns 2
Chapter 4 from Prompt Engineering in Practice  
by Richard Davies and Rafael Fischer
Context management and orchestration 26
Chapter 7 from Context Engineering by Boni García
Retrieval-augmented generation for knowledge tasks 53
Chapter 4 from Retrieval Augmented Generation,  
The Foundational Ideas by Ben Auffarth
Constructing knowledge graphs with LLMs 84
Chapter 6 from Essential GraphRAG  
by Tomaž Bratanič and Oskar Hane
Evaluating DSPy programs 103
Chapter 4 from Building LLM Applications with DSPy  
by Serj Smorodinsky and Brett Kennedy

## Page 6

iv
introduction
Even the most promising of LLM applications can encounter a question that 
exposes its weaknesses. An answer overlooks a crucial fact, or maybe a revised 
prompt solves one problem and introduces another. Run the same request 
again, and the result changes. Making sense of these failures—and deciding 
whether you’ve fixed them—takes more than a few successful iterations.
Together, the five chapters in this free ebook address that issue, connecting 
the choices you make about instructions, context, and knowledge with the tests 
you need to judge their effects. The destination is a repeatable way to evalu-
ate quality, accuracy, and consistency. Getting there begins with understanding 
what you can change.
Suppose an application keeps missing part of a request. Your troubleshoot-
ing might begin with revising its instructions. “Prompt Patterns” from Prompt 
Engineering in Practice by Richard Davies and Rafael Fischer introduces you to 
patterns that give you concrete options to try and a more orderly way to exper-
iment. But a better prompt can only help so much if the information needed 
to answer has slipped out of reach. “Context Management and Orchestration” 
from Context Engineering by Boni García broadens the investigation to what the 
model receives as a task unfolds. Together, these two chapters help you distin-
guish when a problem stems from the instructions or from the information sur-
rounding them, so you can make a more informed change.
That distinction becomes especially useful when your application needs 
knowledge beyond the conversation. You may have given clear instructions and 
preserved the relevant history yet still lack the evidence required for an accurate

## Page 7

v
 vintroduction
answer. “Retrieval-Augmented Generation for Knowledge Tasks” from Retrieval 
Augmented Generation, The Foundational Ideas by Ben Auffarth explores how exter-
nal source material enters the generation process. Understanding that relation-
ship gives you another place to investigate when an answer falls short. 
Sometimes the difficulty lies in how the knowledge is organized. A useful 
answer may depend on recognizing an entity across several documents or 
connecting facts scattered among them. Here, the retrieval discussion opens 
naturally into “Constructing Knowledge Graphs with LLMs” from Essential 
GraphRAG by Tomaž Bratanič and Oskar Hane. Learning to extract entities 
and relationships gives you another way to prepare information for questions 
that involve connections, filtering, or counting. You can begin choosing an 
approach according to what the question demands, with a clearer sense of the 
weaknesses to look for in the result.
Each of these choices presents you with something to test. A prompt pat-
tern might improve completeness; a change to context management might 
preserve a detail the application previously lost; a different knowledge repre-
sentation might help it answer questions that once defeated it. Whether those 
changes deliver a dependable improvement is the concern of “Evaluating DSPy 
Programs” from Building LLM Applications with DSPy by Serj Smorodinsky and 
Brett Kennedy. Test data, custom metrics, and evaluation tools let you turn your 
expectations into criteria you can apply repeatedly. They also help you return 
to earlier design decisions with evidence, rather than relying on whichever 
response looked best.
Keep one real task in mind as you read. What must the application get right? 
Which mistakes would make its answer unusable? How much variation can you 
accept? Those questions give the techniques in this collection a shared purpose. 
By the end, you’ll be better prepared to define success, investigate failures, and 
measure whether your application is improving.
If these chapters inspire you to try a new approach or explore a subject more 
deeply, we invite you to purchase the complete books featured here and take 
the next steps in your context engineering journey. 
Thank you, 
The Manning Team

## Page 8

There’s no need to rewrite prompts again and again. Reusable patterns give 
you practical ways to guide model behavior, improve consistency, and tackle more 
demanding tasks.

## Page 9

2
Prompt patterns
This chapter covers
¡	Eight foundational prompt patterns for common 
language model interaction problems
¡	Structural patterns that establish consistent 
behavior and output quality
¡	Contextual patterns that surface overlooked 
risks, gaps, and blind spots
¡	Transformational patterns that improve content 
quality
¡	Combining patterns to handle complex 
prompting problems
This chapter introduces prompt patterns, repeatable strategies for solving common 
prompting problems.
4.1 Understanding prompt patterns
Prompt patterns are proven interaction methods for getting reliable outputs from 
language models. Like design patterns in software engineering, they provide 
Chapter 4 from Prompt Engineering in Practice 
by Richard Davies and Rafael Fischer

## Page 10

3
Understanding prompt patterns
reusable solutions to recurring problems. Unlike formatting choices, patterns define 
strategy: how the model should approach the task. They sit above structural and lin-
guistic elements and shape whether the model generates, critiques, or adapts. Their 
key advantage is transferability: once you learn a pattern like self-reflection, you can 
apply it across domains without changing the core method.
4.1.1 What you'll learn
Eight patterns are organized into three categories:
¡	Structural patterns (role assignment, delimiter, template, repetition) establish 
how models approach tasks and maintain consistency.
¡	Contextual patterns (self-reflection, inversion) generate insights and external 
perspectives that reveal blind spots.
¡	Transformational patterns (refinement, comment-driven generation) systemati-
cally enhance existing content based on analytical findings.
Figure 4.1 summarizes the taxonomy used throughout the chapter and shows how 
each pattern fits into the broader prompting strategy.
Prompt Patterns
Structural Patterns
Organization and framing
Role Assignment
Delimiter
Template
Repetition
Contextual Patterns
Evaluation and critique
Self-Reflection
Inversion
Transformational Patterns
Iterative improvement
Refinement
Comment-Driven
Generation
Organization and framing Evaluation Improvement
Complete prompting strategy
Figure 4.1 Prompt pattern taxonomy showing structural, contextual, and transformational patterns

## Page 11

4 chapter 4 Prompt patterns
4.2 Role assignment pattern
The role assignment pattern tells the model to adopt a specific persona, expertise, or 
voice before starting the task. Unlike surface-level style instructions, role assignment 
fundamentally changes how the model approaches a problem, producing domain-ap-
propriate language and recommendations far beyond what generic prompts achieve. 
Use this pattern in almost every prompt. The overhead is minimal, and the benefits are 
substantial. It matters most when you need the following:
¡	Specialized knowledge outside your own expertise
¡	Specific audience targeting
¡	Professional credibility that generic responses can't provide
4.2.1 Practical example: Pull request description generation
A developer needs a clear, actionable pull request (PR) description for a complex 
refactoring change that communicates effectively with reviewers who have varying lev-
els of codebase familiarity.
Standard prompt without role aSSignment
RD  Write a PR description for a change that splits a monolithic UserService class into 
separate AuthService and ProfileService classes.
 Summary
This PR refactors UserService into two focused services: AuthService for authenti-
cation and security concerns, and ProfileService for profile data and nonauthorized 
user operations.
 Motivation
The previous UserService mixed login, token handling, password validation, profile 
updates, and user metadata. Splitting these responsibilities reduces coupling, low-
ers regression risk, and improves maintainability.
 Changes
Extracted auth flows, token handling, and password verification into AuthService
Extracted profile retrieval, updates, and metadata handling into ProfileService
Updated internal consumers to depend on the appropriate service
 Tradeoffs
This adds a small amount of service-level structure but creates clearer boundaries 
and more targeted tests.

## Page 12

5Role assignment pattern
role aSSignment pattern applied
RD  # Role Assignment
You are a senior software engineer who leads code reviews at a high-growth API-first 
startup and consistently writes PR descriptions that reduce review cycle time by 40%.
# Instructions
Write a PR description for a change that splits a monolithic UserService class into 
separate AuthService and ProfileService classes.
 Title
Refactor: Split UserService into AuthService and ProfileService
Summary
This PR decomposes UserService into AuthService for authentication and authori-
zation concerns, and ProfileService for profile management and related data op-
erations. The goal is to reduce coupling, improve maintainability, and make service 
boundaries explicit.
Motivation
UserService accumulated login, token handling, password validation, authorization 
checks, profile CRUD, and metadata management. This made changes harder to 
review, increased regression risk, and limited test isolation.
Changes
Moved auth flows, token validation, and password management into AuthService
Moved profile reads, updates, and nonauthorized user data operations into Profile-
Service
Updated controllers and internal callers to use the appropriate service
Split tests into focused AuthService and ProfileService coverage
Effect
This improves separation of concerns, reviewability, and testability while preserving 
controller APIs and database schema. The tradeoff is a small increase in service 
wiring and a short-term need to learn the new boundaries.
How to Review
Start with AuthService, then review ProfileService, controller wiring, and tests for 
coverage parity with the previous UserService behavior.
The standard response is useful, but it stays close to a basic summary of the refactor. 
The role-assigned version is stronger because the assigned reviewer role changes the 
priorities of the answer: it names the motivation, clarifies service boundaries, calls out 
compatibility and test effect, and gives reviewers a practical path through the change. 
The result is a PR description that better supports fast, focused review.
TIP  Choose a real-world role that would actually do the task. The closer the 
role matches reality, the more credible and useful the output. Keep the role 
description specific: include profession or expertise, contextual background

## Page 13

6 chapter 4 Prompt patterns
(such as industry or domain), and measurable outcomes that reflect credibil-
ity. These details reduce generic responses and improve strategic quality.
When role labels are precise, realistic, and outcome-oriented, the response shifts from 
generic task completion to domain-aware judgment. The model does not merely write 
more; it decides what information matters for the person doing the work.
Role assignment applies universally across technical work: code generation, API 
design, security review, and technical documentation—every context where credibility 
shapes output benefits from explicit role definition.
4.3 Delimiter pattern
Here, the focus shifts from delimiters as a structural element to delimiters as a repeat-
able pattern for organizing complex prompts.
Unlike patterns such as role assignment and self-reflection, the delimiter pattern 
is mainly about organization. It keeps variable content clearly separated from instruc-
tions, reduces template errors, and makes prompts easier to maintain across teams and 
systems.
Table 4.1 Choosing your delimiters
Delimiter Type Best Used For
Triple backticks ( ``` ) Data or content with special characters; can specify input 
types like  ``` json   or  ``` sql 
Markdown headings ( # Section) with 
separators ( ---) 
Human-readable prompt sections that keep each input source 
easy to identify
XML tags ( <data>...</data>) Semantic structure or nested organization
In Markdown-based prompts, headings label each section and separators mark tran-
sitions between sections. Fenced code blocks then delimit variable content that may 
contain special characters, logs, code, or copied text.
While modern models handle mixed content reliably, delimiters remain essential 
when processing user-generated content or very long prompts where clear boundaries 
improve consistency.
TIP  If a prompt template produces inconsistent results, check that your delim-
iters don't appear within the variable content itself; switch delimiter types to 
avoid conflicts.
Use the delimiter pattern when
¡	Building reusable prompt templates
¡	Working with multiple data sources
¡	Creating prompts that others will maintain

## Page 14

7Delimiter pattern
Visual clarity helps both prompt authors and reviewers understand the template, while 
explicit fences and section boundaries help prevent edge cases and make template 
debugging straightforward.
Since delimiter organization mainly improves structure, this example focuses on 
prompt template design rather than response differences.
4.3.1 Practical example: Multisource bug analysis
An engineering team needs a reusable template for structured production bug analysis 
that combines error log output, a recent change summary, and relevant code context.
prompt template without delimiter pattern
RD  Compare {{error_log}} with the recent change {{change_summary}} and relevant 
code. {{code_snippet}} for {{function_name}}. Identify the likely root cause in one 
sentence.
prompt template with delimiter pattern
RD  # Error Log
```text
{{error_log}}
```
---
# Recent Change Summary
```text
{{change_summary}}
```
---
# Relevant Code
Function name: {{function_name}}
```python
{{code_snippet}}
```
---
Review the error log, recent change summary, and relevant code above. Identify the 
most likely root cause in one sentence.
prompt with delimiter pattern (inputS injected)
RD  # Error Log
```text

## Page 15

8 chapter 4 Prompt patterns
[2024-03-15 14:32:01] ERROR DatabaseConnectionError: connection pool exhausted
(pool_size=10, timeout=30s)
[2024-03-15 14:32:01] ERROR Failed to acquire connection after 30000ms
```
---
# Recent Change Summary
```text
Deployed v2.4.1: Added order history endpoint that calls get_user_orders() for
every item in the user's cart on each page load (avg cart size: 8 items)
```
---
# Relevant Code
Function Name: get_user_orders
```python
def get_user_orders(user_id: str) -> list:
with db.connect() as conn:
orders = conn.execute(
“SELECT * FROM orders WHERE user_id = ?”, user_id
)
return process_orders(orders)
```
---
Review the error log, recent change summary, and relevant code above. Identify the 
most likely root cause in one sentence.
The most likely root cause in one sentence.
The delimiter pattern creates clear boundaries around each input source. In this 
example, headings identify the inputs, separators make section transitions obvious, 
and fenced blocks protect logs, summaries, and code from blending into the instruc-
tions. The delimited version makes it easy to
¡	See the structure at a glance.
¡	Update individual data sources independently.
¡	Identify which variable controls which piece of context.
This structure makes prompt templates easier to populate, maintain, and debug. As 
the templates grow more complex, clear sections reduce editing mistakes and make it 
easier to identify which input needs adjustment.
Delimiter discipline keeps multipart prompts maintainable and debuggable at 
scale; once inputs are clearly organized, the next step is applying that same disci-
pline to outputs. This pattern works in any engineering context where content needs

## Page 16

9Template pattern
structural clarity: error log analysis (separating stack traces from recent changes and 
code), test output parsing (organizing failures by type), code review feedback (struc-
turing feedback by category), and API specification design (organizing endpoints by 
resource type).
4.4 Template pattern
The template pattern requests structured output in a fixed schema so results stay con-
sistent across similar tasks. The focus is on using a repeatable pattern to make outputs 
predictable across repeated workflows.
Unlike the delimiter pattern, which organizes inputs, the template pattern controls 
output structure. Instead of relying on the model to choose a useful summary shape, 
you define the sections it must fill.
Apply this pattern when
¡	Outputs need consistent formatting across multiple uses.
¡	Results feed into automated systems.
¡	Multiple team members generate similar content types.
Skip this pattern for one-off creative tasks where flexibility matters more than 
standardization.
NOTE  In production systems, structured outputs are often preferred over 
plain text templates because they are easier to validate and integrate reliably. 
Structured outputs are outside the scope of this book. For that material, see AI 
Engineering in Practice, where code-based examples are covered.
4.4.1 Practical example: Incident postmortem summaries
An engineering manager needs to generate consistent incident postmortem summa-
ries that make the same fields visible every time: what happened, who was affected, why 
it happened, how it was resolved, and what should change next.
prompt without template pattern
RD  # Instructions
Summarize the recent database connection pool exhaustion incident.
 Summary of the Database Connection Pool Exhaustion Incident
The incident was caused by a background job that leaked database connections 
when certain errors occurred. Over time, the leaked connections consumed the fixed-
size pool, leaving new API requests waiting until they timed out.
Engineers recovered service by restarting application pods, which released the stuck 
connections and restored pool availability. Follow-up work should add guaranteed 
connection cleanup, pool usage alerts, and stronger failure-path tests.

## Page 17

10 chapter 4 Prompt patterns
prompt with template pattern
RD  # Instructions
Summarize the recent database connection pool exhaustion incident.
# Output Format
Keep each section to one sentence:
Incident: [Title]
Effect: [Customer or system impact and duration]
Root cause: [The technical cause of the incident]
Resolution: [How it was resolved]
Action item: [One preventative measure to implement]
 Incident: Database connection pool exhaustion caused service degradation.
Effect: Users experienced intermittent errors and slow responses for approximately 
45 minutes.
Root cause: Unreleased database connections caused by a missing close operation 
in a high-traffic code path.
Resolution: The faulty code was patched to properly release connections and the 
pool was temporarily scaled up.
Action item: Implement automated connection leak detection with alerting.
The first response is readable, but the model chooses the structure. The template ver-
sion is easier to compare, reuse, and integrate because each summary uses the same 
fields in the same order. Consistent structure eliminates formatting work and exposes 
missing elements instantly.
TIP  Keep templates specific enough to ensure consistency but flexible enough 
to handle varied content. Use concrete placeholders ([Root Cause], not [Thing 
1]) and limit templates to four to six sections.
Templates deliver consistency by making the output contract explicit. The next pattern 
improves accuracy by changing how the model processes your content, not the output 
format itself.
Templates reliably structure repeatable engineering work: incident summaries, code 
review summaries, deployment checklists, RFC formats, and operational reports. Any 
task that needs the same fields in the same order benefits from this pattern.
4.5 Repetition pattern
The repetition pattern improves model accuracy through a simple mechanism: the 
model reads your full prompt twice before responding.
When important context appears early, this second pass surfaces details the first pass 
missed. Research by Yaniv Leviathan, Matan Kalman, and Yossi Matias at Google Research

## Page 18

11Repetition pattern
found this effect across multiple benchmark-model combinations: prompt repetition 
improved results in 47 of 70 cases, with zero losses, when reasoning was disabled.
The pattern changes only the input, not the output format, making it easy to add to 
existing workflows.
4.5.1 When to use the repetition pattern
Use the repetition pattern when
¡	First-response accuracy matters in nonreasoning configurations.
¡	Important context appears before the main question or task.
¡	The model must retrieve details from the middle of a longer prompt.
¡	A single high-stakes response matters more than token efficiency.
Skip this pattern when
¡	Reasoning or chain-of-thought is already enabled.
¡	Doubling the prompt would push against the context window
¡	Token cost matters in high-volume workflows.
NOTE  Repetition doubles input tokens and can increase latency. In many sys-
tems, input tokens cost far less than output tokens, so the added cost is often 
modest. Very long prompts may still slow down noticeably.
4.5.2 Practical example: Selecting a logging approach
A developer is reviewing four logging strategies for a high-throughput microservice. 
The strategy descriptions appear before the selection question, so the model must retain 
the option details and reason from them when it reaches the final instruction.
Standard prompt without repetition pattern
RD  We are evaluating the following logging approaches for our microservice:
1 Synchronous file logging writes log entries directly to disk on each request.
2 Structured JSON logging formats entries as JSON before writing to a buffer.
3 Asynchronous logging queues entries and writes them in batches off the critical 
path.
4 Remote log aggregation sends entries to an external service via a network call.
Which approach has the lowest performance overhead for a high-throughput service?
 Answer: Asynchronous logging has the lowest performance overhead for a 
high-throughput service.
Why: It removes disk or network I/O from the request path by turning logging into a 
queue operation while a background worker handles writes and batching.
Best practical setup: Use asynchronous, buffered logging and add structured JSON 
when observability matters.

## Page 19

12 chapter 4 Prompt patterns
Tradeoffs: This improves throughput, but it can introduce log loss, ordering ambiguity, 
and backpressure decisions when the queue fills.
repetition pattern applied
RD  We are evaluating the following logging approaches for our microservice:
1 Synchronous file logging writes log entries directly to disk on each request.
2 Structured JSON logging formats entries as JSON before writing to a buffer.
3 Asynchronous logging queues entries and writes them in batches off the critical 
path.
4 Remote log aggregation sends entries to an external service via a network call.
Which approach has the lowest performance overhead for a high-throughput service?
---
We are evaluating the following logging approaches for our microservice:
1 Synchronous file logging writes log entries directly to disk on each request.
2 Structured JSON logging formats entries as JSON before writing to a buffer.
3 Asynchronous logging queues entries and writes them in batches off the critical 
path.
4 Remote log aggregation sends entries to an external service via a network call.
Which approach has the lowest performance overhead for a high-throughput service?
 If the criterion is strictly performance overhead on the request path, the answer is 
asynchronous logging.
A high-throughput service is most sensitive to work that blocks the critical path. Syn-
chronous file logging performs disk I/O per request, creating high and variable over-
head. Structured JSON logging adds a predictable CPU cost for serialization, but that 
work can still sit on the request thread. Remote log aggregation introduces network 
latency, retries, and backpressure unless it is carefully decoupled.
Asynchronous logging has the lowest request-path overhead because the request 
usually performs only an enqueue operation while a background worker handles for-
matting, I/O, and batching. In practice, the best design combines these options: 
structured JSON logs, asynchronous queuing, batched writing, and out-of-band ship-
ping to an aggregation system.
The tradeoffs are log loss risk, ordering ambiguity, and crash loss from in-memory 
buffers. For general high-throughput logging, asynchronous batching should be the 
default; synchronous behavior should be reserved only for exceptional safety-critical 
events.
The baseline answer is correct but compact: it identifies asynchronous logging and 
names the main tradeoffs. The repeated prompt produces a more grounded explana-
tion by comparing all four options against the same criterion: request-path overhead. 
It also connects the recommendation directly to the option wording, especially the

## Page 20

13Self-reflection pattern
phrase off the critical path. Repetition is useful when the first answer is directionally cor-
rect but you need stronger grounding in the specific details provided.
TIP  Keep the repeated prompt identical; do not paraphrase or summarize. 
Accuracy gains come from the model attending to the same tokens again, and 
making prompts longer with filler text produces no gains.
Token efficiency matters most as prompts get longer. For most modern large lan-
guage models, doubling a prompt under 1,000 tokens is usually safe and cost-effective; 
between 1,000 and 3,000 tokens, repetition can still be reasonable. Above 3,000 tokens, 
check your model documentation for context-window limits and consider whether a 
single high-quality pass with explicit emphasis would be more efficient.
repetition variantS
Three variants offer progressively stronger reinforcement for tasks where the standard 
approach alone is insufficient.
Variant Structure Best Used For
Standard Prompt repeated twice, back-to-back Most tasks; clean and unobtrusive
Verbose Prompt, then "Let me repeat that:", then 
prompt again
When explicit signposting helps the model 
register the repetition
x3 Three full repetitions with transition 
phrases
Long list retrieval or tasks with extreme 
middle-context sensitivity
Repetition improves first-pass attention behavior at input time; the next pattern moves 
to output-time quality control by asking the model to critique its first draft. Repeti-
tion applies whenever accurate technical content recall matters: API response parsing 
(extracting specific fields from response schemas), dependency constraint verification 
(ensuring all constraints are addressed), and configuration validation (confirming all 
settings are accounted for).
4.6 Self-reflection pattern
The self-reflection pattern prompts the model to critique its own output immediately 
after generating it, exposing gaps and assumptions that writers (and models) naturally 
miss. Typically paired with Refinement, it creates an evaluation-then-improvement 
workflow.
Use it for complex analysis, strategic recommendations, and high-stakes outputs 
where quality justifies the extra step. Skip it for simple factual queries or urgent work.
4.6.1 Practical example: Technical onboarding plan
A new engineer joining a team needs a structured onboarding plan to become produc-
tive quickly but wants to ensure no critical areas are overlooked before their first sprint.
In the template, replace {{onboarding_context}} with details about the team, code-
base, and technology stack a new engineer is joining.

## Page 21

14 chapter 4 Prompt patterns
initial prompt template
RD  # Team and Codebase Details
```text
{{onboarding_context}}
```
---
# Instructions
Create a structured onboarding plan for this engineer. Keep your response to three 
to four sentences.
prompt with variableS injected
RD  # Team and Codebase Details
```text
Joining a backend engineering team working on a Python microservices architecture 
with three services: auth-service, orders-service, and notifications-service. The stack 
includes FastAPI, PostgreSQL, Redis, and Kubernetes, and the engineer is expected 
to be independently productive by sprint 3 (6 weeks). The first feature assignment is 
a new webhook delivery system in notifications-service.
```
---
# Instructions
Create a structured onboarding plan for this engineer. Keep your response to three 
to four sentences.
 In week 1, build system orientation by understanding service boundaries; data flow 
across auth, orders, and notifications; FastAPI patterns; database schemas; and 
local Kubernetes deployment. In weeks 2 to 3, make guided contributions through 
small fixes while tracing notification flows and learning Redis, async processing, and 
observability practices. In weeks 4 to 6, take ownership of the webhook delivery fea-
ture by drafting the design, API contracts, retry logic, and failure handling with regular 
team feedback. By sprint 3, the engineer should be shipping the webhook system 
independently with idempotency, rate limiting, and monitoring in place.
Self-reflection pattern applied
RD  Could you please self-reflect on your onboarding plan above? Identify what you did 
well and which important elements you may have overlooked. Keep your analysis to 
three to four sentences.
 The plan is strong in sequencing: it moves from system orientation to guided con-
tribution and then ownership while mapping learning to the six-week expectation. It 
also correctly emphasizes production concerns such as idempotency, rate limiting,

## Page 22

15Inversion pattern
and monitoring. But it underspecifies collaboration mechanisms like code reviews, 
pairing, and communication norms, and it leaves tooling onboarding implicit, includ-
ing CI/CD pipelines, deployment workflows, secrets management, and domain con-
text.
The self-reflection preserves what works in the plan while exposing what remains 
implicit: collaboration practices, delivery tooling, and domain context. The initial 
plan has a strong technical sequence, but the critique shows that early productivity also 
depends on how the engineer works with the team and ships through the real produc-
tion pipeline.
The next step, the refinement pattern, takes those insights and incorporates them 
into a stronger plan.
Self-reflection finds gaps through internal critique; inversion finds gaps through exter-
nal challenge. Both reveal what you missed. Self-reflection works anywhere completeness 
matters: architecture designs, API specs, database schemas, deployment plans.
4.7 Inversion pattern
The inversion pattern flips from Task > Execution to Content > Interrogation. Instead 
of telling the model what to do, you give it your content and ask it to generate ques-
tions that expose blind spots and weaknesses. The model's output becomes questions 
and critiques rather than completed analysis.
Why? Models generate analytical perspectives you don't naturally produce. A skepti-
cal stakeholder, a technical implementer, and a security officer each ask questions your 
own review misses.
NOTE  Inversion can be combined with role assignment, but the two operate 
independently. Role assignment shapes the domain perspective; inversion 
determines whether output is structured as questions or analysis.
Use inversion when you need external perspective on existing content, want to surface 
knowledge gaps before high-stakes presentations, or need to generate complementary 
materials like interview questions or FAQ entries. Skip it for simple factual content, 
urgent tasks, or when external perspectives won't improve outcomes.
Inversion typically initiates multistep workflows: the model generates questions, 
you answer them, and then the refinement pattern incorporates those answers into 
improved content.
4.7.1 Practical example: Architecture proposal review
A lead engineer has drafted a proposal to migrate a monolithic application to a micro-
services architecture and wants to surface objections from different stakeholder per-
spectives before presenting to the engineering organization.
In the template, replace {{architecture_proposal}} with the technical proposal, 
RFC, or architectural decision document you want examined from multiple external 
perspectives.

## Page 23

16 chapter 4 Prompt patterns
initial prompt template
RD  # Architecture Proposal
```text
{{architecture_proposal}}
```
---
# Instructions
Generate challenging questions from three different perspectives: a security engi-
neer focused on data integrity and attack surface risk, a site reliability engineer 
focused on operational complexity and system reliability, and a junior developer fo-
cused on team capability and knowledge transfer.
Keep responses to two to three questions total, with each question as one sentence.
prompt with variableS injected
RD  # Architecture Proposal
```text
Migrate the monolithic Rails e-commerce application to a microservices architec-
ture, splitting it into five services: user-service, product-service, order-service, pay-
ment-service, and notification-service. Migration is to be completed over six months.
Expected outcomes: Independent deployability, improved scalability for peak traffic, 
and a 40 percent reduction in deployment lead time.
```
---
# Instructions
Generate challenging questions from three different perspectives: A security engi-
neer focused on data integrity and attack surface risk, a site reliability engineer 
focused on operational complexity and system reliability, and a junior developer fo-
cused on team capability and knowledge transfer.
Keep responses to two to three questions total, with each question as one sentence.
 Security Engineer: How will you preserve transactional integrity and prevent data 
inconsistency across distributed services during partial failures or replay attacks?
Site Reliability Engineer: How will you manage inter-service dependencies to avoid 
cascading failures while maintaining acceptable latency under peak load?
Junior Developer: How will the team handle the cognitive load of debugging, onboard-
ing, and building shared understanding across five separate codebases?
The inversion raises concerns the original proposal does not address: transactional integ-
rity under failure, cascading service dependencies, peak-load latency, and the cognitive 
load of five separate codebases. These questions turn a high-level migration goal into 
concrete risks that engineering leadership must resolve before approving the plan.

## Page 24

17Refinement pattern
Inversion reveals blind spots through external perspectives; refinement then turns 
those discovered weaknesses into concrete revisions. Inversion is valuable whenever 
external critique strengthens technical work: architecture migration reviews (testing 
transactional integrity and operational risk), infrastructure scaling proposals (ques-
tioning reliability under load), API design evaluation (identifying usability concerns 
from consumer perspectives), and code refactoring plans (surfacing backward compat-
ibility risks).
4.8 Refinement pattern
The refinement pattern is the implementation phase of multistep workflows and 
should never be used in isolation. After self-reflection identifies gaps, refinement 
addresses them. After inversion generates challenging questions, refinement incorpo-
rates your answers into improved content.
Apply it whenever preceding analysis has produced specific, actionable feedback. 
Skip it when the initial output already meets requirements or when preceding analysis 
was too vague to drive meaningful change.
Figure 4.2 shows how self-reflection, inversion, and refinement work together as an 
evaluation-to-improvement loop.
HUMAN
Writes prompt requesting a task
AI
Generates initial response
Path A: Self-Reflection + Refinement Path B: Inversion + Refinement
HUMAN
Self-Reflection Pattern
Asks AI to self-reflect on the response
AI
Identifies gaps, assumptions, and weaknesses
HUMAN
Refinement Pattern
Requests refinement based on the critique
AI
Produces final improved response
HUMAN
Inversion Pattern
Asks AI to generate questions about the
output in order to refine it
AI
Generates questions that expose gaps,
risks, and assumptions
HUMAN
Refinement Pattern
Answers the questions and requests refinement
Figure 4.2 Evaluation-to-improvement workflow from initial output to refined result.

## Page 25

18 chapter 4 Prompt patterns
4.8.1 Practical example: API documentation improvement
A developer has written documentation for a REST API endpoint and wants to improve 
it systematically before publishing to the team's developer portal.
In the template, replace {{documentation_content}} with the API documenta-
tion, technical write-up, or engineering reference material you want to systematically 
improve through analysis and refinement.
initial prompt template
RD  # API Documentation
```markdown
{{documentation_content}}
```
---
# Instructions
Please evaluate this documentation and keep your response to three or four sen-
tences.
prompt with variableS injected
# API Documentation
```markdown
POST /orders
Creates a new order. Send order data in the request body. Returns the created order.
```
---
# Instructions
Please evaluate this documentation and keep your response to three to four sen-
tences.
 This documentation is minimal to the point of being underspecified. It lacks es-
sential details such as the request schema, required and optional fields, authen-
tication requirements, status codes, and example requests or responses. Without 
error handling descriptions or a concrete JSON example, integration would require 
unnecessary guesswork. At a minimum, it should include field definitions, request 
and response examples, and the expected response structure.
Self-reflection applied
RD  Please reflect on this API documentation. What important elements might be missing 
that would help a developer use this endpoint correctly?
Keep your analysis to two to three sentences.

## Page 26

19Comment-driven generation
 The documentation omits the request schema, including required fields, data types, 
and validation rules, which are essential for constructing a valid request. It also 
lacks authentication details, status codes, and possible error responses, leaving 
developers uncertain about how to handle failures. Including example requests and 
responses would significantly improve clarity and usability.
refinement pattern applied
RD  Based on your self-reflection, please refine the original API documentation to address 
the missing elements you identified. Preserve the concise, developer-focused tone while 
adding the practical elements you noted as missing. Keep the refined version concise.
 POST /orders
Creates a new order.
Authentication: Bearer token required.
Request body (application/json):
```json
{
“customer_id”: “string”,
“items”: [{ “product_id”: “string”, “quantity”: 1 }],
“total_price”: 49.99
}
```
Responses: 201 Created returns the created order object; 400 Bad Request indi-
cates invalid input data; 401 Unauthorized indicates a missing or invalid token.
Refinement turns the critique into a usable API reference without expanding the docu-
ment unnecessarily. The revised version adds the missing request structure, bearer authen-
tication, and response behavior while preserving the concise developer-focused tone.
Refinement excels when feedback is specific enough to act on directly. In teams, 
comment-driven workflows scale this discipline. Apply it to incident postmortems, per-
formance optimization, pull request feedback, and code review responses.
4.9 Comment-driven generation
I (Richard Davies) developed comment-driven generation to handle multiple targeted 
modifications to source code and documentation. Individual prompts for each change 
work, but batching all the feedback into a single pass is more efficient and keeps 
related changes in context. Each comment is anchored to a selected passage, making it 
clear which content needs improvement and why.
The typical workflow is
1 Comment-driven generation to organize feedback
2 (Optional) Inversion pattern to generate resolution recommendations
3 Refinement pattern to implement improvements

## Page 27

20 chapter 4 Prompt patterns
Figure 4.3 shows how selected text and reviewer comments become targeted recom-
mendations before refinement updates the draft.
Input
Provide the draft
content and reviewer
comments anchored
to specific text.
Draft Document (Excerpt)
This RFC proposes
adding rate limiting
to our public API. 
Rate limiting is
important because
our API is getting
more traffic.
We will implement
a solution that
handles this.
The implementation
will be done in the
next sprint.
Reviewer Comments
Too vague – specify
the problem
evidence (e.g.,
traffic numbers,
error rates, or SLA
breaches) 
Underspecified –
state the proposed
approach (token
bucket, sliding
window, etc.) and
enforcement layer 
Missing scope –
include affected
endpoints,
thresholds, and
rollout plan 
Anchored
Reviewer
Comments
Each comment
is explicitly
anchored to
the selected
passage.
Anchors
“We will
implement a
solution that
handles this.”
(Lines 3)
“The
implementation
will be done in
the next sprint.”
(Lines 4)
“Rate limiting
is important
because our
API is getting
more traffic.”
(Lines 2)
Recommendations
Interpret each
comment and
provide targeted
recommendations.
Targeted
Recommendations
Add concrete
evidence such as
request volume
growth, 429/5xx rates,
latency effect, or
SLA breaches to
justify the change.
Define affected
endpoints, rate limit
thresholds and tiers
 exceptions, and a
phased rollout plan
with monitoring and
rollback criteria.
Optional:
Inversion
Generate
complementary
questions or
perspectives that
may reveal
additional
considerations.
Refinement
Apply the
recommendations
to revise and
strengthen the
draft.
Apply
Improvements
Add traffic metrics,
error rates, or SLA
effect that justify
rate limiting.
Address
Evidence
Gap
Add
Technical
Detail
Define the
algorithm,
enforcement layer,
and supporting
infrastructure.
Define
Scope
Specify endpoints,
thresholds, tiers,
and rollout plan
with monitoring.
Updated Draft
Produce the
improved version
of the document.
Updated Draft
(Excerpt)
This RFC
proposes adding
rate limiting to our
public API. 
Our API traffic has
grown 280% in 6
months, with a
22% increase in
429 errors and
multiple SLA
breaches.
 
We will implement
a token bucket
rate limiting
enforced at the
API gateway
using Redis for
counters. 
We will roll out in
phases: start with
read endpoints at
100 req/min per
IP, then write
endpoints at
20 req/min. Full
rollout in 4 weeks
with monitoring
and rollback plan. 
Outcome: Specific, anchored feedback drives precise recommendations and focused
revisions, producing higher-quality documents faster.
Specify the rate
limiting algorithm
(e.g., token bucket
or sliding window)
and the enforcement
layer (e.g., API
gateway, service
middleware) and
backing store
(e.g., Redis).
Figure 4.3 Comment-driven generation workflow from anchored feedback to updated draft.

## Page 28

21Comment-driven generation
Use it when content needs targeted improvements rather than a full rewrite or when 
working with teams that need a structured review workflow.
TIP  Specific comments like "lacks supporting evidence for this claim" gener-
ate useful recommendations. Vague feedback like "this needs work" produces 
generic suggestions that don't drive meaningful improvement.
4.9.1 Practical example: Technical Request for Comments review
An engineer has written a Request for Comments (RFC) document proposing rate lim-
iting for the public API and received reviewer comments that identify specific sections 
that need improvement before the RFC can be approved.
In the template, replace {{draft_content}} with the technical document, RFC, 
design doc, or engineering proposal that needs targeted improvements based on spe-
cific reviewer feedback.
initial prompt template
RD  # Content
```markdown
{{draft_content}}
```
---
# Reviewer Comments
```text
{{reviewers_comments}}
```
---
# Instructions
Review each reviewer comment about the selected content and recommend how to 
resolve it. Keep your response to two to three sentences per comment.
prompt with variableS injected
RD  # Content
```markdown
This RFC proposes adding rate limiting to our public API. Rate limiting is important 
because our API is getting more traffic. We’ll implement a solution that handles this. 
The implementation will be done in the next sprint.
```
---
# Reviewer Comments
```text

## Page 29

22 chapter 4 Prompt patterns
Selected text: “Rate limiting is important because our API is getting more traffic.”
Comment: “Too vague; specify the evidence for the problem (e.g., actual traffic num-
bers,
error rates, or SLA breaches) that justify this change.”
---
Selected text: “We will implement a solution that handles this.”
Comment: “Underspecified: the RFC must state the proposed technical approach”
(token bucket, sliding window, etc.) and the enforcement layer.”
---
Selected text: “The implementation will be done in the next sprint.”
Comment: “Missing scope definition: RFCs should include affected endpoints and 
rate limit thresholds, and rollout plan.”
```
---
# Instructions
Review each reviewer comment about the selected content and recommend how to 
resolve it. 
Keep your response to two to three sentences per comment.
 The reviewer is correct on all three points; the RFC needs more specific evidence, 
technical detail, and implementation scope.
1 “Rate limiting is important because our API is getting more traffic.” Ground the 
claim in observable evidence, such as request volume growth, increasing 429 or 
5xx errors, latency degradation, or SLA breaches.
2 “We will implement a solution that handles this.” Replace the placeholder with a 
clear proposal: the rate limiting algorithm, enforcement layer, and supporting infra-
structure such as Redis for distributed counters.
3 “The implementation will be done in the next sprint.” Timing is not enough. Define 
affected endpoints, exact thresholds, tiering or exceptions, and a phased rollout 
plan with monitoring and rollback criteria.
Comment-driven generation turns scattered review notes into targeted revision guid-
ance. The response keeps each comment anchored to the original selected text and 
identifies the specific gap: missing evidence, missing technical approach, or missing 
implementation scope.
This structure prevents generic revision advice. Instead of saying the RFC needs 
improvement overall, it shows exactly what to add: operational metrics, algorithm and 
enforcement details, affected endpoints, thresholds, and rollout criteria.
Next, apply refinement to implement these recommendations and update the RFC. 
The workflow completes when structured feedback becomes concrete improvements.

## Page 30

23Summary
Comment-driven workflows excel when feedback is specific and anchored to actual 
text. This discipline scales across technical work: consolidating code reviews, critiquing 
RFCs, fixing security findings, and improving performance analysis.
4.9.2 Hands-on practice
Apply the full chapter as a single workflow by combining multiple patterns in each 
challenge. For each exercise, start with a baseline prompt, document the first output, 
then iterate with the specified patterns and compare quality, reliability, and effort.
1 Use role assignment and template pattern to generate a PR description for a 
database schema migration, then apply self-reflection and refinement to improve 
clarity for reviewers with different levels of familiarity with the schema.
2 Use the delimiter pattern to organize an error log, a stack trace, and a recent 
deployment diff into separate delimited sections, then apply the repetition pat-
tern to improve first-pass accuracy when diagnosing the root cause.
3 Draft a proposal for introducing a Redis caching layer to reduce database load, 
run the inversion pattern from the perspective of a security engineer and a site 
reliability engineer, then use the refinement pattern to address both sets of 
concerns.
4 Take a draft technical RFC for a new authentication flow, apply comment-driven 
generation to at least three selected passages, implement the recommended 
improvements, and compare before-and-after quality.
5 Draft a runbook for a database failover procedure using role assignment and the 
template pattern, then run self-reflection to identify missing edge cases or recov-
ery steps, and refine the runbook to close those gaps.
After practicing these integrated workflows, the summary condenses the chapter 
into practical takeaways you can reuse when selecting patterns under real delivery 
constraints.
You now have eight proven patterns across three categories: structural, contextual, 
and transformational. They work independently or in combination: self-reflection iden-
tifies gaps that refinement fixes; inversion surfaces blind spots that comment-driven 
generation organizes into actionable feedback.
Summary
¡	Systematic patterns eliminate trial-and-error prompting. Role assignment acti-
vates domain expertise immediately, while delimiter organization prevents tem-
plate errors that waste revision cycles.
¡	Template and repetition patterns ensure professional consistency. Structured 
outputs integrate directly with business workflows, and repeated prompts can 
improve first-response accuracy in nonreasoning configurations.

## Page 31

24 chapter 4 Prompt patterns
¡	Self-reflection and inversion patterns catch expensive mistakes before imple-
mentation. Systematic evaluation reveals overlooked gaps while external ques-
tioning exposes blind spots that internal review misses.
¡	Multistep workflows combine patterns for complex challenges. Self-reflection 
identifies weaknesses that refinement systematically fixes, while inversion and 
comment-driven generation expose and organize gaps before revision.
¡	Pattern mastery transforms AI interaction from unreliable iteration into predict-
able professional results. Transferable methodologies work across domains, elim-
inating costly revisions while ensuring consistent quality outcomes.

## Page 32

An important detail can get lost in a crowded context window. Explore how to 
select, compress, and route context to keep relevant information available as tasks 
unfold.

## Page 33

26
Context management  
and orchestration
This chapter covers
¡	Context management techniques: selection, 
writing, compression, and isolation 
¡	Context orchestration models and mechanisms 
¡	Coordination patterns for multi-agent systems 
¡	Interoperability protocols for agentic systems 
LLM-based systems supply to the model six context sources: instructions, external 
knowledge, tools, memory, state, and the user prompt. These sources provide the 
raw material for every context window, and their effectiveness depends on how that 
material is handled during execution. Context management and context orches-
tration are the two functional layers of the context engineering stack that govern 
this process covered in this chapter. The context management layer assembles and 
maintains the window for a single model call through selection, writing, compres-
sion, and isolation. It treats the context window as a scarce execution surface. The 
context orchestration layer routes context across the steps, agents, tools, and user 
interfaces of a multi-step execution. The closing sections cover multi-agent coor-
dination patterns and the protocols used to exchange context across agents, user 
interfaces, editors, and external components.
Chapter 7 from Context 
Engineering by Boni García

## Page 34

27
Context management
7.1 Context management
Every model call is constrained by three limits: the finite context window, the token 
budget, and the attention budget [57]. The context window is the hard ceiling imposed by 
the model: the maximum number of tokens a single call can carry. The token budget 
is the softer ceiling the system sets for itself, that is, the share of that window a given 
call is allowed to use, based on cost-per-token and latency targets. It normally sits well 
below the context window limit. The attention budget is the subtlest constraint: the 
model distributes a fixed attention capacity across the window, so extra tokens divide 
attention across more content. Unnecessary tokens increase latency and cost, while 
marginal tokens dilute the salience of critical instructions, evidence, and state.
Context management addresses these three limits by determining what information is 
selected, written, compressed, or isolated at each step. Its goal is to provide a context 
representation that is relevant, economical, and aligned with the task. Context engi-
neering is framed as a multi-objective optimization problem, and context management 
is where that optimization is carried out for an individual invocation.
This book organizes its discussion of context management around four complemen-
tary techniques: selection, writing, compression, and isolation [58]. Figure 7.1 illustrates the 
four techniques and the operational challenges they address. Sections 7.2 to 7.5 analyze 
their guiding principles, as well as implementation techniques.
Context selection
Filesystem
✔✘✘
1 2 3
Filtering
Prioritization
Context writing
Retrieval
External storage
Scratchpads
Context isolation
AI agent
AI agent
Subagents
…
State partition
Environment sandboxing
Summarization
Context compression
Trimming
LLM
Observation masking
Figure 7.1 Context is managed through four complementary techniques: selection chooses relevant tokens for 
the active prompt, writing persists state to external storage, compression condenses wordy history, and isolation 
divides complex tasks across separate context windows
Production systems combine these four techniques into a single runtime pipeline. 
Other practitioner accounts describe the same four moves under different names: 
just-in-time retrieval, structured note-taking, compaction, and subagent architectures 
[57]. For a deeper look into the platforms and tools that support these techniques, see 
appendix A.13.

## Page 35

28 chapter 7 Context management and orchestration
One example runs through the sections that follow. A customer support assistant 
answers questions about orders, billing, and returns. It reads ticket threads, looks up 
account records, consults policy documents, and can issue a refund through a tool.
7.2 Context selection
Context selection, also called context assembly, is the practice of deciding which informa-
tion enters the model context for a specific invocation. Its purpose is to maximize the 
utility of the tokens that the model must attend to.
Context selection becomes critical when an agent shows symptoms of distraction. 
These may include ignored instructions, hallucinated tool arguments, contradictory 
statements, and failure to use evidence present in the prompt. 
7.2.1 Principles
Informativity over exhaustiveness demands the smallest set of high-signal tokens sufficient 
for reliable decision-making. Exhaustive loading increases the risk that the model 
attends to stale, contradictory, or marginal evidence. A practical test is simple: if a piece 
of information cannot alter the next model output, it belongs outside the active prompt.
Position-aware placement optimizes where content resides. Long prompts exhibit a 
lost in the middle effect, in which information at the beginning and end exerts greater 
influence than information in the middle [12]. Critical instructions, schemas, and 
task objectives belong in these attention-favored boundary positions. Long supporting 
material can reside in the middle if bracketed by an overview at the beginning and a 
reminder of decision criteria at the end.
Iterative curation treats context selection as a continuous process that runs through-
out the agent’s execution. Agents operate in loops in which every action can produce 
new candidates for inclusion in the context, including retrieved passages, tool results, 
user clarifications, intermediate decisions, errors, and memory updates. The selected 
context should therefore be revised at each step. New evidence can be promoted into 
the working set, outdated evidence can be removed, and resolved intermediate details 
can be replaced by a compact state.
Progressive disclosure reveals information in stages, so an agent pulls instructions, 
knowledge, data, or tools into its context window when the task requires them. Adapted 
from user experience design [59], progressive disclosure ensures that each layer of 
detail costs tokens only when the agent commits to using it. Agent skills apply the prin-
ciple in three layers [17]:
1 Discovery—The agent sees only lightweight metadata for each available skill, essen-
tially a name and a short description of the situations in which the skill applies.
2 Activation—Once a skill looks relevant to the current task, the agent reads its full 
instruction file into the context window.
3 Execution—The agent opens the bundled files, scripts, examples, or reference 
documents that the instruction file points to, and only when the work reaches 
them.

## Page 36

29
Context writing
The same three layers apply well beyond skills. A memory store can expose an index 
before individual records, a retrieval layer can expose titles and abstracts before full 
documents, and a tool registry can expose names and one-line summaries before com-
plete argument schemas.
7.2.2 Techniques
Retrieval locates candidate information outside the context window. RAG systems 
perform retrieval through embeddings, graph traversal, or hybrid search. In 
agentic systems, retrieval is often just-in-time. The agent starts with lightweight 
references such as file paths, memory keys, URLs, or source IDs, and loads the 
underlying content only as the task unfolds, rather than pulling large corpora into 
the window at startup.
Filtering removes low-quality candidates before prompt assembly, reducing context 
distraction and context clash. Filters operate across three dimensions: relevance filters 
(semantic similarity thresholds, required keywords, and metadata constraints), qual-
ity filters (freshness cutoffs, deduplication, and authority ranking), and trust filters 
(source allowlists and prompt injection scanners).
Prioritization orders the remaining context to fit within a token budget. When filtered 
candidates exceed the available budget, the system decides which items appear in full, 
which appear as summaries, which appear only as references, and which are deferred. 
The highest-priority context normally includes the active task, instructions, user con-
straints, and the most recent state needed to continue execution. Tool outputs are 
ranked by how live they are. The result of the call the agent just made usually belongs in 
full, since the next decision depends on it, while older observations drop to a summary 
or a stored reference as soon as the agent has acted on them.
For the support assistant, selection means deciding whether to include the entire 
ticket thread or just the last three exchanges in a call, along with the one refund policy 
clause that applies to the customer’s region. 
7.3 Context writing
Context writing is the practice of saving useful context outside the active context win-
dow so that an agent can recover the information later through tool calls, retrieval, or 
direct file reads. This technique transforms the active prompt into a compact work-
ing surface containing the current state, pointers, and next-step data, while preserving 
full-fidelity history in external storage.
Context writing becomes essential as prompt utilization approaches the point where 
model attention and reasoning degrade. Writing and compression relieve context pres-
sure in different ways. Writing comes first as a lossless action, moving material out of the 
active prompt while keeping it intact in storage. Compression comes later, when active 
context still exceeds limits, and discards detail by construction. Compressing before 
writing permanently destroys recoverable state.

## Page 37

30 chapter 7 Context management and orchestration
7.3.1 Principles
Recoverability is the first requirement. Written context must be straightforward to discover, 
inspect, and reload into the active prompt. Saved artifacts should include stable identifi-
ers, timestamps, source references, ownership metadata, and clear applicability descrip-
tions. A large store that cannot be navigated creates another form of context noise.
Writing is commonly used to offload information before summarization or masking, 
making fidelity at the boundary the next concern. The external store must preserve exact 
details that summaries discard, such as file paths, error strings, user constraints, data 
schemas, command outputs, and citations. The prompt holds a lightweight reference, 
while the stored artifact serves as the authoritative source of truth.
Separation of lifetimes keeps temporary scratchpad data, active session variables, dura-
ble user memory, and compliance records in distinct stores or namespaces. A tempo-
rary plan can be purged when a task completes, while user preferences and audit logs 
require explicit retention and access policies.
Controlled mutation governs how a store changes over time. Written context should 
not accumulate as unbounded, append-only logs that become difficult to parse and 
search. Agents should update structured schemas, rotate large observations into dis-
crete files, deduplicate stable facts, and explicitly mark superseded records.
Finally, least exposure applies because persistent context may contain sensitive user 
data, credentials, or proprietary tool outputs. The system should expose only the 
records required for the immediate task and enforce access controls externally.
7.3.2 Techniques
Filesystem-based context gives agents a familiar storage substrate for overflow context. 
Large tool results, logs, and generated artifacts can be written to disk, while reusable 
guidance is stored as instruction files. Structured directory layouts (such as scratch/ 
for temporary notes, tool_outputs/ for execution data, and skills/ for procedural 
instructions) allow agents to use predictable tools like glob, grep, and bounded file 
reads.
External storage involves choosing stores based on specific access patterns. Vector 
databases support semantic similarity search across historical interactions and notes; 
graph databases preserve entity relationships and task dependencies; relational data-
bases enforce schema integrity, filtering, and auditability; and object stores handle 
large binary payloads and raw documents.
Working scratchpads provide a temporary buffer for intermediate reasoning artifacts, 
partial calculation results, checklists, and execution plans. In long-horizon workflows, 
the agent rereads and updates its scratchpad in structured JSON or sectioned Mark-
down, so it doesn’t have to carry its entire conversational history in every prompt.
When our customer support assistant pulls an extensive order history, context writ-
ing offloads the full record to storage while placing only a pointer to it and the active 
order ID in the prompt. This approach preserves the historical details without filling 
the context window.

## Page 38

31
Context compression
7.4 Context compression
Context compression reduces the number of tokens in the active context, while preserv-
ing the information needed to continue the task. The technique applies when the con-
text keeps growing and the accumulated content remains relevant. In that situation, 
selection alone falls short because removing material would disrupt task continuity. 
Compression and deletion are different operations. Deletion removes material from 
the active context. Compression transforms material into a smaller representation. The 
distinction matters because compressed context becomes part of the model’s working 
memory and can influence every later decision.
7.4.1 Principles
Preservation of task-critical detail sets the boundary. Compression should protect informa-
tion that cannot be easily reconstructed. User constraints, system instructions, archi-
tectural decisions, tool schemas, file paths, identifiers, error messages, and current task 
state deserve special handling.
Freeform summaries hide their own omissions, making a case for structured represen-
tation. A structured summary makes missing information visible by requiring explicit 
fields such as session intent, decisions made, files read, files modified, current state, 
open problems, and next steps.
Incremental compression limits how much history is rewritten at once. Re-summariz-
ing the full history at every step causes summary drift, where successive rewrites distort 
original facts. A resilient strategy summarizes only the newly accumulated span of mes-
sages and merges it into the persistent summary, ensuring no portion of the history is 
summarized more than once. Each merge should deduplicate stable facts and preserve 
identifiers verbatim.
Explicit triggering determines when compression fires. Compression should happen 
for a visible reason. Common triggers include
¡	Fixed thresholds, set above the offloading threshold discussed in section 7.3 so 
that writing has already done what it can.
¡	Sliding window limits keep the most recent turns plus a persistent summary.
¡	Task-boundary triggers compress after a coherent phase, such as research, plan-
ning, implementation, or testing.
¡	Importance-based triggers compress the least valuable spans first and protect the 
ones carrying decisions or constraints.
Functional evaluation determines whether the compression worked. Compression qual-
ity is measured by task continuation, and textual similarity to the original span is only 
a partial signal. A summary can look faithful while losing the one detail needed to con-
tinue. Probe-based evaluations help here, since they assess whether the compressed 
context preserves factual recall, artifact state, current plan, decision rationale, and 
adherence to instructions.

## Page 39

32 chapter 7 Context management and orchestration
7.4.2 Techniques
Summarization uses a model to distill prior interaction history, tool outputs, or phase 
results into a shorter representation. For long sessions, anchored iterative summari-
zation (described in section 7.4.1) is safer than regenerating the whole summary after 
every compression event. Summarization also works well at boundaries, such as after a 
token-heavy search tool call, after a research phase, or before handing work from one 
agent to another.
Trimming removes content without rewriting it. Common strategies keep the most 
recent turns, drop low-value intermediate reasoning, prune old tool observations, or 
retain only the messages that match a relevance rule. Trimming is cheaper and more 
predictable than summarization, as well as less forgiving. A deleted file path, error mes-
sage, or design decision is gone unless the agent can retrieve the detail again. For that 
reason, trimming works best when the system maintains critical state outside the mes-
sage list, such as a task plan, artifact index, or explicit file-state record.
Observation masking applies to tool results in an execution trace. When a tool returns 
thousands of tokens from which an agent extracts a single fact, masking replaces the 
bulky observation in the active prompt with a concise summary and a storage pointer. 
The trace retains execution provenance at a fraction of the token cost. Recent observa-
tions, unresolved errors, and evidence still needed for active reasoning stay unmasked. 
Duplicate outputs, boilerplate, and resolved logs are the first candidates.
That pointer ties masking to context writing, and some frameworks call the com-
bination offloading [60]. The two names describe the same operation from opposite 
ends. Masking describes what shrinks in the prompt, and offloading describes where 
the removed content goes. Without the write, masking is lossy deletion, since the dis-
carded output cannot be recovered.
A support thread that has run for three weeks is a good candidate for compression: 
the early exchanges still shape the outcome but no longer justify the tokens they con-
sume. Section 7.9.1 applies compression to a long conversation history and checks what 
survives it. 
7.5 Context isolation
Context isolation separates work into distinct context windows so that unrelated or com-
peting information does not occupy the same working set. While selection, writing, 
and compression manage tokens within or around a single context, isolation restruc-
tures the task itself across multiple bounded execution contexts. Each isolated unit 
receives only the instructions, tools, data, and state needed for its own objective.
Unlike prompt-level techniques, isolation operates at the architectural level. A 
single overloaded agent is replaced by a coordinator and one or more bounded exe-
cution contexts. The coordinator owns task decomposition, dependency ordering, 
result merging, and final decisions. Each bounded unit, typically a subagent running 
in its own context window, does the local work and returns a compact result. Detailed

## Page 40

33
Context isolation
exploration, tool calls, intermediate failures, and local evidence remain outside the 
parent context.
7.5.1 Principles
One context, one concern is the starting rule. A research context gathers evidence. A cod-
ing context modifies files. A testing context runs validation. A security context inspects 
permissions and attack surfaces. Combining these concerns recreates the same con-
text bloat and authority confusion that isolation is meant to avoid.
Least context follows from it. An isolated unit should receive only the instructions, 
tools, files, memories, and runtime values required for its objective. Tool restrictions 
belong in configuration, where the harness can enforce them, and prompt text alone is 
not a sufficient control. File access should be scoped to the directories needed for the 
task, and memory writes should use namespaces or workspaces owned by the isolated 
unit.
Authority separation keeps instructions, retrieved evidence, tool observations, user 
data, and runtime configuration out of a single undifferentiated prompt. Untrusted 
content retrieved from the network should never reach privileged control paths. Keep-
ing it out is the main structural defense against prompt injection. Runtime context, 
such as user identifiers, roles, feature flags, and API connections, should surface only 
when a tool, middleware layer, or policy decision requires it.
A structured return defines the output contract that bridges isolated contexts. A sub-
agent should return the objective, status, key findings, evidence references, artifacts 
written, decisions made, unresolved problems, risks, and recommended next action. 
Raw logs, full search results, complete file contents, and exploratory reasoning stay in 
the child workspace until the coordinator explicitly retrieves them.
Justified overhead is a check on the whole approach. Isolation adds coordination costs 
because the coordinator has to decompose tasks, pass along constraints, merge outputs, 
resolve conflicts, and handle failures. Those costs pay off when a single context would 
exceed the model’s degradation threshold, when independent subtasks would com-
pete for attention, or when safety boundaries matter. For small tasks, a single curated 
context is simpler and more reliable.
7.5.2 Techniques
Subagents isolate context by assigning bounded subtasks to separate agents. A coordi-
nator agent defines the objective, provides the minimum necessary input, and receives 
a compact result. Each subagent keeps its own context window, instructions, tool calls, 
intermediate observations, and local reasoning path; the coordinator never sees the 
full trajectory. A good subagent boundary covers a single concern, such as research, 
coding, testing, security review, or data analysis. Each subagent should receive a nar-
row tool set and an explicit output contract. Subagents improve focus at the cost of 
coordination, so dependent subtasks need an explicit order to prevent an inconsistent 
intermediate state [61].

## Page 41

34 chapter 7 Context management and orchestration
State partitioning isolates context by storing agent state in structured fields and expos-
ing only selected fields to the model. A state object can contain messages, plans, tool 
outputs, artifacts, user preferences, memory handles, and execution metadata. The 
context manager decides which fields to include in the prompt at each step. A parti-
tioned state prevents the message list from becoming the only memory structure. Mes-
sages carry conversational context, artifacts track generated files, tool results store raw 
observations, and summaries hold compressed history. A given step may need the sum-
mary and the active task while the complete artifact index and the full set of tool results 
stay out of the prompt.
Environment sandboxing isolates context by moving execution state into a live envi-
ronment that the model acts on without loading the full state into its prompt. While 
filesystem storage parks static content, a sandbox maintains active runtime state, 
such as process memory, browser sessions, database connections, and in-memory 
dataframes. The agent issues commands, the environment executes them, and only 
compact return values or summaries enter the prompt. A large dataset can persist 
across dozens of steps while the prompt carries only its schema and row counts. Iso-
lation also serves as a safety boundary because untrusted code and side effects stay 
confined to the sandbox.
When issuing a refund, the support assistant benefits from a boundary. A subagent 
holding the refund tool, the order record, and the policy needs neither the browsing 
history nor the ability to email the customer. 
7.6 Context orchestration
Context orchestration is the routing layer of the context engineering stack. Where con-
text management decides what enters a single context window, orchestration deter-
mines which step executes next, how work is delegated, and how intermediate results 
move across components.
The management and orchestration layers communicate through the runtime state 
object. The orchestrator records the current execution plan, completed steps, and inter-
mediate results in this state. The context manager then reads the state, extracts the 
specific slice required for the next invocation through selection, writing, compression, 
or isolation, and writes back the new outputs.
Agentic orchestration treats context as a dynamic resource that evolves through-
out execution. In simple single-turn applications, context is assembled once, pro-
cessed by the model, and discarded after the response. By contrast, agentic systems 
follow a multi-step execution model in which an agent retrieves knowledge, calls 
tools, updates state, delegates to subagents, solicits user feedback, or runs validation 
loops [62]. Each action can introduce new evidence, invalidate prior assumptions, or 
alter the next decision. In our customer support assistant, orchestration determines 
whether a ticket proceeds directly to an answer, routes through policy validation, or 
escalates to a human operator.

## Page 42

35
Context orchestration
7.6.1 Orchestration models
An orchestration model describes how an agentic system controls execution at runtime. It 
explains where decisions are made, how the next step is selected, how tools or agents 
are invoked, and how intermediate context moves between steps. Orchestration mod-
els complement the framework taxonomy which classifies frameworks and platforms 
by their primary purpose. A single framework can support several orchestration mod-
els, and a production system can combine several models within the same architecture. 
Table 7.1 summarizes the four models.
Table 7.1 Comparison of the four orchestration models, by their control logic, the frameworks and 
platforms that exemplify each one, and the tradeoff each one carries
Model Control logic Frameworks and platforms Main tradeoff
Imperative Application code LangChain, LlamaIndex, 
Spring AI, Pydantic AI, AI SDK
Fine-grained control, harder to 
inspect as the system grows
Graph 
based
A graph, state 
machine, or directed 
execution plan
LangGraph Explicit transitions, less room for 
paths nobody planned
Agent 
driven
A model deciding 
the next step
CrewAI, Agent Develop-
ment Kit, Microsoft Agent 
Framework, Agno, Parlant, 
DeepAgents
Flexible, needs budgets and stop 
conditions enforced outside the 
model
Platform 
mediated
A platform runtime 
or design surface
Dify, LangFlow, Flowise, 
Zapier, n8n, Temporal
Fast to assemble, constrained by 
what the platform exposes
With imperative orchestration, control logic is written directly in a general-purpose pro-
gramming language, such as Python, JavaScript, or Java. Agents, tools, retrievers, vali-
dators, and model calls are invoked as functions or services. Control flow is expressed 
with ordinary constructs such as conditionals, loops, exceptions, and asynchronous 
execution. AI application frameworks such as LangChain and LlamaIndex support this 
model. Imperative orchestration offers fine-grained control and integrates naturally 
with existing application logic, but the execution path becomes harder to inspect as 
the system grows.
In graph-based orchestration, the workflow is represented as a graph, state machine, or 
directed execution plan. Nodes perform work, edges define transitions, and the state 
moves through the graph. LangGraph is the clearest example of graph-based orches-
tration for agentic systems, and other agent orchestration frameworks expose similar 
concepts through agents, tasks, crews, teams, or workflows. This model makes sequen-
tial steps, routers, loops, retries, joins, and parallel branches explicit, making it easier to 
debug, test, and explain how context moves across the system.
Agent-driven orchestration relies on an LLM-based coordinator to decide which tool, 
agent, or subtask runs next. The orchestrator can plan, delegate, revise, and stop based 
on the current state. Its flexibility requires strong external controls. Tool allowlists, step

## Page 43

36 chapter 7 Context management and orchestration
budgets, cost budgets, timeout policies, recursion limits, approval gates, and explicit 
termination conditions must be enforced outside the LLM’s reasoning. CrewAI is one 
agent orchestration framework built around this model, while DeepAgents packages it 
as a ready-to-run harness. Section 7.9.5 builds a system with DeepAgents.
Platform-mediated orchestration hands control logic to a platform that provides the 
design surface, connectors, deployment environment, or workflow runtime for run-
ning the application. AI application platforms such as Dify, LangFlow, and Flowise sup-
port this model through visual AI workflow construction. Workflow and automation 
platforms also mediate orchestration around an AI system, but in a different way. Zapier 
and n8n focus on automating workflows and integrating external services, while Tem-
poral focuses on durable execution for long-running workflows. All these systems can 
host or surround agentic behavior, but none should be confused with an agent orches-
tration framework.
7.6.2 Coordination and interoperability
The context orchestration layer has two responsibilities: coordination and interoperabil-
ity. Coordination defines how agents, tools, and workflows collaborate during execu-
tion, covering task decomposition, dispatch, sequencing, retries, and result merging. 
Interoperability defines how context is structured and exchanged across system bound-
aries through standard protocols [63].
Because the orchestrator directs every transition, it is also the primary telemetry 
source for observability. It tracks execution progress, token usage, tool calls, and retries. 
These signals feed both runtime observability frameworks and real-time streaming pro-
tocols like AG-UI (covered in section 7.8.2).
Section 7.7 examines multi-agent coordination patterns, which can be implemented 
across any of the four orchestration models. Section 7.8 then examines the protocols 
that enable cross-system context exchange.
7.7 Patterns for multi-agent coordination
Coordination patterns define how a system distributes work across agents, tools, work-
flows, and control logic. In context engineering, each pattern establishes concrete con-
text boundaries: input routing, state sharing, intermediate summarization, and error 
propagation [64]. A shared state object serves as the runtime coordination contract 
across these architectures.
Figure 7.2 illustrates six recurring coordination patterns for multi-agent systems, 
tracing how task context and intermediate results flow between participating agents.
These patterns progress along a spectrum of architectural complexity, from 
constrained deterministic pipelines (sequential and parallel) through dynamic 
control flows (loop and router) to decentralized topologies (network and hierar-
chical). Because every increase in flexibility reduces predictability and debuggabil-
ity, system designers should select the most constrained pattern that satisfies task

## Page 44

37
Patterns for multi-agent coordination
requirements, beginning with a single agent before introducing multi-agent dele-
gation. Table 7.2 summarizes each pattern by its ideal use case, state-sharing model, 
and primary failure mode. 
Table 7.2 Multi-agent coordination patterns, compared by the task structure each one fits, the state it 
shares, and the failure it invites
Pattern Use when State sharing Primary risk
Sequential The task has fixed stages 
in a known order.
Turn-by-turn handoff 
across stages
Cascading error propagation
Parallel Subtasks are indepen-
dent of each other.
Isolated branch 
contexts merged by 
coordinator
Synthesis context bloat
Loop Quality comes from revi-
sion, and one pass is not 
enough.
Active artifact and lat-
est critique
Runaway token accumulation
Router Requests fall into mutu-
ally exclusive categories.
Target-specific dispatch Misclassification and unhandled 
routes
Network The chain of specialists 
cannot be known in 
advance.
Explicit handoff 
contracts between 
specialists
Lost context and circular 
delegation
Hierarchical Work has to be decom-
posed across teams of 
agents.
Scoped parent/child 
state with summary 
rollups
Coordination overhead across 
layers
Output
Sequential Parallel Loop
Input Output
AI agent
AI agent
AI agentAI agent
Input …
Network
Output
AI agent
AI agent
AI agent
Input Output
Router Hierarchical
OutputInput AI agent
AI agent AI agent…
AI agent AI agent
Input
AI agent
…
AI agent
Output
…
AI agent
AI agent
AI agent AI agent OutputInput …
Figure 7.2 Six recurring coordination patterns for multi-agent systems. Boxes represent participating agents, and 
arrows trace the movement of task context and results between them.

## Page 45

38 chapter 7 Context management and orchestration
7.7.1 Sequential
Sequential pipelines are the simplest pattern. They work well when the task has clear 
phases, such as retrieving evidence, drafting an answer, validating citations, and pro-
ducing the final response. The main risk is error propagation, because a weak early 
decision shapes every later step. To contain that risk, each stage should return its sta-
tus, its confidence, and any unresolved assumptions. Section 7.9.4 implements the pat-
tern as a research, writing, and editing pipeline.
7.7.2 Parallel
A parallel pipeline is useful when subtasks are independent. For example, a research 
agent can inspect product documentation, a policy agent can inspect compliance con-
straints, and a synthesis agent can combine both outputs. The fan-in step should never 
receive every branch transcript. The coordinator needs the result of each branch, the 
supporting evidence, and any conflicts that may change the final decision.
7.7.3 Loop
Every agent already runs an internal loop of reasoning, acting, and observing. The 
loop pattern in figure 7.2 operates one level above that: the cycle runs between agents, 
so the output of one becomes the input of another, whose output returns to the first. 
Use it when quality comes from revision and a single pass will not reach the required 
standard. A writer agent drafts a section, a reviewer agent returns specific objections, 
and the writer revises, repeating until the reviewer approves or the budget runs out. To 
keep the context manageable, carry forward only the current draft and the latest cri-
tique; accumulating every round turns the loop into the longest context in the system. 
Stop conditions belong in the orchestration code because an LLM cannot be trusted 
to enforce cost, timeout, or recursion limits through prompt instructions alone.
7.7.4 Router
Routers are useful when the system has specialized agents. The support assistant can 
route billing questions to a billing agent, return requests to a logistics agent, and error 
reports to a technical agent. Router outputs should be structured, usually with a route 
name, a confidence score, and a short reason. Low-confidence routes should fall back 
to a default agent or prompt the user for clarification. Section 7.9.3 implements this 
pattern with LangGraph.
7.7.5 Network
Network patterns fit problems where the sequence of specialists cannot be known in 
advance. An incident response system is a good example: a triage agent may hand a 
case to a database specialist, which discovers that the real cause is a recent deployment 
and hands the case to a release agent. The release agent then sends it back for a data 
fix. No fixed pipeline anticipates that path, and a supervisor deciding every hop would 
need to understand each specialty in depth. The cost of that flexibility is coordination 
risk [65]. Since no fixed path controls the transitions, each handoff must carry a clear 
task owner, current state, relevant evidence, and next action. Without those fields, 
agents may repeat work, overwrite decisions, or diverge from the user’s objective.

## Page 46

39
Interoperability protocols
7.7.6 Hierarchical
Hierarchical patterns introduce several coordination layers. A top-level coordinator 
owns the global objective and shared state, managers decompose work, and workers 
execute local tasks. The pattern suits large workflows in which teams of agents work 
within bounded domains. Each downward message should carry a clear objective, local 
state, constraints, and output contract. Each upward message should be a structured 
summary, never a raw transcript. The main risk is coordination complexity, so an extra 
layer is justified only when it reduces ambiguity or context load.
7.8 Interoperability protocols
Coordination patterns describe how components collaborate inside a single applica-
tion. Within that boundary, agents can share context through in-memory state objects 
or direct function arguments. When collaboration spans different processes, services, 
frameworks, or organizations, in-memory sharing is no longer possible. Interoperabil-
ity protocols define standardized formats for exchanging context across system bound-
aries. A protocol gives agents, user interfaces, editors, and external services a shared 
representation of capabilities, messages, state, tasks, artifacts, and events. The support 
assistant faces this challenge when the billing agent it needs to consult belongs to an 
external system and is reachable only over a network.
The model context protocol (MCP) is often described as the standard boundary for shar-
ing tool and data resource context with an agent. This section examines the protocols 
that share context across other essential system boundaries: the agent-to-agent (A2A) 
protocol for inter-agent context sharing, the agent–user interaction (AG-UI) protocol for 
client interface context sharing, the agent client protocol (ACP) for development work-
space context sharing, and the language server protocol (LSP) for semantic code intelli-
gence. Table 7.3 summarizes the context exchanged across each protocol boundary.
Table 7.3 Interoperability protocols, compared by the boundary each one crosses, the context 
exchanged across that boundary, and the primary use case
Protocol Boundary Context exchanged Primary use case
A2A Agent to agent Capability cards, task messages, 
conversational identifiers, and 
structured artifacts
Task delegation and structured 
context sharing between indepen-
dent agents
AG-UI Agent to user 
interface
Real-time execution events, gen-
erative UI schemas, and synchro-
nized client state
User interaction, streaming feed-
back, and human-in-the-loop con-
text injection
ACP Editor to coding 
agent
Workspace file trees, code diffs, 
terminal outputs, and permission 
grants
Standardized IDE integration and 
bi-directional context exchange for 
coding agents
LSP Editor or agent to 
language tooling
Semantic abstract syntax tree 
symbols, type definitions, refer-
ences, and diagnostics
Language-aware code intelligence 
without parsing raw source text 
directly

## Page 47

40 chapter 7 Context management and orchestration
7.8.1 Agent-to-agent protocol
When an agent delegates a subtask, it must supply the necessary task context without 
dumping its entire prompt history across the network. For example, when a user asks an 
orchestrating agent to plan a business trip, the orchestrator must share relevant travel 
dates with a flight booking agent, location constraints with a hotel reservation agent, 
and budget preferences with an itinerary agent. Without a standard protocol, inter-agent 
context sharing degenerates into custom glue code and brittle JSON schemas.
The A2A protocol (https://a2a-protocol.org/), announced by Google in April 2025, 
transferred to the Linux Foundation in June 2025, and hosted by its Agentic AI Foun-
dation (AAIF) since August 2026, is an open standard for interoperability and context 
exchange between independent agentic applications. A2A provides structured conven-
tions for capability discovery, modality negotiation, task lifecycle management, and arti-
fact exchange across agents built with different frameworks or deployed by different 
organizations. The protocol continues to evolve, so production systems should consult 
the current specification before deployment. Section 7.9.6 then implements a simpli-
fied client and server that exercise these concepts.
architecture
As illustrated in figure 7.3, an A2A interaction establishes a context-sharing channel 
between two agent roles:
¡	The user initiates a request and acts as the source of intent.
¡	The client agent packages the relevant task context and delegates work on behalf 
of the user or parent workflow.
¡	The server agent exposes A2A-compatible endpoints, processes the request 
within its own isolated context, and shares back the completed results.
Client and server are dynamic interaction roles. The same deployed agent can act as a 
server when receiving work and as a client when delegating a subtask to another specialist.
AI agent (client)
Agent card
AI agent (server)
Agent cardDiscovery
Message
TaskArtifact
A2A
Prompt
Output
Input
Response
Figure 7.3 Interaction flow between a client and server using the A2A communication protocol
A foundational element of A2A is the agent card, a standardized JSON file that serves 
as an agent’s capability manifest. The agent card makes information about an agent’s 
capabilities available to external systems, allowing client agents to evaluate potential 
collaborators programmatically before dispatching work. An agent card shares key 
operational context about an AI agent, including

## Page 48

41
Interoperability protocols
¡	Agent identity—Metadata distinguishing the agent, such as name, provider, ver-
sion, documentation URL, and optional digital signatures
¡	Capabilities—Declared feature flags, such as support for real-time streaming, 
push notifications, state transition history, or protocol extensions
¡	Skills—Structured descriptions of tasks the agent can perform, including unique 
skill identifiers, descriptions, tags, examples, and supported input and output 
modes
¡	Supported interfaces—Protocol bindings and network URLs through which clients 
can transmit context to the agent.
¡	Security requirements: authentication and authorization schemes required to 
access protected capabilities.
The following listing provides a simplified, illustrative agent card in JSON format for 
an AI agent specializing in weather forecasting. Production agent cards should follow 
the active A2A specification, including mandatory fields, security declarations, proto-
col binding configurations, and version constraints.
Listing 7.1 Simplified illustrative agent card for a weather forecasting AI agent
{
  "name": "Nimbus Weather Bot",
  "description": "An AI agent specialized in weather forecasts",
  "provider": {
    "organization": "Nimbus Weather Services",
    "url": "https://www.nimbusweather.example"
  },
  "version": "1.0.0",
  "supportedInterfaces": [
    {
      "url": "https://api.nimbusweather.example/message:send",
      "protocolBinding": "HTTP+JSON",
      "protocolVersion": "1.0.0"
    }
  ],
  "capabilities": {
    "streaming": true,
    "pushNotifications": false,
    "stateTransitionHistory": true
  },
  "defaultInputModes": ["application/json", "text/plain"],
  "defaultOutputModes": ["application/json", "text/plain"],
  "skills": [
    {
      "id": "current-weather",
      "name": "Current Weather",
      "description": "Retrieves current weather conditions for a location",
      "tags": ["weather", "forecast"],
      "examples": ["Current weather in San Francisco, CA"],
      "inputModes": ["application/json", "text/plain"],
      "outputModes": ["application/json", "text/plain"]
    }
  ]
}

## Page 49

42 chapter 7 Context management and orchestration
agent diScovery
Discovery is the process by which a client agent retrieves an agent card to learn another 
agent’s capabilities and connection parameters. It provides the initial capability con-
text required to establish collaboration. Common discovery strategies include:
¡	Well-known URI—The remote agent hosts its agent card at a standardized path on 
its web domain.
¡	Catalog-based discovery—A central enterprise registry maintains an indexed cata-
log of agent cards, allowing clients to search for agents by skill tags, provider, or 
operational metadata.
¡	Direct configuration—The client is preconfigured with the agent card URL and 
authentication credentials, bypassing dynamic discovery in private environments.
taSkS, meSSageS, and artifactS
A2A structures the context exchanged during execution into tasks, messages, and 
artifacts. A task represents a stateful unit of work with an explicit lifecycle, support-
ing long-running operations and multi-turn collaboration. An interaction consists of 
messages, each declaring a role (user or agent) and containing one or more content 
parts. A part is a granular data container that can hold plain text, file references, or 
structured payloads. As the server agent executes, it produces artifacts, which are con-
crete outputs such as generated reports, diagrams, structured data tables, or code files. 
Returning structured artifacts neatly encapsulates the results, preventing verbose raw 
logs from cluttering the client prompt.
A2A explicitly separates task tracking from conversational grouping. A taskId uniquely 
identifies an individual unit of work and is generated by the server when a task begins. A 
contextId groups related tasks and messages within a shared conversational workflow. 
A single context can contain multiple sequential or parallel tasks. A client uses a taskId 
to continue or inspect a specific task, and uses a contextId to initiate a new task, while 
retaining conversational continuity. Separating these identifiers prevents context colli-
sions when an agent coordinates multiple concurrent subtasks for the same user.
interaction mechaniSmS
A2A defines several communication patterns that control how shared context travels 
between agents:
¡	Synchronous request/response—The client sends a message and waits for an imme-
diate task completion response. This mechanism fits tight sequential dependen-
cies where subsequent steps rely directly on the returned result.
¡	Asynchronous polling—The client initiates work and periodically checks task prog-
ress or fetches the final output. This mechanism fits long-running tasks and work-
flows with explicit checkpointing.
¡	Streaming—The server emits real-time status updates and artifact chunks as work 
progresses. Streaming fits interactive workflows and collaborative networks that 
benefit from immediate access to intermediate context.

## Page 50

43
Interoperability protocols
¡	Push notifications—The server delivers webhook notifications to a client endpoint 
when task state changes. Push notifications fit decoupled, long-horizon work-
flows where continuous polling is inefficient.
7.8.2 Agent–user interaction protocol
While A2A standardizes context sharing between autonomous backend agents, con-
necting agents to user interfaces requires a dedicated protocol for human interaction. 
The AG-UI protocol is an open standard created for this purpose (https://docs.ag-ui.
com/). CopilotKit introduced AG-UI in May 2025 as a lightweight, event-driven proto-
col designed to stream agent execution context to client applications and synchronize 
user actions with the agent loop.
AG-UI enables developers to surface agent reasoning, tool execution, and intermedi-
ate state in real time. The protocol establishes several core context-sharing capabilities:
¡	Real-time streaming—Agents stream execution events to the frontend, allowing 
user interfaces to render live thought processes, status badges, and partial token 
outputs as they arrive.
¡	Generative UI—The protocol transfers structured UI payloads that client applica-
tions render as dynamic, interactive components, such as approval forms, charts, 
or editable cards.
¡	Bidirectional state synchronization—The protocol keeps client-side UI state and 
backend agent state aligned. When a user modifies a form field or selects an item 
on a dashboard, the updated values synchronize directly into the agent’s active 
context.
¡	Frontend tool integration—Agents can invoke tools that run directly on the user’s 
device, such as tools that read local browser storage or display a prompt modal.
¡	Human-in-the-loop (HITL) collaboration—The protocol enables users to inspect 
running workflows, provide required inputs, and inject corrective feedback into 
the agent context before irreversible actions are executed.
7.8.3 Agent client protocol (ACP)
ACP standardizes context sharing between development environments (editors and 
IDEs) and coding agents (https://agentclientprotocol.com/). In this architecture, the 
code editor acts as the client, and the coding agent acts as an intelligent server that can 
inspect repositories, propose code modifications, execute shell commands, and report 
progress. ACP provides a uniform interface so that an editor can support various cod-
ing agents without implementing bespoke connectors.
A typical ACP session begins with capability negotiation, during which the editor 
and agent establish supported protocol features. During active turns, the editor trans-
mits workspace context to the agent, including file paths, cursor selections, active 
diffs, and terminal outputs. The coding agent analyzes this context, streams back pro-
posed changes, and requests explicit user permission before applying edits or running

## Page 51

44 chapter 7 Context management and orchestration
commands. Standardizing this boundary ensures that coding agents receive structured 
workspace context without embedding IDE-specific dependencies.
7.8.4 Language server protocol
Created by Microsoft, the LSP standardizes how editors and development tools com-
municate with language-specific analysis engines (https://microsoft.github.io/lan-
guage-server-protocol/). In an LSP interaction, the editor or coding harness acts as 
a client, while a dedicated language server process provides semantic code intelli-
gence, including autocompletion, diagnostics, symbol definitions, reference searches, 
hover type information, and code formatting. Examples of production language serv-
ers include gopls  (https://go.dev/gopls/) for Go, rust-analyzer (https://rust-ana-
lyzer.github.io/) for Rust, clangd (https://clangd.llvm.org/) for C and C++, Pyright 
(https://github.com/microsoft/pyright) for Python, and Eclipse JDT Language 
Server (https://github.com/eclipse-jdtls/eclipse.jdt.ls) for Java.
LSP operates via JSON-RPC messages exchanged between the client and the server 
process. The language server analyzes the repository’s abstract syntax tree and project 
dependency graph, so the agent receives structured semantic evidence such as function 
signatures, variable scopes, type hierarchies, and compiler diagnostics without parsing 
raw source files as unstructured text.
ACP and LSP serve complementary context-sharing roles. ACP coordinates session 
flow and shares workspace state between the editor and the coding agent. Meanwhile, 
LSP supplies deep, language-aware contextual evidence directly to the agent. Combin-
ing both protocols allows coding agents to reason over complex codebases with verifi-
able structural context and minimal token overhead.
7.9 Hands-on
The hands-on section provides practical exercises that apply context management and 
orchestration concepts. The complete source code for these examples is available in 
the book’s companion repository on GitHub.
7.9.1 Context compression with LLMLingua
The first example uses the LLMLingua (https://github.com/microsoft/pyright) 
library to implement context compression. The script takes a long conversation his-
tory, compresses it to a target token size, and checks whether a set of sentinel facts 
survives compression. The exercise shows a practical way to address context overflow 
by reducing the token count while preserving task-critical information. The following 
listing shows the core logic.
Listing 7.2 Python example for context compression using LLMLingua
from llmlingua import PromptCompressor
conversation = build_sample_conversation() 
Call a helper, defined in the companion 
repository, that builds a deliberately 
long conversation containing the specific 
facts that should survive compression.

## Page 52

45
Hands-on
compressor = PromptCompressor( 
    model_name="microsoft/llmlingua-2-xlm-roberta-large-meetingbank",
    use_llmlingua2=True,
    device_map="cpu",
)
compressed = compressor.compress_prompt( 
    conversation,
    rate=0.5,
    force_tokens=["\n", "?", "#", ":"],
)
compressed_text = compressed["compressed_prompt"] 
required_facts = ["Maya owns rollback", "deployment is Friday"]
for fact in required_facts:
    assert fact.lower() in compressed_text.lower()
The script then uses the compressed context in an OpenAI LLM call. The deterministic 
assertions make the example useful as a regression check, and the final answer demon-
strates that the retained information remains usable for generation. In a production 
compression test, the sentinel set should go beyond high-level facts and include exact 
identifiers and state markers. File paths, ticket identifiers, error codes, and unresolved 
next actions are usually the first details lost by an overly aggressive summarizer.
7.9.2 Filesystem context with OpenViking
The OpenViking example demonstrates how to manage an agent’s context as a hier-
archical filesystem (https://github.com/volcengine/OpenViking). OpenViking 
replaces traditional flat vector storage with a virtual filesystem, allowing agents to nav-
igate their knowledge, memory, and skills using familiar operations such as ls and 
find. Its key feature is tiered context loading, a direct application of the progressive 
disclosure principle presented in section 7.2.1. Instead of pulling complete documents 
into the context window at the first match, OpenViking organizes context into three 
levels of detail: L0 contains lightweight summaries and metadata, L1 provides more 
detailed descriptions, and L2 contains the full underlying content. This structure lets 
agents discover relevant information incrementally before retrieving the most expen-
sive context. Listing 7.3 shows the core logic for initializing the client and performing 
a tiered search.
Listing 7.3 Using OpenViking for hierarchical context management
from openviking import OpenViking
client = OpenViking(path="./data") 
# Perform a tiered retrieval
results = client.find("core techniques for context
management", limit=2) 
Create the compressor using an 
LLMLingua-2 model loaded on the CPU.
Compress the conversation, where rate is  
the retained fraction (in this example, 0.5  
keeps 50% of the context) and force_tokens 
protects the structural characters of the prompt.
Convert the compressed result 
into prompt-ready text and 
assert that the required facts 
survived compression.
Initialize OpenViking with a local 
directory, creating a viking://
resources/ context.
Search the hierarchical context.  
The result contains metadata  
and tiered summaries.

## Page 53

46 chapter 7 Context management and orchestration
for res in results:
    print(f"Path: {res.path}")
    print(f"L1 (Overview): {res.l1_summary}") 
    # Load L2 (Full Content) only when needed
    if "management" in res.path:
        content = client.read(res.path) 
The example makes the cost of each tier visible. Search results and L1 overviews are 
cheap enough to inspect for several candidates, while the L2 read happens once the 
agent has committed to a path. Applied to a large corpus, the same pattern keeps the 
working set proportional to the decision at hand, not the size of the knowledge base.
7.9.3 Multi-agent system based on the router pattern with LangGraph
The router example demonstrates stateful multi-agent coordination. It builds a simple 
customer support application that directs a user’s question to the most appropriate 
agent. The workflow first classifies an incoming question and then routes it to one of 
three specialized agents:
¡	A sales agent for questions about pricing, discounts, and purchases
¡	A technical support agent for problems related to product functionality, errors, 
and troubleshooting
¡	A general agent for all other questions, such as business hours or company 
information
The workflow is a classic example of the router pattern, in which one component 
decides which agent acts next. The routing decision is based on the structured work-
flow state, which holds the current user message and any prior conversation messages 
retained in AgentState. A dedicated routing function reads that state, asks the model 
to classify the question, and returns the name of the branch to follow. The implementa-
tion uses Python and the LangGraph (www.langchain.com/langgraph) library, which 
is designed for building stateful, multi-agent applications. The following listing shows 
how the graph is built, including its nodes and conditional routing logic.
Listing 7.4 Building the LangGraph workflow for the router pattern
def build_graph(self):
    workflow = StateGraph(AgentState) 
    workflow.add_node("router", self.router_node) 
    workflow.add_node("sales_agent", self.create_agent_node("You are a
    helpful sales assistant."))
    workflow.add_node("tech_support_agent", self.create_agent_node("You
    are a helpful technical support assistant."))
    workflow.add_node("general_agent", self.create_agent_node("You are a
    helpful general assistant."))
Access the L1 overview (typically 
around 2k tokens) to decide if 
full content is needed.
Explicitly read the L2 full 
content using the virtual path.
Define the AgentState to 
manage messages within 
the workflow.
Add nodes for the main router 
and the three specialized agent 
personas.

## Page 54

47
Hands-on
    workflow.set_entry_point("router") 
    workflow.add_conditional_edges( 
        "router",
        self.route_question, 
        {
            "sales": "sales_agent",
            "tech_support": "tech_support_agent",
            "general": "general_agent",
        },
    )
    workflow.add_edge("sales_agent", END)
    workflow.add_edge("tech_support_agent", END)
    workflow.add_edge("general_agent", END)
    return workflow.compile()
The example keeps the routing logic minimal so the graph structure stays visible. A 
production router should also store a confidence score, apply a confidence threshold, 
and send unknown or ambiguous questions to an explicit fallback branch instead of 
silently defaulting to the general agent.
7.9.4 Collaborative agents with CrewAI
This example demonstrates collaborative context sharing with CrewAI (https://cre-
wai.com/). In a crew, several specialized agents work together on a sequence of tasks. 
Each agent has its own focused context (role, goal, and backstory), and the task defini-
tions declare how context is handed off from one agent to the next. This arrangement 
supports complex multi-role workflows, such as a research-writer-editor pipeline, while 
keeping individual context windows lean. It is a sequential pipeline as described in sec-
tion 7.7.1, with the isolation boundary drawn at the agent level. The next listing shows 
how to define the crew and its tasks.
Listing 7.5 Defining a collaborative crew with CrewAI
from crewai import Agent, Task, Crew, Process
researcher = Agent(role='Researcher', goal='Analyze trends',
backstory='Expert analyst') 
writer = Agent(role='Writer', goal='Write post',
backstory='Content specialist')
research_task = Task(description='Identify 3 trends', agent=researcher)
writing_task = Task( 
    description='Write post using research',
    agent=writer,
    context=[research_task] 
)
crew = Crew(agents=[researcher, writer], tasks=[research_task,
writing_task], process=Process.sequential)
result = crew.kickoff()
Set the router node as the entry 
point of the workflow.
Set up the conditional edges 
that connect the router to 
each specialized agent.
The route_question function, 
included in the full example, 
classifies the last user message and 
returns the branch name that the 
graph follows next.
Define specialized agents 
with local context 
(backstory and goal).
Define tasks that assign 
work to specific agents.
Explicitly pass the context (output) 
of one task as input to the next.

## Page 55

48 chapter 7 Context management and orchestration
The context argument is where the handoff contract becomes visible. The writer 
receives the output of the research task but none of the researcher’s reasoning. 
7.9.5 Orchestration with DeepAgents
The DeepAgents exercise explores DeepAgents (https://github.com/langchain-ai/
deepagents), a prebuilt agent harness designed for long-horizon tasks and built on 
LangGraph. DeepAgents implements several core context management patterns out 
of the box, including hierarchical planning and a virtual filesystem for offloading large 
tool outputs [60]. The active prompt therefore carries a compact working set, while an 
explicit todo list tracks the plan and files hold intermediate results. The following list-
ing demonstrates how to create a deep agent and execute a complex request.
Listing 7.6 Orchestrating complex tasks with DeepAgents
from deepagents import create_deep_agent
agent = create_deep_agent( 
    model="openai:gpt-4o",
    tools=[], 
    system_prompt="You are a senior analyst."
)
# The agent will plan the task and use files for notes
result = agent.invoke({"messages": [("user", "Research
AI trends and save report.md")]}) 
The exercise combines three of the techniques described earlier in this chapter. The 
todo list serves as a scratchpad, the virtual filesystem provides a place to write context, 
and the subagents that DeepAgents spawns for long subtasks apply context isolation. 
The framework applies all three by default, making it a convenient starting point for 
long-horizon workflows.
7.9.6 Simplified A2A communication in practice
The final hands-on example demonstrates A2A concepts with a simplified client–server 
system. A client agent discovers a server agent and sends a message to obtain a weather 
forecast. The example consists of three key files: agent-card.json, a2a_server.py, and 
a2a_client.py. The code is a teaching scaffold, not a conformant implementation. It 
follows A2A concepts such as discovery, message submission, task-shaped responses, and 
artifacts but omits authentication, signed agent cards, full capability validation, stream-
ing, push notifications, polling, version negotiation, and the complete error model.
First, the agent-card.json file serves as the public capability card for the server 
agent. We already saw the structure in listing 7.1: the card describes the agent’s capa-
bilities and provides an interface URL for communication. The copy in the repository 
declares the same fields and points its interface URL to the local server.
Create an agent with built-in planning 
and orchestration capabilities.
Built-in filesystem tools 
(ls, read_file, write_file) 
are enabled by default to 
offload context.
Invoke the agent, which will 
automatically use a write_todos 
tool to manage the workflow.

## Page 56

49Hands-on
Next, a simple Flask server serves the agent card for discovery and handles a simpli-
fied A2A message:send request. The following listing shows the server logic for accept-
ing a message and returning a response shaped like a completed task.
Listing 7.7 Flask server snippet for handling a simplified A2A message request
@app.route('/message:send', methods=['POST'])
def send_message():
    request_payload = request.json or {}
    message = request_payload.get("message", {})
    parts = message.get("parts", [])
    location = "an unspecified location"
    for part in parts:
        text = part.get("text", "")
        if "location:" in text.lower():
            location = text.split(":", 1)[1].strip()
            break
    weather = random.choice(["Sunny", "Cloudy", "Windy"]) 
    temperature = random.randint(30, 90)
    response_text = f"The current weather in {location} is {weather}
    at {temperature} degrees F."
    response_payload = {
        "task": {
            "id": str(uuid.uuid4()),
            "contextId": str(uuid.uuid4()),
            "status": {"state": "TASK_STATE_COMPLETED"},
            "artifacts": [
                {
                    "artifactId": str(uuid.uuid4()),
                    "name": "Current weather",
                    "parts": [{"text": response_text}]
                }
            ]
        }
    }
    return jsonify(response_payload), 200, {"Content-Type":
    "application/a2a+json"}
Finally, the client agent brings the example together. The client first discovers the 
server by fetching its agent card. It then selects a supported interface, constructs a 
minimal request message, and sends it to the server’s message endpoint. The following 
listing shows the core logic of the client.
Listing 7.8 A2A client logic for discovering a server agent and sending a message
agent_card_url = f"{SERVER_BASE_URL}/agent-card.json" 
response = requests.get(agent_card_url)
response.raise_for_status()
The server generates a mock weather response 
based on the location extracted from the 
message parts and returns it in a task-shaped 
response. In a real implementation, the server 
would call an actual weather API or use an 
internal model to generate the response.
Discover the server agent 
by fetching its agent card 
from a well-known URL.

## Page 57

50 chapter 7 Context management and orchestration
agent_card = response.json()
interfaces = agent_card.get("supportedInterfaces", []) 
if not interfaces:
    raise ValueError("Agent card does not declare a supported interface.")
message_endpoint = interfaces[0]["url"]
message_payload = {                               
    "message": {
        "messageId": str(uuid.uuid4()),
        "role": "ROLE_USER",
        "parts": [{"text": "Current weather. location: San Francisco, CA"}]
    },
    "configuration": {"acceptedOutputModes": ["text/plain"]}
}
headers = {"Content-Type": "application/a2a+json"}
message_response = requests.post(message_endpoint, json=message_payload,
headers=headers)
message_response.raise_for_status()
result_payload = message_response.json()
artifact = result_payload["task"]["artifacts"][0] 
final_message = artifact["parts"][0]["text"]
print(f"Result: {final_message}")
The example illustrates the fundamental A2A flow at a conceptual level: an agent 
programmatically discovers another agent’s capabilities and uses that information to 
engage in structured, task-oriented communication. A production implementation 
should use the protocol binding selected from the agent card, validate declared capa-
bilities, apply authentication, handle task identifiers and context identifiers correctly, 
and support the interaction mechanism required by the task.
This chapter connected the six context sources to the runtime decisions involved in 
management and orchestration that make agentic systems reliable in practice.
Summary
¡	Context management is the layer of the context engineering stack responsible 
for assembling and maintaining context. It guides information flow within a 
finite context window through four core techniques: selection, writing, compres-
sion, and isolation.
¡	Context selection keeps the active prompt focused on task-relevant instructions, 
evidence, state, and user intent, and it also governs where that material is placed.
¡	Context writing preserves useful context outside the prompt, in filesystems, 
external stores, or scratchpads that the agent can read back on demand.
¡	Context compression reduces relevant history through summarization, trim-
ming, and observation masking without losing task-critical detail.
Select the first supported 
interface from the agent 
card for communication.
Construct a message payload with a 
unique message ID, user role, and a 
text part containing the request.
After receiving the response, 
extract the artifact from the 
completed task and print the 
final message.

## Page 58

51Summary
¡	Context isolation separates subtasks, authority levels, tools, or evidence streams 
into bounded working contexts, using subagents, state partitioning, and environ-
ment sandboxing.
¡	Context orchestration is the routing layer of the context engineering stack. It 
controls how context moves across steps, agents, tools, and user interfaces 
during execution, and it can be imperative, graph-based, agent-driven, or 
platform-mediated.
¡	Coordination patterns make execution structure explicit, including sequen-
tial pipelines, parallel branches, loops, routers, networks, and hierarchical 
delegation.
¡	Interoperability protocols such as A2A, AG-UI, ACP, and LSP provide shared 
boundaries for exchanging context across agents, applications, editors, and user 
interfaces.

## Page 59

Your application found the documents, but how does it turn them into an 
answer? Explore the original RAG architecture and build a working pipeline to 
see how retrieval and generation fit together.

## Page 60

53
Retrieval-augmented  
generation for  
knowledge tasks
This chapter covers
¡	How RAG combines pretrained retrieval and 
generation components
¡	Using multiple documents with top-k retrieval
¡	Choosing between RAG-Sequence and 
RAG-Token
¡	Building a complete, working RAG pipeline
¡	Why RAG became the standard for enterprise AI
Most developers today are familiar with naive RAG: retrieve a few documents, insert 
them into a prompt, and hope the LLM generates the correct answer. But the orig-
inal 2020 paper by Patrick Lewis et al. proposed something more careful. They 
introduced canonical RAG, a probabilistic framework that synthesizes answers by 
weighing evidence from multiple sources. That distinction is what stops a single bad 
document from deciding your answer.
Published in May 2020, just three months after REALM demonstrated end-to-
end retrieval training, Patrick Lewis and his colleagues at Facebook AI, UCL, and 
NYU asked whether a modular system—combining pretrained dense retrieval 
Chapter 4 from Retrieval Augmented Generation, 
The Foundational Ideas by Ben Auffarth

## Page 61

54 chapter 4 Retrieval-augmented generation for knowledge tasks
with pretrained generation—could outperform both an 11-billion-parameter model 
(T5-11B) and end-to-end trained systems (like REALM) on knowledge-intensive tasks.
Their canonical RAG architecture (later popularized and simplified as naive RAG) 
achieved state-of-the-art results on multiple knowledge-intensive benchmarks while 
using a fraction of the training time and compute required by alternatives. On natu-
ral questions, RAG-Token scored 44.5% exact match accuracy (generating the answer 
string exactly as it appears in the reference list), substantially outperforming T5-11B 
(34.5%) despite having 27x fewer parameters. This result demonstrated that knowl-
edge stored in external indexes could be updated without retraining, solving the knowl-
edge staleness problem that plagued parametric models.
The paper, “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks,” 
by Lewis et al. (NeurIPS 2020; https://arxiv.org/abs/2005.11401), established that 
modular architectures could surpass end-to-end training for knowledge-intensive tasks. 
More importantly, it provided a practical recipe that any team could implement, help-
ing democratize access to question-answering systems. Their system is often referred 
to as canonical RAG and has since evolved into what the industry now calls naive RAG.
Key RAG principles in canonical and naive RAG (2020)
Paper: “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks” (2020), by 
Patrick Lewis et al. https://arxiv.org/abs/2005.11401
The canonical RAG paper, and its evolution into naive RAG, introduced five principles that 
defined the modern approach to building knowledge-intensive AI systems.
Modular, pretrained components. RAG demonstrated that combining two separate, pre-
trained components, a retriever (DPR) and a generator (BART), could outperform much 
larger models. This modular design allows each component to specialize: the retriever 
focuses on finding relevant information; the generator focuses on synthesizing it into a 
clear answer.
Synthesis over extraction. By using a sequence-to-sequence generator (BART), RAG syn-
thesizes fluent answers by combining information from retrieved documents. This was an 
advance over earlier systems that could only extract verbatim text spans, limiting their 
ability to answer questions that require reasoning across multiple facts.
Efficient fine-tuning. RAG fine-tunes only the query encoder and the generator, and 
leaves the document encoder frozen. That one decision is what removes the peri-
odic re-embedding of the whole corpus that REALM had to pay for, which is where the 
order-of-magnitude saving comes from; section 4.4 works through the mechanism. It is 
the difference between a training run a team can afford and one only a lab can.
Probabilistic synthesis (marginalization). The system introduces a mathematical 
framework for combining evidence from multiple sources. By marginalizing over the 
top-K retrieved documents, the model weighs each document based on relevance. This 
makes the final output less likely to fail if the single top-ranked document is incomplete 
or incorrect.

## Page 62

55The RAG model architecture
Naive RAG. While the original paper proposed a jointly trained model, the industry 
adopted a simplified version known as naive RAG. This approach retrieves the top docu-
ments, "stuffs" them into a prompt, and generates an answer with an off-the-shelf LLM. 
This further reduced complexity and cost, making RAG the industry-standard architec-
ture for knowledge-grounded AI.
Let's see how it works.
4.1 The RAG model architecture
Instead of jointly training a retriever and generator from scratch (as in REALM), 
the team took a modular approach. They combined two separately pretrained com-
ponents: a dense passage retriever (DPR), a bi-encoder based on BERT, and a BART 
sequence-to-sequence model as the generator. The DPR uses a dual-encoder architec-
ture to map queries and documents into a shared vector space for efficient similarity 
search.
Only half of DPR was frozen. The document encoder, and with it the prebuilt index, 
stayed fixed; the query encoder was fine-tuned alongside BART. That split is what 
removed the index refresh, and it is the reason RAG trained cheaply where REALM did 
not.
This should raise an objection from anyone who read chapter 3 carefully. REALM's 
whole argument is that a retriever trained apart from the reader fetches documents the 
reader cannot use, and here is RAG leaving most of its retriever fixed and working any-
way. The resolution is in what DPR was trained on. It is not a generic similarity model: it 
was trained on question-to-passage supervision from Natural Questions and TriviaQA, 
so it had already learned the asymmetric mapping REALM's joint training was reach-
ing for. RAG then fine-tunes the query side, which is the half that has to adapt to a new 
task, and leaves fixed the half whose job is unchanged. REALM had to learn that map-
ping from scratch because nobody had built DPR yet. BART is a sequence-to-sequence 
model with a bidirectional encoder (for context) and an autoregressive decoder (for 
generation). This architecture enables it to synthesize novel, fluent answers from the 
retrieved facts, rather than extracting spans as previous models did.
As you can see in figure 4.1, the difference between REALM and canonical RAG 
is that canonical RAG separates the system into two distinct, pretrained modules: a 
retriever and a generator. This results in a simple “retrieve, then generate” workflow. 
REALM uses a single, integrated system in which the retriever and language model are 
trained together, and the retriever's performance is directly tied to how much it helps 
the generator.
RAG's architecture consists of these two components that work in concert: the 
retriever and the generator. Let's look at each in turn.

## Page 63

56 chapter 4 Retrieval-augmented generation for knowledge tasks
Canonical RAG: A modular, two-stage design
REALM: an integrated, end-to-end system
1. Retriever (DPR)
User query
Query encoder
Document
index Top-k docs
2. Generator (BART)
Generator
Answer
Original query
Retrieved
context
User query Knowledge retriever + language model Final answer
Performance signal updates both components.
Figure 4.1 Compares the high-level architecture of REALM and canonical RAG, showing that RAG 
connects a pretrained retriever to a pretrained encoder-decoder generator while REALM jointly trains 
retrieval and the language model in a single, integrated system.
4.1.1 The retriever
At the heart of RAG's retrieval system is a pretrained DPR model. DPR uses a dual-en-
coder architecture to translate both the user query (x) and each document chunk (z) 
into separate, high-dimensional vector embeddings. Retrieval then becomes a fast vec-
tor similarity search, identifying the document vectors closest to the query vector. That 
closeness is semantic, which is the strength and the limit: a dense retriever finds the 
passage that means the same thing as the query and misses the one carrying the exact 
part number, which is why chapter 8 fuses it with keyword search. Think of it as a world-
class research librarian who has already mastered information retrieval. When a user 
asks a question (x), the retriever instantly searches through millions of documents to 
find the most relevant passages (z).
DPR’s strength lies in its pretraining on question-answering datasets. It understands 
that when someone asks “What causes rainfall?”, they need documents about meteorol-
ogy, water cycles, and atmospheric conditions, not documents that merely contain the 
word “rain” in unrelated contexts. This semantic understanding, embedded in the pre-
trained model, allowed RAG to start with a retriever that already captured the nuances 
of human questions.

## Page 64

57
The RAG model architecture
4.1.2 The generator
While REALM used BERT, an encoder-only model designed for understanding tasks, 
RAG chose BART (Bidirectional and Auto-Regressive Transformers) as its generator. 
This choice was fundamental to RAG's capabilities.
BART (Lewis et al.; https://arxiv.org/abs/1910.13461), published by the same Face-
book AI team just a year earlier in 2019, is a sequence-to-sequence model that combines:
¡	A bidirectional encoder (like BERT) understands context from both directions.
¡	An autoregressive decoder (like GPT) that generates text token by token.
RAG's mission needed an encoder-decoder architecture. BERT excels at understand-
ing and encoding text, but it can't naturally generate fluent, coherent responses. It was 
designed for tasks like classification and masked language modeling, not open-ended 
generation. BART, by contrast, was explicitly trained for generation tasks through a 
denoising objective, learning to reconstruct corrupted text, making it perfect for syn-
thesizing retrieved information into natural answers.
The choice of BART was deliberate, reflecting deep expertise and intentional 
design. Patrick Lewis, the first author of both the BART (2019) and RAG (2020) papers, 
understood what retrieval-augmented generation would need from its generator. Hav-
ing refined BART's denoising sequence-to-sequence training, Lewis and his team knew 
it was an ideal foundation for a system that needed to synthesize information from mul-
tiple retrieved sources into coherent, natural-sounding answers.
BART arrives already knowing grammar, consistency, and how to write a fluent 
sentence. The question a reader should have at this point is how a model trained on 
generic text accepts documents it has never seen, and the paper's answer is deliberately 
unremarkable: “To combine the input x with the retrieved content z when generating 
from BART, we simply concatenate them.” The passage is pasted in front of the ques-
tion, and the whole string is fed to the model as ordinary input.
Nothing about the model changes when the document changes. No weights move, 
no index is consulted inside the network, and swapping the retrieved passage swaps the 
answer, because the passage is just text in the prompt. That is what in-context learning 
means here, and it is the property the entire book depends on: it is why you can update 
knowledge by updating a corpus, and why the same generator serves a legal corpus on 
Monday and a medical one on Tuesday.
4.1.3 Modular architecture
Let’s consider a concrete example that demonstrates this power. In the original paper, 
the researchers conducted an experiment that would have been impossible with tra-
ditional models. The original RAG paper jointly fine-tuned its retriever (DPR) and 
generator (BART) modules on downstream tasks using a December 2018 Wikipedia 
index. To demonstrate the architectural modularity, the authors showed that the same 
fine-tuned model could instantly use an older December 2016 index at test time (and 
vice versa). When fine-tuned on the 2016 Wikipedia and then swapped to the 2018

## Page 65

58 chapter 4 Retrieval-augmented generation for knowledge tasks
index, the model immediately answered questions with updated information. This 
proved that the non-parametric index could be hot-swapped without retraining the 
generator, enabling fast, cheap updates to the system’s factual knowledge, a property 
that requires additional, expensive training in purely parametric models.
The business implications were immediate. For example:
¡	Product updates: A customer service bot can learn about new products the 
moment they're announced.
¡	Policy changes: A compliance assistant can incorporate new regulations within 
hours, not months.
¡	Market dynamics: A financial analyst AI can access the latest quarterly reports as 
soon as they're published.
¡	Crisis response: An information system can be updated with breaking news and 
emergency procedures in real-time.
This modular design (retriever + generator) offers advantages beyond just updatability:
¡	Specialization: Each component does what it does best. The retriever focuses on 
finding information; the generator focuses on presenting it clearly. Neither has 
to compromise to accommodate the other.
¡	Scalability: You can scale the document index to billions of documents without 
retraining the model. Traditional models would require exponentially more 
parameters to store that much information.
¡	Interpretability: When RAG answers a question, you can see exactly which docu-
ments it used. That “show your sources” capability is what makes RAG usable in 
medicine, law, and finance, where accountability matters.
¡	Cost efficiency: Fine-tuning two pretrained models is orders of magnitude 
cheaper than training a model of that size from scratch. A small team with mod-
est resources can build a state-of-the-art QA system. For context, the paper's 
authors trained the entire system using eight NVIDIA V100 GPUs, whereas 
training a comparable parametric-only model often requires hundreds of those 
accelerators.
The two-stage split is the whole difference: while LLMs answer using knowledge stored 
in their weights, with RAG, the knowledge resides in a separate, swappable document 
index. The architecture of a pretrained retriever plus a pretrained generator marked a 
fundamental departure from REALM's approach. REALM used a BERT-style encoder 
throughout, requiring the model to predict masked tokens rather than generate free-
form text. This worked for REALM's pre-training objective but limited its practical 
applications.
RAG's encoder-decoder architecture added three capabilities that REALM couldn't 
match:
¡	Natural generation: BART's autoregressive decoder could produce fluent, 
multi-sentence answers where REALM filled in blanks or extracted spans.

## Page 66

59
Marginalization over retrieved documents
¡	Flexible synthesis: The cross-attention mechanism between the encoder and 
decoder allows the model to selectively attend to different parts of retrieved doc-
uments as it generates output, fusing information across them.
¡	Immediate deployment: Because both DPR and BART were already trained on 
their respective tasks, RAG could be fine-tuned in days rather than the months 
required for REALM's end-to-end pretraining.
The trade-off was clear: REALM offered tighter integration between retrieval and gen-
eration through joint pretraining, while RAG achieved practical deployability through 
modular pretrained components. For most applications, RAG's pragmatic approach 
proved far more valuable.
This choice reflects a deeper insight: retrieval-augmented generation requires two 
distinct capabilities. The retriever must understand semantic similarity (encoding), 
while the generator must produce fluent, contextually appropriate text (decoding). 
RAG's architecture recognizes this division of labor.
Having established the foundational architecture of RAG, we can now turn to its 
most critical contribution: the mathematical framework of marginalization. This prob-
abilistic approach is key to how RAG handles the inherent uncertainty of retrieval, mov-
ing beyond a simple top-1 document selection to build more accurate answers. This is 
the canonical RAG approach, which distinguishes it from the simpler, non-marginal-
ized naive RAG most systems use today (a difference fully explored in section 4.7).
4.2 Marginalization over retrieved documents
In the Lewis et al. (2020) paper, RAG introduced marginalization as a core probabilis-
tic idea. Marginalization combines evidence from multiple sources to make a decision. 
Think of it like a jury: jurors (the sources) may have different reasons, but their votes 
are summed to reach a verdict. In RAG, the model sums probabilities from the top-K 
documents to determine the most likely answer. The insight was to frame retrieval as a 
latent variable problem. By treating retrieved documents z as latent variables (hidden 
intermediate variables that influence the output but aren’t observed in the final result) 
and marginalizing over them, Lewis et al. provided a principled probabilistic founda-
tion for combining uncertain retrieval with generation.
By marginalizing, the model calculates the probability of an answer y by summing the 
probabilities of generating that answer from each of the top-K documents z, weighted 
by the retriever's confidence in each document. This allows a lower-ranked document 
that strongly supports a particular answer to boost the model's overall confidence. It's 
the mathematical equivalent of seeking a second opinion, making the final output 
more resilient and less susceptible to a single point of retrieval failure.
This simple idea, considering multiple documents instead of just the top one, solves 
one of the most pernicious problems in retrieval-augmented generation: the “Missed 
the Top Rank” failure mode discussed in chapter 1.
Imagine asking an AI system: “What was the main cause of the 2008 financial crisis?”
A retriever might return these top five documents, with their retrieval scores:

## Page 67

60 chapter 4 Retrieval-augmented generation for knowledge tasks
Document A (score: 0.89): An article about the bankruptcy of Lehman Brothers
Document B (score: 0.85): A piece on investment bank failures
Document C (score: 0.78): An analysis of subprime mortgage practices
Document D (score: 0.72): A report on mortgage-backed securities and CDOs
Document E (score: 0.68): An overview of regulatory failures
A naive system would take document A, since it has the highest score, and generate 
an answer solely about Lehm
an Brothers' collapse. The user would get a detailed but ultimately incomplete 
answer that misses the root causes of the crisis.
RAG models the probability of an answer y given a query x as a mixture over retrieved 
documents z. It considers all retrieved documents, weighing their contributions using 
two factors:
¡	How likely the retriever thinks each document is relevant: 𝑝(𝑧 | 𝑥)
¡	How well each document supports generating a good answer: 𝑝(𝑦 | 𝑥, 𝑧 )
Mathematically, this is expressed as:
𝑝(𝑦 | 𝑥) = ∑𝑧 ∈ Z  𝑝(𝑧 | 𝑥) ⋅ (𝑝(𝑦 | 𝑥,  𝑧 )
Z is the set of the top-k retrieved documents. Each document contributes proportion-
ally to its relevance.
Read left to right, that says: the probability of the answer is what you get by asking 
each retrieved document “how likely is this answer if this document is the right one?”, 
multiplying each result by how likely the retriever thinks that document is, and add-
ing the five numbers up. Nothing chooses a document. All five vote, weighted by the 
retriever's confidence.
If the formula looks like chapter 3's, that is because it is. REALM marginalizes over 
the same latent document variable, and the paper says so explicitly. What differs is not 
the probability model but what gets updated by training: REALM trains both encoders 
during pre-training; RAG freezes the document side and fine-tunes the query encoder 
and the generator. Same arithmetic, different bill.
This probabilistic formulation provides a principled way to handle retrieval uncer-
tainty. Rather than committing to a single document (which could be wrong), the 
model explicitly accounts for multiple candidates and their probabilities. In plain 
English: the probability of an answer is the sum of probabilities from all possible doc-
uments, weighted by their relevance. This is the core idea in RAG: don’t commit to a 
single retrieved passage; account for uncertainty by summing (or approximating the 
sum) over candidates.
4.2.1 How marginalization works in practice
Let's walk through the financial crisis example to see marginalization in action:
The process is a two-stage filtering mechanism: the retriever first checks for relevance, 
and the generator then checks whether the document is useful for forming the final 
answer. Only documents that are strong in both categories influence the final result.

## Page 68

61
Marginalization over retrieved documents
The following steps and the diagram in figure 4.2 illustrate how marginalization ele-
vates document C, which ranked only third by raw retrieval score, to become the pri-
mary driver of the correct answer.
Query (x) STEP 1: Retrieval
p(z | x), normalized
Doc A (0.227)
Doc B (0.217)
Doc C (0.199)
Doc D (0.184)
Doc E (0.173)
STEP 2: Generation
p(y | x, z)
P(y|A): 0.15
P(y|B): 0.20
P(y|C): 0.92
P(y|D): 0.88
P(y|E): 0.45
Multiply scores.
0.034
0.043
0.183
0.162
0.078
STEP 3: Product
p(z|x) × p(y|x,z)
SUM
Final P(y|x)
0.500
Figure 4.2 RAG’s marginalization is a two-stage process that combines retrieval relevance with generation 
likelihood, so documents with high retrieval scores can be down-weighted if they do not support the answer, and a 
lower-ranked document can dominate when it yields a much higher generation score.
Step 1: retrieval ScoreS
First, we need to determine how relevant each document is.
Document A (Lehman): 0.89
Document B (Bank failures): 0.85
Document C (Subprime mortgages): 0.78
Document D (MBS/CDOs): 0.72
Document E (Regulation): 0.68
Those five numbers sum to 3.92, so they are similarity scores rather than probabil-
ities, and p(z|x) has to sum to 1 before anything is multiplied by it. Lewis et al. define 
p(z|x) as a softmax over the retriever's inner products; dividing each score by the total is 
the readable version of the same move:
Document A (Lehman): 0.227
Document B (Bank failures): 0.217
Document C (Subprime mortgages): 0.199
Document D (MBS/CDOs): 0.184
Document E (Regulation): 0.173
The ranking stays the same but five weights now add to 1.
Step 2: generation ScoreS 
This step evaluates how well each document supports a comprehensive answer.
Here's where it gets interesting. The generator assesses how well it can produce the 
answer “The crisis was primarily caused by subprime mortgage lending practices and 
the proliferation of complex financial instruments,” from each document:

## Page 69

62 chapter 4 Retrieval-augmented generation for knowledge tasks
Document A (Lehman): 0.15 (mentions consequences, not causes)
Document B (Bank failures): 0.20 (still focusing on effects)
Document C (Subprime mortgages): 0.92 (directly discusses root causes)
Document D (MBS/CDOs): 0.88 (explains the mechanism)
Document E (Regulation): 0.45 (provides context)
Step 3: combined ScoreS 
This multiplies retrieval with generation.
Document A: 0.227 × 0.15 = 0.034
Document B: 0.217 × 0.20 = 0.043
Document C: 0.199 × 0.92 = 0.183 ← Winner!
Document D: 0.184 × 0.88 = 0.162
Document E: 0.173 × 0.45 = 0.078
Step 4: the final anSwer
Summing the five products gives p(y|x) = 0.500 for that answer string. Despite rank-
ing third in retrieval, document C contributes most strongly to the final answer. This 
demonstrates the value of marginalization: even though document C was ranked 
lower, its high generation score meant it had the strongest influence, preventing the 
system from producing an incomplete response based on the top-ranked but less rele-
vant document. RAG doesn't just use document C; it marginalizes over all documents, 
creating an answer that blends insights:
¡	Primary narrative from document C (subprime mortgages)
¡	Supporting details from document D (complex instruments)
¡	Context from document E (regulatory environment)
¡	Even documents A and B contribute slightly, adding information about the ulti-
mate consequences.
The result is a nuanced, comprehensive answer that no single document could pro-
vide. This elegant approach inspired a wave of research, though practitioners soon 
discovered that simpler methods could achieve similar results.
4.2.2 The importance of marginalization
Marginalization provides several forms of resilience:
1 Retrieval errors: When the retriever ranks documents incorrectly, marginaliza-
tion can still surface the correct information from lower-ranked documents.
2 Partial information: When no single document contains a complete answer, mar-
ginalization combines partial answers from multiple sources.
3 Conflicting information: When documents disagree, marginalization naturally 
weights more consistent information higher (because more documents support it).
4 Confidence calibration: The marginalized probability provides a natural confi-
dence score. If all documents strongly support an answer, confidence is high. If 
support is scattered, confidence is lower.

## Page 70

63
RAG-sequence vs. RAG-token variations
For enterprises, marginalization demonstrated the value of multi-source reasoning 
and established fundamental principles that continue to guide systems as technical 
approaches evolve. In legal research, this means an AI can weigh several precedents 
instead of the most obvious one to build a fuller picture. For medical diagnosis, it 
enables a system to weigh multiple possible conditions by synthesizing insights from 
various symptom-related documents, leading to more accurate assessments. In finan-
cial analysis, it empowers an assistant to synthesize findings from many analyst reports 
at once, rather than one at a time. In customer support, a bot can check and inte-
grate information from multiple knowledge base articles, so one answer covers what is 
spread across several.
Marginalization embodies a principle worth keeping: never trust a single source of 
information. By mathematically combining evidence from multiple documents, RAG 
produces answers that survive one bad retrieval, which no single-document answer can.
The concept of marginalization, as introduced in the RAG paper, carries a different 
significance today than it did in 2020. The enduring legacy of RAG's marginalization 
is not the specific implementation, but the fundamental principle it established: that 
combining evidence from multiple sources is what soundness and synthesis require. 
Be concrete about what that means, because the gap between the principle and the 
practice is wide. Almost nobody computes this sum. Production RAG concatenates the 
top-k passages into one prompt and generates once, which is the pattern section 4.7 
builds and the pattern you will ship. The marginalization in listing 4.1 is arithmetic no 
deployed system performs.
What survived is the decision it justified: retrieve several documents and let the gen-
erator weigh them, rather than retrieving one and trusting it. Stuffing five passages into 
a prompt is a cruder way of doing what the equation does exactly, and it works because 
a modern instruction-tuned model attends across the whole context in a way BART 
could not be relied on to do. The paper had to make that weighing explicit because its 
generator would not do it implicitly. The same is true of DPR: what the chapter teaches 
is asymmetric training of a retriever, and what you will actually use is an off-the-shelf 
embedding model that inherited the idea and was trained better.
While marginalization provides the theoretical foundation for combining uncertain 
retrieval with generation, its practical implementation within the original RAG paper 
involved two distinct architectural choices: RAG-sequence and RAG-token. These vari-
ants explored how the degree of 'document mixing' influenced performance and 
defined early trade-offs in retrieval-augmented generation.
4.3 RAG-sequence vs. RAG-token variations
When Lewis and colleagues designed RAG, they faced a fundamental architectural 
question: How should the generator use multiple retrieved documents? The 2020 
paper needed to show whether fine-grained document mixing justified its computa-
tional cost. They explored two versions: RAG-Sequence, which uses one document per 
full answer, and RAG-Token, which can switch documents as it produces each token.

## Page 71

64 chapter 4 Retrieval-augmented generation for knowledge tasks
While marginalization is the general probabilistic idea, sequence and token are two 
different ways of applying it. Both marginalize over retrieved documents, but at differ-
ent granularities, leading to important behavioral and computational differences.
Instead of passing the top-ranked document into BART, Lewis’s team treated the 
retrieved set as a pool of possible evidence. This made the system far more stable 
because it could draw from different sources mid-generation.
This directly addresses the “Missed the Top Rank” (FP2) failure mode discussed in 
chapter 1. The retriever isn't perfect; sometimes the best answer is in the document it 
ranked third, not first.
To understand the difference between these approaches, let's follow a concrete 
example through both systems. Imagine you're building an AI assistant for a financial 
analyst who asks: “Compare the cloud revenue growth for Amazon’s AWS and Microsoft 
Azure in their latest quarterly reports, and explain which one is gaining market share.”
4.3.1 RAG-sequence
RAG-sequence represents the simpler hypothesis: pick the best document and gener-
ate the entire answer from it. Think of it as hiring a specialist consultant who becomes 
an expert on a single source.
1 The retriever finds the top K relevant documents (say, five quarterly reports).
2 For each document, the generator produces a complete answer based solely on 
that document.
3 The system selects the best answer from these K candidates. Selection is based 
on the overall marginal probability of the complete sequence. This probability, 
𝑃(𝑦 |𝑥), is calculated by summing the likelihoods of generating the entire answer 
sequence (𝑦 ) given the query (𝑥) over all K retrieved documents (𝑧 ).
The system might retrieve both the Amazon and Microsoft earnings reports. But here's 
the limitation: it generates a complete answer from the Amazon report (“AWS reve-
nue grew 31% year-over-year to $23.1 billion”) and another from the Microsoft report 
(“Azure revenue increased 29% this quarter”). It then picks the “best” one based on 
probability scores. The analyst gets detailed information about one company but com-
pletely misses the comparative analysis they requested.
RAG-sequence assumes a single document serves as the “golden source” for the 
entire answer. This approach works best for simple, fact-based questions where the 
response is likely confined to one coherent block of text, such as querying “What is 
AWS's revenue?”
It offers advantages in speed and efficiency. But a potential pitfall arises with more 
complex queries. For our analyst's comparative question, RAG-sequence might find the 
Amazon report and produce a perfect summary of its cloud revenue, yet entirely over-
look the Microsoft portion of the question because that information is in a separate 
document.

## Page 72

65
RAG-sequence vs. RAG-token variations
4.3.2 RAG-token
RAG-token tests a stronger hypothesis: it allows the generator to switch documents for 
every token, enabling true synthesis across sources.
Instead of committing to a single document for the entire answer, it works like con-
vening a panel of experts, each of whom can contribute at any moment. For each token 
it generates, the model considers all retrieved documents and draws from the most rel-
evant one at that exact moment.
1 The retriever finds the top K relevant documents.
2 For each token in the answer, the generator does the following:
c Evaluates all K documents.
d Decides which document is most relevant for the next token.
e Generates the token using the selected document.
6 The document selection can change with every token.
RAG-token generates the answer one word at a time. It might start with AWS data: 
“AWS revenue grew 31% year-over-year to $23.1 billion” [sourced from Amazon's 
report], then seamlessly switch to another document mid-sentence: “while Azure saw 
29% growth” [sourced from Microsoft's report], and synthesize: “suggesting that AWS 
is maintaining its market share lead despite Azure's competitive growth rate” [combin-
ing insights from both].
RAG-token can seamlessly begin a sentence using information from, for example, an 
Amazon report, and then transition to a Microsoft report in the next clause to provide 
a comparative data point. This approach earns its keep on complex, abstract tasks that 
require synthesizing facts from multiple sources, much like an analyst's comparative 
query.
This capability allows the model to generate a fluid, insightful analysis, weaving 
together data from different reports to construct an answer that surpasses the sum of its 
parts.
While RAG-token is more computationally intensive, its ability to synthesize informa-
tion is what makes retrieval-augmented generation work for complex, knowledge-in-
tensive tasks.
4.3.3 RAG-sequence vs. RAG-token
The result is an analysis that answers the analyst's comparative question directly, which 
RAG-sequence cannot do. The power of RAG-token comes with computational costs:
¡	RAG-sequence: 𝑂(𝐾) document evaluations in total (once per document)
¡	RAG-token: 𝑂(𝐾 𝑥 𝑇) evaluations, where T is the number of tokens generated
For a 100-token response with five retrieved documents:
¡	RAG-Sequence: Five evaluations
¡	RAG-Token: 500 evaluations

## Page 73

66 chapter 4 Retrieval-augmented generation for knowledge tasks
That comparison counts a whole generated answer as one unit on the sequence side 
and single tokens on the token side, so it overstates the gap. RAG-Sequence also gen-
erates a complete answer per document, which is the same order of work. The real dif-
ference appears at decoding time: RAG-Token plugs into one standard beam search, 
while RAG-Sequence needs a separate beam search for each document, plus extra for-
ward passes for any hypothesis missing from a beam.
The original RAG paper reported Exact Match across four open-domain question 
answering datasets:
Table 4.1 RAG sequence and RAG-token trade-offs
Model variant NQ TriviaQA WebQuestions CuratedTrec
RAG-Token 44.1 55.2 45.5 50.0
RAG-Sequence 44.5 56.8 45.2 52.2
The two variants are close, and RAG-Sequence is slightly ahead on three of the four 
datasets. Token-level marginalization earns its cost elsewhere: the paper's clearest win 
for RAG-Token is on Jeopardy question generation, where an answer genuinely draws 
on several documents at once.
The reason for that split is in the two formulas, and it costs eighteen lines to see it 
rather than argue about it. Both variants compute the same quantity, the probability of 
an answer given the query, and differ only in where the sum over documents sits: out-
side the product over tokens for RAG-Sequence, inside it for RAG-Token.
The companion repository at https://github.com/benman1/rag-seminal-papers 
has a runnable notebook for this chapter. Every listing below is a cell in it, along with 
the setup, the corpora, and the demonstrations the chapter refers to but does not print.
Listing 4.1 Where the sum over documents goes.
import numpy as np
def marginalize(p_z, p_tok):
"""p(y|x) under sequence-level and token-level marginalization."""
seq = np.sum(p_z * np.prod(p_tok, axis=1))                           
tok = np.prod(np.sum(p_z[:, None] * p_tok, axis=0))           
return float(seq), float(tok)
p_z = np.array([0.55, 0.30, 0.15])  
split = np.array([[0.80, 0.10],   # names the city, not the state
[0.10, 0.85],   # names the state, not the city
[0.20, 0.20]])
whole = np.array([[0.80, 0.75],   # one passage carries both
[0.10, 0.10],
[0.20, 0.20]])
for label, p_tok in [("evidence split", split),
("one passage has it all", whole)]:
seq, tok = marginalize(p_z, p_tok)
print(f"{label:22s} sequence={seq:.4f} token={tok:.4f}")
Sequence-level: pick a document, generate the whole 
answer from it, then average over documents.
Token-level: average over 
documents at every token, 
then multiply.
Retriever 
scores for 
three 
passages, 
already 
normalized.

## Page 74

67RAG-sequence vs. RAG-token variations
The run prints:
evidence split         sequence=0.0755 token=0.1700
one passage has it all sequence=0.3390 token=0.2363
When the city sits in one passage and the state in another, token-level scores the answer 
more than twice as high, because it is allowed to lean on passage one for the first token 
and passage two for the second. Sequence-level cannot: it commits to a single passage 
for the whole answer, and no single passage supports both tokens well.
Reverse the situation, and so does the result. When one passage carries the entire 
answer, sequence-level scores higher, because token-level keeps averaging the two weak 
passages back in at every step and dilutes the strong one. That is the whole trade in one 
number, and it explains the table above: most open-domain question answering has the 
answer sitting in one passage, which is RAG-Sequence's case, while Jeopardy question 
generation asks for a clue assembled from several facts, which is RAG-Token's.
At the time, researchers treated sequence versus token as a research trade-off. RAG-se-
quence was a simple baseline that was easier to implement and debug, while RAG-token 
tested whether switching the retrieved document at the token level improved synthesis. 
RAG-token’s roughly 7% accuracy gain provided convincing evidence that marginaliza-
tion, meaning considering and weighting multiple retrieved passages, actually worked.
Today, practitioners have moved beyond choosing between these two designs. Most 
production systems either concatenate retrieved documents and let a large model syn-
thesize, or they use reranking, hybrid search, and iterative retrieval to manage multiple 
sources. These approaches blur the original sequence versus token divide.
As practical guidance: prefer single-source, sequence-inspired retrieval when 
answers typically live in one document, and you need predictability and low cost; prefer 
multi-source processing when synthesis across documents is required; and use iterative 
retrieval when queries demand complex, multi-step reasoning. The enduring lesson 
from the original experiment is that how you combine evidence matters as much as 
what evidence you retrieve.
The distinction between RAG-sequence and RAG-token laid the groundwork for a 
taxonomy of retrieval-augmented architectures. Systems like Fusion-in-Decoder (FiD) 
take the RAG-token idea further, processing all documents in parallel rather than 
selecting one per token. Others, like Retrieval-Enhanced Transformer (RETRO), blur 
the line by retrieving at the chunk level rather than the document level.
But the fundamental insight remains: the way you combine retrieval with genera-
tion, whether you commit to a single source or synthesize across many, determines what 
kinds of questions your system can answer. This architectural choice, first articulated in 
the RAG paper, continues to shape how we build AI systems that can truly understand 
and work with human knowledge.
The original research question, whether fine-grained document mixing improves 
generation quality, was answered: yes, but with trade-offs. Today's systems apply this 
insight with hybrid retrieval, reranking, and structured prompting that deliver similar 
benefits with less architectural complexity.

## Page 75

68 chapter 4 Retrieval-augmented generation for knowledge tasks
Understanding this historical evolution helps you make better architectural deci-
sions. When you're designing a RAG system, you're still answering the same fundamen-
tal questions Lewis et al. posed in 2020, with more tools and patterns to work with.
The architectural nuances of RAG-sequence and RAG-token reveal how the original 
RAG paper aimed for optimal answer quality. But a major factor in RAG's widespread 
success came as much from its practical deployability and efficient training as from its 
architectural elegance. This brings us to the fine-tuning process, which allowed RAG to 
adapt quickly to diverse knowledge tasks without prohibitive computational costs.
4.4 Fine-tuning for downstream tasks
RAG's practicality shines in its training process, which was a fundamental reason for 
its success over competitors such as REALM. Lewis et al. proposed a method for jointly 
fine-tuning the retriever and generator on downstream tasks, the step that sets RAG 
apart from bolting two off-the-shelf components together.
Unlike REALM, which required complex and costly end-to-end pre-training, RAG 
is designed for efficient fine-tuning. The insight is that the document encoder (which 
indexes the entire knowledge base) can be kept frozen. The knowledge base doesn't 
need to be reindexed during training. Instead, training focuses on improving only two 
components:
The query encoder: Learns to embed a question so that the passages answering it 
come back from the frozen index. Only the question side moves, so the index built once 
stays valid.
The generator: Learns two habits that a stock language model does not have. The 
first is to lean on the passages rather than on its own memory, which is what stops it from 
answering confidently from a half-remembered fact when a document in front of it says 
otherwise. The second is to stop when the passages do not support an answer, rather 
than filling the gap with something plausible.
The training data is ordinary supervised question-answer pairs from the target task, 
Natural Questions or TriviaQA in the paper, and the loss is the usual next-token objec-
tive on the target answer with the retrieved passages sitting in the input. Nothing exotic 
happens; what makes it RAG training rather than plain fine-tuning is that the retrieved 
passages are in the context while the loss is computed, so the model is graded on using 
them.
The pattern in section 4.7, and in most production systems, uses an off-the-shelf 
embedding model and an off-the-shelf chat model with no fine-tuning at all. That is 
naive RAG; it works, and the difference is that a fine-tuned generator has been taught to 
defer to its context, while a prompted one is being asked to, and asking works less often 
than training.
This approach cuts the computational cost and complexity of training. By not updat-
ing the document encoder, RAG avoids the need for the costly, asynchronous index 
refreshes that made REALM impractical for many teams. This efficiency is a primary 
reason why RAG, and not REALM, became the industry standard.

## Page 76

69
Fine-tuning for downstream tasks
One number illustrates why RAG succeeded where REALM struggled: 400. That's 
how many TPU hours REALM needed just to refresh its document index during train-
ing. For most teams, this was a deal-breaker. RAG's advance was economic as much as 
architectural. By freezing the document encoder and fine-tuning only what was neces-
sary, RAG turned an intractable training problem into something a small team could 
tackle over a weekend.
To understand RAG's training efficiency, we must first understand what made REALM 
impractical. REALM's end-to-end training updated three components simultaneously:
¡	Document encoder: Processed 13 million Wikipedia passages
¡	Query encoder: Converted questions to embeddings
¡	Generator: Produced answers from retrieved documents
Each training step could change how documents were encoded, which meant the 
entire index had to be periodically refreshed. The paper's authors called this “asyn-
chronous index refresh,” a euphemism for an engineering nightmare that required:
¡	Dedicated infrastructure for rebuilding indexes during ongoing training.
¡	Complex synchronization ensures consistency.
¡	Hundreds of TPU hours spent just on index refreshes.
¡	Custom distributed training code that few teams could replicate.
RAG's insight was deceptively simple: what if we just... didn't update the document 
encoder? This seemingly small change had massive implications:
Consider the practical implications of freezing the document encoder. REALM was 
trained entirely on TPUs. The initial encoding run processed over 13 million passages 
and required about 400 TPU-hours.
In contrast, RAG's training cost was dramatically lower. Its initial document encoding 
was a one-time expense of 15 days, with the benefit of reusability. Because the document 
encoder was frozen, no index refreshes were needed. Fine-tuning the query encoder 
and generator required only two to three days, for a total of just two to three days of 
GPU time, assuming preencoded documents. This represented an impressive 50-fold 
reduction in training cost.
RAG's training approach embodies an important principle: not every part of a system 
needs to be perfect; it just needs to be good enough and work well together. By accept-
ing a “good enough” frozen retriever and focusing optimization efforts on the query 
encoder and generator, RAG achieved 95% of REALM's performance at 5% of the cost.
This pragmatic approach—knowing what to freeze and what to train—is perhaps the 
most important lesson from RAG. In the race to build practical AI systems, the winner 
isn't always the most sophisticated solution, but the one that balances performance with 
practicality.
The efficiency of RAG's fine-tuning process, a technique often skipped in favor 
of prompt engineering or retrieval to save costs, was a key enabler. But did this prag-
matic approach truly deliver superior performance? To answer this, we turn to the

## Page 77

70 chapter 4 Retrieval-augmented generation for knowledge tasks
definitive empirical evidence from the original RAG paper: its performance on the 
challenging natural questions benchmark. This case study shows how RAG's modu-
larity, combined with fine-tuning, allowed it to significantly outperform the reigning 
champions of its time.
4.5 Case study: Open-domain question answering
The RAG paper offered conclusive evidence for this modular approach on the Natural 
Questions (NQ) benchmark, a compilation of search queries from real users, each 
paired with corresponding Wikipedia pages containing the answers.
This was far from a trivial benchmark; it represented authentic information needs, 
with questions such as “What is the ozone layer and how does it affect Earth?” “Who 
plays Voldemort in the Harry Potter movies?” and “When did the Soviet Union col-
lapse?” Given only the question, the system had to locate and generate the precise 
answer from 21 million Wikipedia passages, without any additional context or hints, 
searching all of Wikipedia.
Among the top contenders, the Text-to-Text Transfer Transformer (T5), with 11 bil-
lion parameters, stood as Google's colossal model. It memorized what it could during 
pretraining on 750 GB of text. When given a question, T5 generated an answer purely 
from its internal parameters, without retrieval or external knowledge. Its strengths were 
answering questions about anything it had encountered during training, but its weak-
nesses included knowledge frozen at training time, a tendency to hallucinate, and high 
computational cost.
Dense passage retrieval (DPR) was a specialized retrieval system. It excelled at 
finding the most relevant passage and extracting the exact answer span, without any 
generation, focusing solely on precise extraction. Its main strength was its consistent 
grounding in real documents, making it ideal for factual lookups. But it could only 
return verbatim text, failing when answers required synthesis.
REALM, the previous challenger, was notable as the first end-to-end trained retriev-
al-augmented model, a technical marvel previously discussed in chapter 3. Its strength 
was its jointly optimized retrieval and generation, but it was expensive to train and 
required complex infrastructure.
Finally, our protagonist RAG emerged as a modular upstart, ingeniously combining 
a frozen DPR retriever with a BART generator, and requiring only a modest two to three 
days of fine-tuning. The results were clear: RAG outperformed both competitors. It 
achieved greater accuracy than T5-11B, suggesting that on-demand access to external 
knowledge beats memorization. It also outperformed DPR, showing stronger overall 
performance.
RAG's advantage was its ability to use external sources to synthesize answers. It could 
produce a correct response even when the exact wording wasn’t present in any single 
document. This capability made it resilient to the “Not Extracted” (FP5) failure mode 
that hampered purely extractive models.

## Page 78

71
Case study: Open-domain question answering
4.5.1 Round 1: Exact answers
The primary evaluation metric was Exact Match (EM), which measures the percent-
age of times the model produced an answer identical to the correct one. This all-or-
nothing metric meant the system either provided “1969” for the question “When did 
humans first land on the moon?” or it failed. The results showed that RAG performed 
better. Despite having about 27 times fewer parameters than T5-11B and being trained 
in a fraction of the time, RAG achieved 29% higher accuracy than T5-11B.
To understand RAG's success, consider this question: “What is the largest city in the 
Pacific Northwest?”
T5-11B answered “Vancouver,” a hallucination based on partial knowledge and, by 
most definitions, an incorrect answer.
DPR found a relevant passage listing “major cities include Seattle, Portland, and Van-
couver,” but failed to synthesize which was the largest.
RAG retrieved three passages: one listing Pacific Northwest cities, another provid-
ing Seattle's population as 750,000, and a third describing Seattle as “the largest city 
in the Pacific Northwest.” By synthesizing this information, RAG accurately generated 
“Seattle.”
This pattern of combining diverse evidence to form precise answers was observed 
across thousands of questions, which is where RAG earns its keep: retrieving relevant 
passages and reasoning across them.
4.5.2 Round 2: Efficiency
Accuracy is only part of performance; deployment matters too, and this is where RAG 
pulled ahead.
T5-11B required an inference time of 890 milliseconds, 44 GB of memory, and an 
estimated cost of $450 per million queries. REALM had an inference time of 780 mil-
liseconds, used 25 GB of memory, and cost $380 per million queries; RAG operated 
much more efficiently. Purely retrieval-based DPR was the fastest, with an inference 
time of 45 milliseconds, 2 GB of memory, and a cost of $15 per million queries.
RAG balanced speed and cost: 125 milliseconds, 8 GB of memory, and approximately 
$65 per million queries. This made RAG seven times faster than T5-11B, only three 
times slower than pure retrieval, and economically viable for large-scale production 
deployments.
4.5.3 Round 3: Knowledge update
Researchers also tested each system's ability to process updated information by asking 
about events that occurred after the models' training cutoff. For instance, when asked 
“Who won the 2019 NBA Finals?” with models trained on 2018 data, T5-11B incorrectly 
answered “Golden State Warriors,” showing that its knowledge was frozen in 2018. DPR 
retrieved the correct 2019 passage but could not synthesize a natural language answer. 
REALM would have required complete retraining, consuming 200 GPU-days, making 
it impractical to keep the index current.

## Page 79

72 chapter 4 Retrieval-augmented generation for knowledge tasks
In contrast, RAG could swap in the 2019 Wikipedia index and correctly answer 
“Toronto Raptors” without any retraining. This was a fundamental shift, showcasing 
RAG's unique ability to remain current and adaptable, while other models quickly 
became obsolete.
4.5.4 Ablation studies: Why each component matters
The researchers deactivated various components of RAG to identify each component’s 
contribution. When tested without marginalization, relying solely on the top one doc-
ument, performance declined from 44.5% to 41.5%, indicating a loss in the system's 
capacity to synthesize evidence from multiple sources. Without fine-tuning and using 
only pretrained models, performance fell to 37.2%, producing verbose, unfocused 
answers.
Using smaller retrieval sets, specifically with K=1 instead of K=5, reduced perfor-
mance to 39.8% and caused the model to miss information in lower-ranked documents. 
Using the RAG sequence instead of the RAG token dropped performance to 41.5%, 
suggesting a diminished ability to synthesize across documents. These experiments 
showed that every component contributed to RAG's final performance.
4.5.5 Where RAG struggled
Despite its strengths, RAG had limitations. Researchers identified three primary failure 
modes.
Multi-hop reasoning is one recurring shape of failure. For example, questions such 
as “What was the population of Thomas Jefferson's birthplace?” required a two-step 
process: first identifying Jefferson's birthplace (Shadwell), and then subsequently 
determining Shadwell's population. RAG couldn’t chain facts within a single round of 
retrieval.
Temporal reasoning is another. A question such as “Who was president when the 
iPhone was released?” required finding the iPhone's release date (2007) and identifying 
the president in office that year. RAG struggled with performing temporal alignment.
Retrieval failures are the third, occurring when the correct document was not among 
the top K retrieved results. No amount of generation could compensate for the missing 
foundational information. Where those three land in an error budget is worth know-
ing, because the intuition that retrieval is a small problem is wrong. Kin Kwan Leung 
and colleagues hand-annotated 832 RAG errors against a sixteen-type taxonomy and 
reported them by pipeline stage: chunking 29.7%, retrieval 31.5%, reranking 7.1%, 
generation 32.7% (“Classifying and Addressing the Diversity of Errors in Retrieval-Aug-
mented Generation Systems”, arXiv 2510.13975). Failures are spread across every stage 
rather than concentrated anywhere, and the split shifts with the question: a separate 
analysis found retrieval causing 47% of errors on straightforward factoid questions and 
the burden moving toward reasoning on multi-hop ones. Do not carry one fixed break-
down into your own system. Measure yours.

## Page 80

73
Building a basic RAG pipeline
These shortcomings in RAG's initial design spurred the development of improve-
ments, including multi-hop RAG, chain-of-thought reasoning, and iterative retrieval 
techniques (covered in chapters 11 and 13).
RAG's impressive performance extended across multiple datasets. The paper tested 
RAG on five distinct question-answering tasks: Natural Questions, WebQuestions, 
CuratedTrec, MS-MARCO, and TriviaQA. RAG was the top model on four out of five, 
demonstrating its consistency and robustness across diverse information-seeking tasks.
4.5.6 The verdict
The case study proved three crucial points:
1 Modularity wins: RAG's frozen retriever plus a trainable generator outperformed 
end-to-end systems that cost 100x more to train.
2 Synthesis is key: Generating novel answers from retrieved evidence, rather than 
just extracting spans, was the decisive advantage.
3 Practicality matters: RAG's high accuracy, reasonable speed, and updatable 
knowledge made it the only viable option for production systems.
RAG was a better way to build AI systems. This empirical validation triggered rapid 
adoption, transforming RAG from an academic paper into the industry standard 
almost overnight.
The natural questions case study cemented RAG's theoretical and empirical superi-
ority. But how does this advanced architecture translate into a working system you can 
build today? The next section moves from theory to practice, showing how to build a 
functional RAG pipeline with readily available tools, using the 'naive RAG' pattern.
4.6 Building a basic RAG pipeline
Let’s put theory into practice by building a complete, end-to-end RAG pipeline in 
Python for a Q&A system over a small set of technical documents. The code we'll build 
here is the foundation of real systems serving millions of users. Whether you're build-
ing a customer support bot, a research assistant, or a code documentation system, this 
RAG pattern is your starting point. Our implementation follows this pipeline:
User question
Retrieval
Generation
Query encoder Vector search Retrieved documents
GeneratorAnswer
Question + documents
Figure 4.3 An end-to-end RAG pipeline for question answering, in which a user question is embedded for 
vector search, top-k documents are retrieved, and a generator produces an answer using the retrieved 
context.

## Page 81

74 chapter 4 Retrieval-augmented generation for knowledge tasks
As shown in figure 4.3, a user question is processed by the query encoder for vector 
search to retrieve relevant documents. These documents, along with the original ques-
tion, are then passed to the generator to produce the final answer.
The retrieval component covers the steps involved in finding relevant information. 
The user question is passed to the query encoder, which transforms it into a format 
suitable for search. The encoded query is then used for vector search to identify and 
retrieve documents from a knowledge base. Together, the query encoder, vector search, 
and retrieved documents make up the retrieval stage.
The generation component then formulates the answer. This stage begins when the 
retrieved documents (along with the original question) are sent to the generator. The 
generator's role is to synthesize this information and produce the final answer. Together, 
the generator and its output represent the generation stage of the RAG pipeline.
The RAG workflow is straightforward: first, chunk the documents into manageable 
pieces (typically 500 to 1,000 tokens); next, embed the chunks to transform them into 
vectors; then, store the vectors efficiently in a database. For each user query, embed 
it, find similar vectors in the database, retrieve the corresponding document chunks, 
prompt the LLM with those chunks and the original query, and return the generated 
answer.
The naive RAG architecture is fundamentally a simple pipeline: retrieve data, insert 
it into a prompt, and let the LLM generate an answer. To make this concrete, we can 
implement the entire flow using LangChain’s modular framework and Hugging Face's 
open-source components.
The process involves four key computational steps:
1 Load & chunk: Split the PDF into small passages.
2 Embed & index: Convert text chunks into dense vectors and store them for fast 
search.
3 Generate: Initialize a language model capable of synthesizing text.
4 Chain: Connect the retriever and the generator.
We build it in two halves. The first turns a PDF into a searchable index, which is the 
non-parametric memory of section 4.1; the second retrieves from that index and hands 
what it finds to a generator. Listing 4.2 is the indexing half, and it runs on the RAG 
paper itself.
Listing 4.2 Turning a paper into a searchable index.
from langchain_community.document_loaders import PyPDFLoader 
from langchain_text_splitters import RecursiveCharacterTextSplitter 
from langchain_huggingface import HuggingFaceEmbeddings 
from langchain_community.vectorstores import FAISS
PAPER = "https://arxiv.org/pdf/2005.11401" 
splitter = RecursiveCharacterTextSplitter(
  chunk_size=512, chunk_overlap=50
)                                                
Chunks of 512 characters 
with 50 of overlap.

## Page 82

75
Building a basic RAG pipeline
chunks = PyPDFLoader(PAPER).load_and_split(text_splitter=splitter) 
embeddings = HuggingFaceEmbeddings(                      
  model_name="sentence-transformers/all-mpnet-base-v2"
)
index = FAISS.from_documents(chunks, embeddings)  
print(f"{len(chunks)} chunks indexed")
The loader takes a URL as readily as a path, so nothing is downloaded by hand. It 
prints 155 chunks indexed. Those 155 vectors are the whole non-parametric memory: 
no weights were trained, and swapping in a different paper means rerunning this cell 
and nothing else, which is the modular property section 4.1.3 argues for.
Listing 4.3 is the other half. A question goes to the index, the passages that come 
back go into a prompt, and the model answers from them.
Listing 4.3 Retrieving, then generating from what was retrieved.
from langchain_core.prompts import ChatPromptTemplate 
from providers import get_chat_model
 
llm = get_chat_model(temperature=0)            
prompt = ChatPromptTemplate.from_template(
  "Answer from the context only. If the context does not " 
  "contain the answer, say so.\n\n{context}\n\n" 
  "Question: {question}"
)                                                      
chain = prompt | llm  
 
def answer(question, k=3): 
  docs = index.similarity_search(question, k=k)        
  context = "\n\n".join(d.page_content for d in docs) 
  reply = chain.invoke({"context": context, "question": question}) 
  pages = [d.metadata["page"] for d in docs]            
  return reply.content, pages
Ask it something the paper states plainly, and it works:
>>> What are the two RAG formulations the paper proposes? The two RAG 
formulations proposed in the paper are the RAG-Sequence model and the 
RAG-Token model. pages: [2, 2, 9]
The answer is right, and the page numbers let you check it: RAG-Sequence and RAG-To-
ken are introduced on page 2. That is grounding and traceability in one output, and it 
is the difference between this and a model answering from its weights, where there is 
nothing to audit.
Now ask something the paper also states plainly on its first page:
>>> Which retriever does RAG use to find documents? The context does not 
contain the answer. pages: [17, 7, 18]
A local embedding model, 
no API key required. It is 
768 dimensions and runs 
on a CPU.
The provider helper picks 
Anthropic, OpenAI or 
OpenRouter.
Two instructions. Without 
permission to decline, the 
model invents an answer 
when retrieval misses.
The pipe is LangChain's 
composition operator.
Take the three nearest 
chunks and stop.
Makes the answer 
auditable with the page 
numbers.
Builds the index in 
memory. FAISS makes the 
lookup fast even at scale.

## Page 83

76 chapter 4 Retrieval-augmented generation for knowledge tasks
The answer is DPR, named in the introduction. Retrieval returned pages 17, 7, and 
18, so the generator never saw it and said so. Nothing here is broken: the embedding 
model matched the word “retriever” against passages that discuss retrieval at length 
rather than the sentence that names one; the top-3 cutoff threw away everything else, 
and the generator did the only honest thing left to it. This is the failure mode section 
4.7.2 is about, reproduced in nine lines, and it is the reason chapters 7 through 11 
exist. Change one thing, k=3 to k=8, and the answer comes back; change the corpus to 
a million documents, and it stops coming back again.
One dependency note before you run this. langchain-community, which supplies 
both the PDF loader and the FAISS wrapper here, prints a deprecation warning on 
import: it is being sunset in favor of standalone integration packages. The imports 
work today, and the companion repository pins versions where they do. Expect the 
FAISS import to move to a langchain-faiss package during this book's life, and check 
the LangChain changelog before assuming a two-year-old tutorial's import paths still 
resolve.
This foundational implementation can be enhanced for production environments. 
For better retrieval, you can choose more advanced embedding models, such as Ope-
nAI's text-embedding or Cohere's offerings. Smarter chunking strategies that respect 
a document’s semantic and structural divisions, such as sections and paragraphs, can 
further improve performance.
RAG systems improve on this baseline with hybrid search and reranking for retrieval 
quality, and with tokens streamed as they are generated for a more fluid interaction. 
Measure retrieval precision and answer quality as you add each one, which chapter 14 
covers in full.
This basic RAG pipeline, often called naive RAG, showcases the pattern's funda-
mental simplicity and power. This accessible iteration, more than the original paper's 
fine-tuning and marginalization, helped transform RAG from research into an industry 
standard. Let's explore how this pragmatic simplification sparked a new paradigm in AI 
development.
4.7 Canonical RAG vs. naive RAG
The RAG paper did more than just introduce a new architecture; it provided a con-
crete, reproducible recipe that turned retrieval-augmentation from a niche research 
idea into the dominant paradigm for enterprise AI. Its influence was immediate, in 
academia and industry alike.
The original RAG paper described a system with end-to-end training, where the 
retriever and generator were fine-tuned jointly, and answers were produced by margin-
alizing over multiple documents. This is the canonical RAG.
Engineering teams across the industry implemented a simplified, more modular ver-
sion that quickly became known as naive RAG. This practical pattern is what powers 
most production systems today:

## Page 84

77Canonical RAG vs. naive RAG
¡	Embed query: Take the user query and convert it to a vector.
¡	Retrieve top-K: Search a vector database for the k most similar document chunks.
¡	Stuff in prompt: Concatenate those chunks with the original query into a large 
prompt.
¡	Call LLM: Send the combined prompt to an off-the-shelf, pretrained LLM (like 
GPT-5) with no joint training.
Naive RAG adopts RAG's core insight of separating retrieval from generation and relies 
on pretrained LLMs from providers such as OpenAI and Anthropic for generation. It 
also sidesteps the original paper’s marginalization calculus and token-level document 
switching, instead relying on the LLM’s attention mechanism to weigh multiple pas-
sages during generation.
By using off-the-shelf retrievers and generators, naive RAG requires no fine-tuning 
and keeps complexity low. This simplification reduces costs and engineering effort, but 
it may sacrifice the nuanced performance gains of a carefully fine-tuned system.
Table 4.2 Canonical RAG vs naive RAG
Feature Canonical RAG (Lewis et al., 2020) Naive RAG (Industry Standard)
Definition The original research involved 
sophisticated joint training and 
explicit probabilistic marginalization 
over retrieved documents.
A simplified, practical pattern using off-
the-shelf components, relying on the LLM's 
inherent capabilities to integrate retrieved 
context.
Training Jointly fine-tuned the retriever and 
generator for the specific task.
No joint training; uses a pretrained 
retriever and LLM.
Document Fusion Employs explicit marginalization 
(e.g., RAG-Sequence, RAG-Token) to 
weigh document contributions.
Concatenates retrieved documents into 
the LLM's prompt; relies on the LLM's 
attention to handle context.
Complexity Higher architectural and computa-
tional complexity requires special-
ized training.
Much simpler to implement and deploy; 
significantly lower computational cost.
Legacy Established the fundamental retriev-
al-augmented generation pattern 
that subsequent work has refined 
but not replaced.
The default architecture for most real-
world RAG applications is due to its acces-
sibility and effectiveness.
Naive RAG spread quickly because it was simple to implement, required no fine-tuning, 
and was supported by tools such as LangChain and LlamaIndex. For many real-world 
tasks, it was good enough, delivering strong performance with far less engineering and 
compute than end-to-end trained alternatives.
The enduring lesson is not that you must fine-tune every RAG system, but that the 
architecture enables inexpensive, domain-specific fine-tuning if and when it's needed. 
The original paper's fine-tuning approach showed that this worked, laying the ground-
work for the more practical naive RAG pattern to emerge. Today, anyone can quickly 
develop and deploy RAG solutions with just a few lines of code.

## Page 85

78 chapter 4 Retrieval-augmented generation for knowledge tasks
RAG's success also made it possible to build scalable systems that can answer almost 
any question by using external information storage (open-book, open-domain). The 
following table visually maps out the concepts of open-book and closed-book, and pro-
vides examples.
Table 4.3 Open-book, closed-book, closed-domain, open-domain
Feature Closed-Book (Internal  Memory Only) Open-Book (Can Access External Data)
Closed-Domain 
(Specific Topic)
A bot that recites company HR poli-
cies from its training data.
An airline bot that checks a live flight sta-
tus database to answer your query.
Open-Domain (Gen-
eral Knowledge)
A standard LLM answering a his-
tory question based on its general 
training.
A web assistant that searches the internet 
to tell you about today's news.
The press and industry analysts framed this pattern as a practical fix for the main busi-
ness problems of LLMs. As WIRED noted, “RAG can reduce hallucinations,” and Pat-
rick Lewis, the paper's lead author, told TIME that the goal was to create a world with 
“footnotes that you can investigate.” This promise of auditable, updatable, and more 
accurate AI was exactly what enterprises were looking for.
A pattern that worked, plus accessible open-source tooling, created the conditions for 
everything that followed. The RAG architecture, in its simplified “naive” form, became 
the undisputed standard for building knowledge-grounded AI systems, catalyzing the 
growth of the entire vector database industry and frameworks such as LangChain.
RAG's largest contribution was its proof of three principles, which outlived the archi-
tecture that demonstrated them. First, the separation of concerns worked, demonstrat-
ing that keeping knowledge storage (retrieval) distinct from reasoning (generation) 
resulted in systems that were more maintainable, updatable, and comprehensible. This 
modularity showed that specialized components, each good enough at its task, with the 
retriever for finding information and the generator for synthesizing it, could collec-
tively outperform monolithic systems.
Second, RAG showed that strategically combining pretrained components could 
achieve superior performance without the prohibitive cost of expensive end-to-end 
training. This ushered in a “hot-swap revolution,” allowing AI systems to stay current 
with real-time information and adapt rapidly to changing data without requiring com-
plete retraining, transforming AI from a research curiosity into a business tool.
Third, the principle that simplicity enables adoption became evident in the evo-
lution of naive RAG. This pragmatic approach, which favored straightforward 
retrieve-and-generate pipelines over the paper's marginalization and joint training, was 
not a degradation but an optimization for real-world deployment, making RAG accessi-
ble to nearly every developer and, in turn, transforming an entire industry.
Central to all these principles was the groundbreaking insight that synthesis changes 
everything: RAG's unique ability to generate novel answers by integrating evidence 
from retrieved documents, rather than extracting text, was the advance, mirroring how

## Page 86

79
Canonical RAG vs. naive RAG
people work with information. Today, when you interact with an AI customer service 
agent, read an AI-generated report, or ask a coding assistant for help, you're likely expe-
riencing a descendant of the RAG architecture.
In academic circles, the response was immediate. The paper, published in November 
2020, had accumulated over 2,000 citations by the end of 2021, which is an astronom-
ical number for a machine learning paper. Stanford's CS224N and Berkeley's CS285 
added RAG to their curricula within a year.
4.7.1 The RAG ecosystem
Naive RAG's simplicity sparked an expansion in the tooling ecosystem, streamlining 
implementation even further. This growth produced a tooling layer of its own. For the 
storage layer, dedicated vector databases became the memory layer for AI applications. 
Weaviate was open-sourced in 2019, Pinecone shipped as a managed service at the end 
of 2020, and Qdrant's client followed in early 2021. Chroma belongs to the wave after 
this one: its repository was created in October 2022, and the first release reached PyPI 
in February 2023, a few months behind LangChain's own first release in October 2022.
At the same time, orchestration frameworks such as LangChain, LlamaIndex, and 
Haystack emerged as the “glue,” explicitly designed to abstract away complexity and 
provide structured pipelines for RAG patterns. Embedding services from major players 
like OpenAI and Cohere, alongside specialized providers like Voyage AI, made embed-
ding generation straightforward and tuned for retrieval, completing the toolkit for 
naive RAG.
By mid-2022, naive RAG had achieved widespread adoption across various domains. 
Customer support is the exception that shows the shape of the transition, because it 
had the retrieval half for years before it had a generator to put behind it. Zendesk's 
Answer Bot, shipped in 2017, used “a class of state-of-the-art machine learning algo-
rithms known as deep learning to identify relevant articles” and then sent the customer 
an article somebody had already written (Yau, “How Zendesk Serves TensorFlow Mod-
els in Production,” 2017; https://zendesk.engineering/how-zendesk-serves-tensor-
flow-models-in-production-751ee22f0f4b). Intercom's Resolution Bot matched an 
incoming question against a library of answers its own support team wrote, seeded a 
hundred at a time. The generator arrived in March 2023, when Intercom shipped Fin 
on GPT-4 to “consume your help center articles, and use the information to answer 
customer questions directly” (Reid, “Announcing Intercom's new AI chatbot,” 2023; 
https://www.intercom.com/blog/announcing-intercoms-new-ai-chatbot/). Retrieve-
then-answer was running in support six years before retrieve-then-generate replaced 
the second half.
Developer tools show the difference between stuffing a prompt and retrieving into 
one. GitHub Copilot, generally available in June 2022, did not retrieve at all: “The first 
version was only able to consider the file you were working on in your IDE to be contex-
tually relevant.” What improved it was neighboring tabs, which scan the files the devel-
oper happens to have open and add lexical matches to the prompt, worth a 5% relative

## Page 87

80 chapter 4 Retrieval-augmented generation for knowledge tasks
lift in accepted suggestions. Writing in May 2023, GitHub still put retrieval in the future 
tense: “Today, we're experimenting with vector databases that could create a custom-
ized coding experience for developers working in private repositories” (Rosenkilde, 
“How GitHub Copilot is getting better at understanding your code,” 2023; https://
github.blog/ai-and-ml/github-copilot/how-github-copilot-is-getting-better-at-under-
standing-your-code/). An index over the whole repository shipped with Copilot Enter-
prise, previewed in November 2023.
Enterprise search ran the same order. What Microsoft had in mid-2022 was a seman-
tic reranker in Azure Cognitive Search, now Azure AI Search, and the documenta-
tion is blunt about where it stops: it reranks only the top 50 results, and “Captions and 
answers are always verbatim text from your index. There's no generative AI model in 
this workflow that creates or composes new content” (https://learn.microsoft.com/
en-us/azure/search/semantic-search-overview). Grounded generation over corporate 
documents arrived with Microsoft 365 Copilot in March 2023, and on Google's side 
with Enterprise Search on Generative AI App Builder in June 2023, renamed Vertex AI 
Search that August.
In specialized applications, the pattern showed up wherever the corpus was the prod-
uct: Elicit searching across academic papers, and Perplexity, which first appeared in 
December 2022, answering from web content with citations attached. Both have since 
grown past retrieve-then-generate, Elicit in particular, which screens results and extracts 
them into structured tables before it writes anything.
The pattern for naive RAG rapidly crystallized into a standard recipe, requiring only 
a few ingredients: a document corpus comprising PDFs, various documents, or web 
pages, an embedding model such as those from OpenAI or Sentence-Transformers, a 
high-availability vector store like Pinecone, FAISS, or Chroma, and a frontier LLM such 
as GPT-4, Claude, or Llama.
4.7.2 Limitations of naive RAG
As naive RAG became more prevalent, its inherent limitations began to surface as 
natural consequences of the simplifications that made it so accessible. One primary 
challenge was the retrieval bottleneck: if the retriever failed to identify truly relevant 
documents, the system’s performance suffered, regardless of LLM intelligence.
Another constraint was the context window limit of LLMs. Even with expanded win-
dows of 32,000 or 100,000 tokens, it remained impossible to feed unlimited documents 
without exceeding capacity. The obvious question now that windows run to a million 
tokens is whether retrieval is still needed at all, and the honest answer is more inter-
esting than either camp's version. Measured across question-answering benchmarks, 
long context generally beats retrieval, with one qualification that matters here: sum-
marization-based retrieval matches long context while chunk-based retrieval underper-
forms both, and retrieval keeps its advantage on dialogue and general queries (Li et al., 
“Long Context vs. RAG for LLMs: An Evaluation and Revisits,” 2024; https://arxiv.org/
abs/2501.01880). Chunk boundaries are the weakness, not retrieval itself, which is why

## Page 88

81Summary
chapter 10 builds a tree of summaries and chapter 13 spends its length on what survives 
compression.
The coherence problem arose because concatenating retrieved chunks often 
resulted in a disjointed or unnatural context for the LLM. The attribution challenge 
also became apparent, as it became difficult to precisely cite which facts came from 
which specific sources without deliberate tracking.
Finally, a latency problem meant that the combined retrieval and generation steps 
led to minimum response times of two to three seconds.
These limitations were inherent trade-offs of naive RAG's accessibility. They also 
ignited the next wave of innovation, inspiring advancements such as Hypothetical Doc-
ument Embeddings (HyDE), which chapter 7 implements, aimed at the query-docu-
ment mismatch. Self-RAG, which chapter 9 implements, gave the model the decision 
of when and what to retrieve. Forward-Looking Active Retrieval (FLARE) went further 
and triggered retrieval mid-sentence whenever the model's own confidence dropped; 
this book does not implement it, and its idea returns in chapter 11 as a planner that 
decides what to fetch before generation starts. All these innovations refined the founda-
tional naive RAG framework rather than replacing it.
The core challenge of synthesizing evidence from many documents, while hitting 
the context window limit and suffering from the coherence problem, demanded an 
architectural pivot. This necessity led directly to the Fusion-in-Decoder (FiD) architec-
ture, which provides a paradigm for scaling RAG to hundreds of documents, and is the 
focus of chapter 5.
All the extensions that we'll discuss share RAG's fundamental insight: AI systems 
have to read rather than only remember, draw on knowledge that lives outside their 
parameters, and show which sources they used.
If you're building an AI system today, you're probably building some variant of RAG, 
whether you realize it or not. The pattern has become so fundamental that it's often 
invisible. Understanding its principles, why it works, when it fails, and how to improve it 
is the groundwork for everything that follows.
Summary
¡	Retrieval-Augmented Generation (RAG) established a new paradigm by trans-
forming AI systems from “closed-book” models that only memorize to “open-
book” systems that can read and use external knowledge, making AI a practical 
tool for augmenting human intelligence.
¡	The success of RAG catalyzed an entire industry ecosystem, including the devel-
opment of vector databases, frameworks like LangChain, and specialized embed-
ding services, which is the hallmark of a shift that stuck.
¡	RAG's most enduring contribution is the principle that the future of AI lies not in 
building bigger models, but in creating better knowledge libraries and teaching 
AI how to use them.

## Page 89

82 chapter 4 Retrieval-augmented generation for knowledge tasks
¡	The approach of retrieving relevant information and then generating a 
grounded response worked so well that it was quickly incorporated by major plat-
forms, including OpenAI, Anthropic, and Google, to reduce hallucinations and 
improve performance.
¡	The fundamental retrieve-then-generate pattern remains a cornerstone of how 
AI systems work with human knowledge, and the limitations identified in early 
RAG systems are now driving the next frontier of research.

## Page 90

Which contracts meet your criteria—and how many qualify? Learn to extract 
structured information from text and build a knowledge graph, preparing your 
data for questions that require filtering, counting, and aggregation.

## Page 91

84
Constructing knowledge  
graphs with LLMs
This chapter covers 
¡	Structured data extraction
¡	Different approaches to extraction
In this chapter, you will explore the process of constructing knowledge graphs using 
LLMs from unstructured sources like text documents. The focus will be on how 
LLMs can extract and structure data from raw text, transforming it into usable for-
mats for building knowledge graphs.
Relying solely on text embeddings can lead to challenges in scenarios where data 
needs to be structured to answer questions that require filtering, counting, or aggre-
gation operations. To solve the limitations of only using text embeddings, you will 
learn how to transform unstructured data into structured formats suitable for knowl-
edge graph construction, using LLMs for automated data extraction. By the end of 
the chapter, you will be able to extract structured information from raw text, design 
a knowledge graph model for the extracted data, and import this data into a graph 
database.
Chapter 6 from Essential GraphRAG 
by Tomaž Bratanič and Oskar Hane

## Page 92

85
Extracting structured data from text
You’ll begin by exploring a common challenge in legal document retrieval---man-
aging multiple contracts and their terms---and learn how structured data extraction 
provides a solution. Throughout the chapter, you’ll follow examples that illustrate the 
process and guide you step by step through the workflow of constructing a knowledge 
graph from unstructured text.
6.1 Extracting structured data from text
Much of the information found online, and even within companies, exists in unstruc-
tured formats like various documents. However, there are situations where the simple 
retrieval technique using only text embeddings falls short. Legal documents are one 
such example. 
For instance, if you’re asking about the payment terms in a contract with ACME Inc., 
it’s crucial to ensure that the terms are actually from that specific contract and not from 
others. When you simply chunk and retrieve across multiple legal documents, the top 
k chunks you get at retrieval could come from different, unrelated documents, causing 
confusion, as shown in figure 6.1.
What are payment terms
for license agreement
with ACME Inc.?
Contracts Text chunks
Vector index End user
2. Finds most
relevant text chunks
(risk of pulling information
from irrelevant contracts)
1. Search relevant
information
3. Return relevant
chunks
Figure 6.1 Basic vector retrieval strategy might return chunks from various contracts.
Figure 6.1 illustrates how contract documents are broken down into text chunks and 
indexed using text embeddings. When an end user asks a specific question, such

## Page 93

86 chapter 6 Constructing knowledge graphs with LLMs
as about the payment terms of a particular contract, the system retrieves the most 
relevant chunks. However, if multiple contracts contain different payment terms, 
the retrieval process may unintentionally pull information from various documents, 
mixing relevant chunks from the target contract with irrelevant ones from others. 
This happens because the system focuses on retrieving top-ranked text chunks based 
on similarity, without always distinguishing whether the chunks come from the cor-
rect contract. As a result, chunks that share keywords like “payment” or “terms” but 
belong to different contracts may be included, leading to a fragmented and inconsis-
tent view of the terms. This confusion can then be responsible when the LLM tries to 
synthesize these mixed chunks into a coherent answer, ultimately increasing the risk 
of inaccurate or misleading information.
Additionally, consider the following question: How many active contracts do we 
currently have with ACME Inc.? To answer this, you would first need to filter all con-
tracts based on their active status and then count the relevant ones. These types of que-
ries resemble traditional business intelligence questions, where the text-embedding 
approach falls short.
Text embeddings are primarily designed to retrieve semantically similar content, not 
to handle operations like filtering, sorting, or aggregating data. To handle such opera-
tions, structured data is required, as text embeddings alone are not well-suited for these 
operations.
For some domains, structuring data is vital when implementing RAG applica-
tions. Luckily, LLMs excel at extracting structured data from text due to their deep 
understanding of natural language, allowing them to identify relevant information 
accurately. They can be finetuned or guided through specific prompts to locate and 
extract required data points, converting unstructured information into a structured 
format like tables or key–value pairs. Using LLMs for structured data extraction is 
particularly useful when dealing with large volumes of documents where manually 
identifying and organizing such information would be labor intensive and time con-
suming. By automating the extraction process, LLMs enable businesses to transform 
unstructured information into actionable, structured data, which can then be used 
for further analysis or RAG applications.
Imagine you’re working at a company as a software engineer, and you’re part of a 
team tasked with building a chatbot that can answer questions based on the company’s 
legal documents. Since this is a large-scale project, the team is divided into two groups: 
one focused on data preparation and the other on implementing the retrieval systems. 
You’re assigned to the data preparation team, where your job is to process legal doc-
uments and extract structured information. This information will be used to build a 
knowledge graph, following the workflow visualized in figure 6.2.
The workflow visualized in figure 6.2 begins with contract documents as input, 
which are processed using an LLM to extract structured information. In the legal 
domain, you can extract various details such as involved parties, dates, terms, 
and more. Here, the structured output is represented in a JSON format, and this

## Page 94

87Extracting structured data from text
structured information is then stored in Neo4j, which will serve as the foundation for 
the legal chatbot’s data retrieval.
These two examples highlight the limitations of simple text embeddings when it 
comes to handling specific, structured queries, such as asking for payment terms in a 
contract or counting active agreements. In both cases, accurate answers require struc-
tured data rather than relying solely on the semantic similarity of unstructured text. In 
the remainder of this chapter, we’ll dive deeper into how LLMs can be effectively used 
to extract structured data from complex documents and how this structured output 
plays a critical role in constructing reliable knowledge graphs for advanced retrieval 
tasks. To follow along, you’ll need access to a running, blank Neo4j instance. This can 
be a local installation or a cloud-hosted instance; just make sure it’s empty. You can fol-
low the implementation directly in the accompanying Jupyter notebook available here: 
https://github.com/tomasonjo/kg-rag/blob/main/notebooks/ch06.ipynb.
Let’s dive in.
6.1.1 Structured Outputs model definition
Extracting structured data from text is not a new idea; it has been a vital task in data pro-
cessing for many years. Historically, this process was known as information extraction and 
required complex systems, often relying on multiple machine learning models working 
together. These systems were typically expensive to build and maintain, requiring a team 
of skilled engineers and domain experts to ensure they functioned correctly. Due to 
these reasons, only large organizations with substantial resources could afford to imple-
ment such solutions. The high cost and technical barriers made it inaccessible for many 
Contract document Structured data output Knowledge graph
Extraction
using LLMs
Import into
Neo4j
{
"start_date":2024-01-03,
"end_date":2026-01-03,
"parties":[
{
"name":"Acme Inc.",
"location":"USA"
},
{
"name":"Disney Inc.",
"location":"USA"
}
],
"value":10000,
"terms":[
"..."
]
}
Figure 6.2 Building knowledge graphs from text by using LLMs to extract structured data information

## Page 95

88 chapter 6 Constructing knowledge graphs with LLMs
businesses and individuals. However, advancements in LLMs have dramatically simpli-
fied the process. Today, users can prompt an LLM to extract structured information with 
a much lower technical threshold instead of building and training multiple models. This 
shift has opened up a wide range of use cases for structured data extraction. 
Extracting structured data using LLMs has become such a common use case that Ope-
nAI introduced a Structured Outputs feature in its API to simplify and standardize the pro-
cess. This feature allows developers to define the expected output format ahead of time, 
ensuring that the model’s response adheres to a specific structure. Structured Outputs is 
not a separate library; it is a built-in capability of the OpenAI API, available through func-
tion calling or schema definitions. For example, in Python, developers often use libraries 
like Pydantic to define data schemas. These schemas can then be passed to the model, guid-
ing it to produce outputs that match the specified format, as shown in the following listing.
Listing 6.1 Defining the desired output using the Pydantic library
from pydantic import BaseModel
class CalendarEvent(BaseModel):
    name: str
    date: str = Field(..., description="The date of the event. Use yyyy-MM-dd 
format")
    participants: list[str]
The CalendarEvent class in listing 6.1 represents a structured way to capture details 
about an event. It includes a name for the event, a date when it will occur, and a list of 
participants. By defining these attributes explicitly, it ensures that any event data con-
forms to this structure, making it easier to extract and work with event information in a 
reliable and consistent manner. The available types for attributes are 
¡	String
¡	Number
¡	Boolean
¡	Integer
¡	Object
¡	Array
¡	Enum
¡	anyOf
Let’s examine the definition of the date attribute. 
Listing 6.2 date attribute
date: str = Field(..., description="The date of the event. Use yyyy-MM-dd format")
The code in listing 6.2 provides instructions on how to extract data for the date attribute. 
Naming the attribute date signals to the model to focus on date-related information. By

## Page 96

89Extracting structured data from text
using the str type, we specify that the extracted information should be represented as a 
string, as there’s no native datetime type available. Additionally, the description clarifies 
the desired yyyy-MM-dd format. This step is crucial because, although the model knows 
it’s dealing with a string, the description ensures that the date follows the specific format. 
Without this guidance, the str type alone might not convey enough detail about the 
expected output structure. 
Structured Outputs significantly simplifies the development process by ensuring that 
the LLM responses adhere to a predefined schema. This reduces the need for post-pro-
cessing and validation, allowing developers to focus on using the data within their sys-
tems. The feature provides type safety, guaranteeing that responses are always correctly 
formatted, and eliminates the need for complex prompts to achieve consistent output, 
making the process more efficient and reliable overall.
The first step in extracting structured output from legal documents is to define the 
contract data model that needs to be extracted. Since you’re a software engineer and 
not a legal expert, it’s important to consult someone with domain knowledge to deter-
mine which information is most important to extract. Additionally, speaking with end 
users about the specific questions they want answered can provide valuable insights.
Following these initial discussions, you propose the contract data model shown in 
the following listing.
Listing 6.3 Defining the desired output using a Pydantic object
class Contract(BaseModel):
    """
    Represents the key details of the contract.   
    """
    contract_type: str = Field(
        ...,
        description="The type of contract being entered into.",
        enum=contract_types,   
    )
    parties: List[Organization] = Field(   
        ...,
        description="List of parties involved in the contract, with details 
of each party's role.",
    )
    effective_date: str = Field(
        ...,
        description="The date when the contract becomes effective. Use yyyy-
MM-dd format.",   
    )
    term: str = Field(
        ...,
        description="The duration of the agreement, including provisions for 
renewal or termination.",
    )
    contract_scope: str = Field(
        ...,
Description of 
the extracted 
object
Using enum to define the
possible values an LLM can use An attribute can be an 
object like the 
Organization 
in this 
example.
Since the datetime type isn’t 
available, you want to define the 
date format to be extracted.

## Page 97

90 chapter 6 Constructing knowledge graphs with LLMs
        description="Description of the scope of the contract, including 
rights, duties, and any limitations.",
    )
    end_date: Optional[str] = Field(    
        ...,
        description="The date when the contract becomes expires. Use yyyy-MM-
     dd format.",
    )
    total_amount: Optional[float] = Field(
        ..., description="Total value of the contract."
    )
    governing_law: Optional[Location] = Field(
        ..., description="The jurisdiction's laws governing the contract."
    )
The class name, Contract, along with the concise docstring, “Represents the key details 
of the contract,” provide the LLM with a high-level understanding that the desired out-
put should capture essential contractual information. This guides the model to focus 
on extracting and organizing key details, such as the contract type, involved parties, 
dates, and financials. 
In general, attributes can be categorized as either mandatory or optional. When an 
attribute is optional, you designate it with an Optional type, indicating to the LLM that 
the information may or may not be present. It’s vital to mark attributes as optional when 
information could be missing, as otherwise, some LLMs may hallucinate values in an 
attempt to fill the gaps. For instance, total_amount is optional since some contracts are 
simply agreements with no monetary exchange. Conversely, the effective_date attri-
bute is mandatory, as you expect each contract to have a starting date. 
Notice how each attribute includes a description value to provide clear guidance 
to the LLM, ensuring it extracts the desired information accurately. This is a good 
practice, even when some attributes seem obvious. In some cases, you may also want to 
specify the allowed values for a particular attribute. You can achieve this by using the 
enum parameter. For example, the contract_type attribute utilizes the enum parameter 
to inform the LLM of the specific categories to apply. The following listing contains the 
available values for the contract_type parameter. 
Listing 6.4 Contract type enum values
contract_types = [
    "Service Agreement",
    "Licensing Agreement",
    "Non-Disclosure Agreement (NDA)",
    "Partnership Agreement",
    "Lease Agreement"
]
Clearly, the list in listing 6.4 is not exhaustive, as there are additional options that could 
be included.
You can use Optional for attributes 
that might not appear in all contracts.

## Page 98

91Extracting structured data from text
Some attributes may be more complex and can be defined as custom objects. For 
instance, the parties attribute is a list of Organization objects. A list is used because 
contracts typically involve multiple parties, and a custom object allows for extracting 
more than just a simple string about a specific attribute. The code in the following list-
ing defines the Organization object. 
Listing 6.5 Custom Organization object
class Organization(BaseModel):
    """
    Represents an organization, including its name and location.
    """
    name: str = Field(..., description="The name of the organization.")
    location: Location = Field(
        ..., description="The primary location of the organization."
    )
    role: str = Field(
        ...,
        description="The role of the organization in the contract, such as 
     'provider', 'client', 'supplier', etc.", 
    )
The Organization object in listing 6.5 captures the key details of an organization 
involved in the contract, including its name, primary location, and role. The loca-
tion attribute is a nested Location object, allowing us to structure the information into 
values like city, state, and country. As you can see, we can have nested objects, but the 
typical advice is to avoid too many levels of nested objects for better performance. For 
the role attribute, we’ve provided examples like “provider” and “client” but opted not 
to use an enum to avoid restricting the values. This flexibility is important, as the exact 
roles may vary and aren’t entirely predictable. By defining the organization this way, 
the LLM is guided to extract more detailed and structured information about the par-
ties involved. 
Lastly, you need to define the Location object. 
Listing 6.6 Custom Location object
class Location(BaseModel):
    """
    Represents a physical location including address, city, state, and 
country.
    """
    address: Optional[str] = Field(
        ..., description="The street address of the location."
    )
    city: Optional[str] = Field(..., description="The city of the location.")
You can provide possible values in 
the description instead of enum if 
you aren’t providing all possible 
values but only examples.

## Page 99

92 chapter 6 Constructing knowledge graphs with LLMs
    state: Optional[str] = Field(
        ..., description="The state or region of the location."
    )
    country: str = Field(
        ...,
        description="The country of the location. Use the two-letter ISO 
standard.",     
    )
The Location object represents a physical address, capturing details such as the street 
address, city, state or region, and country. All attributes, except for the country, are 
optional, allowing flexibility when full location details may not be available. For the 
country attribute, we guide the LLM to use the two-letter ISO standard, ensuring con-
sistency and making it easier to work with and process across different systems. This 
structure enables the LLM to extract standardized, usable information while allowing 
for incomplete or partial data when necessary. 
You’ve now defined the contract data model, which can be used to extract relevant 
information from the company’s contracts. This model will serve as the blueprint for 
guiding LLMs in structured data extraction. With a clear understanding of the data 
structure in place, it’s time to explore how you can effectively prompt the LLM to 
extract this information. 
6.1.2 Structured Outputs extraction request
With the contract data model defined, you now have a data definition that LLMs can 
follow to extract structured information. The next step is to ensure that the LLM 
understands exactly how to output this data in a consistent format. This is where Ope-
nAI’s Structured Outputs feature comes in. By using this feature, you can guide the 
LLM’s behavior to output data that strictly adheres to the contract model while using 
the chat template. 
The Structured Outputs documentation (https://mng.bz/oZZp) uses system mes-
sages to additionally guide the LLM to focus on the task at hand. By using a system mes-
sage, as shown in the following listing, you can provide clear instructions to steer the 
model’s behavior effectively.
Listing 6.7 System message for structured output extraction
system_message = """
You are an expert in extracting structured information from legal documents 
and contracts.
Identify key details such as parties involved, dates, terms, obligations, and 
legal definitions.
Present the extracted information in a clear, structured format. Be concise, 
focusing on essential
legal content and ignoring unnecessary boilerplate language. The extracted 
data will be used to address
any questions that may arise regarding the contracts."""
LLMs are familiar with ISO standards being 
used for countries, so you instruct the model to 
standardize values based on a specific standard.

## Page 100

93Extracting structured data from text
It’s difficult to provide precise instructions for crafting the ideal system message. 
What’s clear is that you should define the domain and provide the LLM with context 
on how the output will be used. Beyond that, it often comes down to trial and error.
Finally, you define a function that takes any text as input and outputs a dictionary as 
defined by the contract data model.
Listing 6.8 System message for structured output extraction
def extract(document, model="gpt-4o-2024-08-06", temperature=0):
    response = client.beta.chat.completions.parse(
        model=model,
        temperature=temperature,
        messages=[
            {"role": "system", "content": system_message},   
            {"role": "user", "content": document},    
        ],
        response_format=Contract,  
    )
    return json.loads(response.choices[0].message.content)
The extract function in listing 6.8 processes a text document and returns a dictionary 
based on the contract data model. It utilizes the latest GPT-4o model available at the 
time of writing, which supports structured output. The function sends a system mes-
sage to guide the LLM, followed by the raw user-provided document text without any 
modifications. The response is then formatted according to the Contract data model 
and returned as a dictionary. 
To see this process in action, let’s now look at how we can apply this method using a 
real-world dataset. Since accessing proprietary contracts can be difficult due to confi-
dentiality, you will use a public dataset titled the Contract Understanding Atticus Data-
set (CUAD). 
6.1.3 CUAD dataset
While all companies have contracts and legal documents, these are typically not public 
due to the sensitive nature of the information they contain. For the purpose of this 
demonstration, we will use a single text document from the CUAD dataset (Hendrycks 
et al., 2021). CUAD is a specialized corpus created for training AI models to under-
stand and review legal contracts. 
The following listing shows an improved version. The contract is available in the 
accompanying GitHub repository of the book, eliminating the need to download the 
entire dataset. The code handles opening the file and reading its content.
Listing 6.9 Reading the contract text document
with open('../data/license_agreement.txt', 'r') as file:
    contents = file.read()   
Passing in system 
message as first 
message
The document is 
passed as a user 
message without 
any additional 
instructions.
The output format is defined using
the response_format parameters.
Reads the file

## Page 101

94 chapter 6 Constructing knowledge graphs with LLMs
You can now process the contract by executing the code shown in the following listing.
Listing 6.10 Extracting structured information from text
data = extract(contents)
print(data)
The results will look similar to the following listing.
Listing 6.11 Results of the extraction
{'contract_type': 'Licensing Agreement',
 'parties': [{'name': 'Mortgage Logic.com, Inc.',
   'location': {'address': 'Two Venture Plaza, 2 Venture',
    'city': 'Irvine',
    'state': 'California',
    'country': 'US'},
   'role': 'Client'},
  {'name': 'TrueLink, Inc.',
   'location': {'address': '3026 South Higuera',
    'city': 'San Luis Obispo',
    'state': 'California',
    'country': 'US'},
   'role': 'Provider'}],
 'effective_date': '1999-02-26',
 'term': "1 year, with automatic renewal for successive one-year periods 
unless terminated with 30 days' notice prior to the end of the term.",
 'contract_scope': 'TrueLink grants Mortgage Logic.com a nonexclusive license 
to use the Interface for origination, underwriting, processing, and 
funding of consumer finance receivables. TrueLink will provide hosting 
services, including storage, response time management, bandwidth, 
availability, access to usage statistics, backups, internet connection, 
and domain name assistance. TrueLink will also provide support services 
and transmit credit data as permitted under applicable agreements and 
laws.',
 'end_date': None,
 'total_amount': None,
 'governing_law': {'address': None,
  'city': None,
  'state': 'California',
  'country': 'US'}}
The extracted contract data is organized into structured fields, though not all attri-
butes are fully populated. For instance, some fields like end_date and total_amount 
are marked as None, indicating missing or unspecified information. Meanwhile, attri-
butes such as the contract_scope contain more detailed, descriptive text that out-
lines the operational details of the agreement, such as the services provided and 
responsibilities. The structure includes a clear breakdown of the parties involved, 
their roles, and locations. The contract also specifies its start date and renewal con-
ditions, but other financial or termination details remain undefined as they are miss-
ing in the contract.

## Page 102

95Constructing the graph
Exercise 6.1
Download the CUAD dataset and explore creating various contract data models based 
on different types of contracts. Once you’ve defined different models, you can test and 
refine them by analyzing how well they capture and categorize the key legal information 
across the contracts.
In this section, you successfully extracted structured data from a contract document 
using the CUAD dataset and the contract data model defined earlier. The LLM was 
guided to identify key contract details, and the results were formatted in a structured 
way, allowing you to organize important information such as contract type, parties, and 
terms. This process demonstrates how LLMs can efficiently transform unstructured 
legal documents into actionable data.
Now that you’ve seen how to extract structured information from legal contracts, the 
next section will focus on how to incorporate this data into a knowledge graph. 
6.2 Constructing the graph
As the final step in the chapter, you’ll import the extracted structured output into 
Neo4j. This follows the standard approach for importing structured data. First, you 
should design a suitable graph model that represents the relationships and entities in 
your data. Graph modeling is beyond the scope of this book, but you can use LLMs to 
assist in defining the graph schema or look at other learning material such as Neo4j 
Graph Academy. 
An example of a contract graph model is illustrated in figure 6.3, which you will be 
using in this step. The graph model represents a contract system with three main enti-
ties: Contract, Organization, and Location. The Contract node stores details such as its 
ID, type, effective date, term, total amount, governing law, and scope. 
Organizations are linked to contracts through the HAS_PARTY relationship, and 
each organization has a HAS_LOCATION relationship to a Location node, which cap-
tures the organization’s address, city, state, and country. Locations are represented 
as separate nodes to accommodate the possibility that a single organization may have 
multiple addresses. 
Now that you’ve defined the graph model, the next step is to begin the process of 
constructing the knowledge graph. This involves several key steps, each of which will 
be covered in the following subsections. First, you’ll define unique constraints and 
indexes to ensure data integrity and improve performance. After that, you’ll import 
the structured contract data into Neo4j using a Cypher statement. Once the data is 
loaded, you will visualize the graph to confirm that all entities and relationships are 
correctly represented. Finally, we’ll address important data refinement tasks, such as 
entity resolution, which ensures that different representations of the same real-world 
entity are merged correctly, and we’ll touch on how to handle both structured and 
unstructured data in the graph.

## Page 103

96 chapter 6 Constructing knowledge graphs with LLMs
Contract
Organization
Location
HAS_PARTY
HAS_LOCATION
id: String
contractType: String
eﬀectiveDate: Date
endDate: Date
totalAmount: Float
term: String
contractScope:String
governingLaw: String
name: String
role:String
  
6.2.1 Data import
Defining unique constraints and indexes wherever applicable is a best practice, as it 
not only ensures the integrity of the graph but also enhances query performance. The 
code in the following listing defines unique constraints for Contract, Organization, 
and Location nodes. 
Listing 6.12 Defining the unique constraints
neo4j_driver.execute_query(
    "CREATE CONSTRAINT IF NOT EXISTS FOR (c:Contract) REQUIRE c.id IS 
UNIQUE;"
)
neo4j_driver.execute_query(
    "CREATE CONSTRAINT IF NOT EXISTS FOR (o:Organization) REQUIRE o.name IS 
UNIQUE;"
)
neo4j_driver.execute_query(
    "CREATE CONSTRAINT IF NOT EXISTS FOR (l:Location) REQUIRE l.fullAddress 
IS UNIQUE;"
)
Next, you need to prepare an import Cypher statement that will take the dictionary 
output and load it into Neo4j, adhering to the graph schema outlined in figure 6.3. 
The import Cypher statement is shown in the following listing.
Figure 6.3 Contract graph model

## Page 104

97Constructing the graph
Listing 6.13 Defining the import Cypher statement
import_query = """WITH $data AS contract_data
MERGE (contract:Contract {id: randomUUID()})    
SET contract += {
  contract_type: contract_data.contract_type,
  effective_date: contract_data.effective_date,
  term: contract_data.term,
  contract_scope: contract_data.contract_scope,
  end_date: contract_data.end_date,
  total_amount: contract_data.total_amount,
  governing_law: contract_data.governing_law.state + ' ' +
                 contract_data.governing_law.country
}
WITH contract, contract_data
UNWIND contract_data.parties AS party       
MERGE (p:Organization {name: party.name})
MERGE (loc:Location {
  fullAddress: party.location.address + ' ' +
                party.location.city + ' ' +
                party.location.state + ' ' +
                party.location.country})
SET loc += {
  address: party.location.address,
  city: party.location.city,
  state: party.location.state,
  country: party.location.country
}
MERGE (p)-[:LOCATED_AT]->(loc)   
MERGE (p)-[r:HAS_PARTY]->(contract)   
SET r.role = party.role
"""
Explaining Cypher statements, such as the one in listing 6.13, is outside the scope of 
this book. However, if you need assistance, LLMs can help clarify the details and pro-
vide a deeper understanding of the Cypher statement. However, we want to highlight 
that the query in listing 6.13 is not idempotent due to the use of randomUUID() for the 
contract ID. As a result, running the query multiple times will create duplicate contract 
entries in the database, each with a unique ID.
Now that everything is prepared, you can execute the code in the following listing to 
import the contract into Neo4j.
Listing 6.14 Importing the contract data into Neo4j
neo4j_driver.execute_query(import_query, data=data)
Once the import is successful, you can open the Neo4j browser to explore the gener-
ated graph, which should closely resemble the visualization shown in figure 6.4.
Creates the Contract node 
using a random UUID as 
unique identifier
Creates the Party 
nodes and their 
locations
Links parties to 
their location
Links parties to 
the contract

## Page 105

98 chapter 6 Constructing knowledge graphs with LLMs
Figure 6.4 Contract graph data visualized
The visualization in figure 6.4 depicts a graph where a central “Licensing Agreement” 
(representing a contract) is linked to two organizations: “Mortgage Logic.com, Inc.” 
and “TrueLink, Inc.” via the relationship HAS_PARTY. Each organization is further con-
nected to a “US” node representing their location through the LOCATED_AT relationship. 
6.2.2 Entity resolution
You’ve successfully imported the graph, but your work isn’t done yet. In most cases, 
especially when dealing with natural language processing or LLM-driven data process-
ing, some level of data cleaning is necessary. One of the most crucial steps in this clean-
ing process is entity resolution. Entity resolution refers to the process of identifying 
and merging different representations of the same real-world entity within a dataset or 
knowledge graph. When working with large and diverse datasets, it’s common for the 
same entity to appear in multiple forms due to inconsistencies like spelling variations, 
different naming conventions, or even slight discrepancies in data formats, as shown 
in figure 6.5, where we see three nodes representing variations of the same entity. The 
three names are
¡	UTI Asset Management Company
¡	UTI Asset Management Company Limited
¡	UTI Asset Management Company Ltd

## Page 106

99Constructing the graph
    
Entity resolution in this context involves identifying that all these variations refer to 
the same real-world organization, despite minor differences in naming conventions 
(such as “Limited” vs. “Ltd”). The goal of entity resolution is to unify these disparate 
references into a single, coherent node within the graph. This not only improves data 
integrity but also enhances the graph’s ability to make more accurate inferences and 
relationships. Techniques used in entity resolution include string matching, cluster-
ing algorithms, and even machine learning methods that use the context surrounding 
each entity to detect and resolve duplicates.
It is important to note that entity resolution is highly use case and domain specific. A 
generic, one-size-fits-all solution rarely works because each domain has its own naming 
conventions, data schemas, and nuances in how entities are represented. For instance, 
the methods and thresholds that might work well for resolving organizations in a finan-
cial dataset could produce suboptimal results when dealing with biological entities in 
a healthcare setting. Consequently, one of the most effective strategies is to develop 
domain-specific ontologies or rules that reflect your particular data context. Addition-
ally, using subject matter experts to define matching criteria and using iterative feed-
back loops—where potential matches are verified or corrected—can greatly improve 
accuracy. By combining domain expertise with context-aware machine learning or 
clustering techniques, you can develop a more robust and flexible approach to entity 
resolution. This will ensure that you capture the subtle details that matter most in your 
unique data environment. 
6.2.3 Adding unstructured data to the graph
Knowledge graphs are increasingly used to store both structured and unstructured 
data, a scenario that has become even more common with the advent of LLMs. In 
this context, LLMs can be used to extract structured data from unstructured sources 
Figure 6.5 Potential duplicates

## Page 107

100 chapter 6 Constructing knowledge graphs with LLMs
like text documents. However, storing the original unstructured documents and the 
extracted structured data within the graph preserves the richness of the original data 
while enabling more precise querying and analysis of the extracted information. An 
expanded graph schema where structured and unstructured information is combined 
is presented in figure 6.6. 
Contract
Organization
Location
HAS_PARTY
HAS_LOCATION
id: String
contractType: String
eﬀectiveDate: Date
endDate: Date
totalAmount: Float
term: String
contractScope:String
governingLaw: String
name: String
role:String
Chunk
HAS_CHUNK
Unstructured and
chunked document text
Figure 6.6 Expanded graph model with added unstructured data
When incorporating unstructured data into a graph, it’s common to use a simple 
chunking strategy based on token count or word length to split text into manageable 
segments. While this naive approach works for general use cases, certain domains, 
such as legal contracts, benefit from more specialized chunking methods. For exam-
ple, splitting a contract by its clauses preserves its semantic structure and improves 
the quality of downstream analysis. This smarter approach allows the graph to capture 
more meaningful relationships, enabling richer insights and more accurate inferences.
This chapter has guided you through constructing knowledge graphs from unstruc-
tured data using LLMs. You explored the limitations of text embeddings in handling 
structured queries and learned how structured data extraction provides a solution. 
By defining data models, prompting LLMs for extraction, and importing the results 
into a graph database, you saw how to transform raw text into usable data for knowl-
edge graphs. Additionally, we covered key tasks like entity resolution and combining 
structured and unstructured data for richer insights. With this knowledge, you can now 
apply structured data extraction in practical scenarios.

## Page 108

101Summary
Summary
¡	Simply chunking documents for retrieval can result in inaccurate or mixed 
results, especially in domains like legal documents where document boundaries 
matter.
¡	Retrieval tasks like filtering, sorting, and aggregating require structured data, as 
text embeddings alone are not suited for such operations.
¡	LLMs are effective at extracting structured data from unstructured text, convert-
ing it into usable formats like tables or key–value pairs.
¡	Structured output features in LLMs allow developers to define schemas, ensur-
ing responses follow a specific format and reducing the need for postprocessing.
¡	Defining a clear data model with attributes such as contract type, parties, and 
dates is essential for guiding LLMs to extract relevant information accurately.
¡	Entity resolution in knowledge graphs is important for merging different repre-
sentations of the same entity, improving data consistency and accuracy.
¡	Combining structured and unstructured data in knowledge graphs preserves the 
richness of the source material while enabling more precise querying.

## Page 109

Once you’ve got a promising response, it’s time for a tougher test. Use test 
data, custom metrics, and DSPy’s evaluation tools to compare approaches and 
check whether improvements hold up across examples and repeated calls.

## Page 110

103
Evaluating  
DSPy programs
¡	This chapter covers
¡	An overview of DSPy’s evaluation tools
¡	Defining a custom evaluation metric
¡	Running manual evaluations
¡	Using the DSPy Evaluate class to accelerate 
evaluation
¡	Testing models for accuracy and consistency
As with any machine learning (ML) project, it’s important to evaluate a language 
model (LM)–based application before we put it into production, for two main 
reasons. The first relates to tuning the model, which is called optimization in DSPy. 
This has to do with selecting the LM and prompt that will produce the best possible 
results. The best results may be defined in terms of accuracy, consistency, cost, execu-
tion time, or some combination of these and other concerns.
A key part of optimizing an LM query is evaluating it. We may test many combina-
tions of LMs and prompts, and it can be tricky to determine which one truly works 
best. For example, with the airline intents classifier we’re currently looking at, many 
Chapter 4 from Building LLM Applications with 
DSPy by Serj Smorodinsky and Brett Kennedy

## Page 111

104 chapter 4 Evaluating DSPy programs
utterances need to be classified, but some prompts may work better for some utterances 
than for others. Determining which prompt works best overall is challenging, so it’s 
necessary to evaluate each prompt carefully by setting up an automatic testing frame-
work, testing each prompt with a reasonably large set of user messages, and automati-
cally identifying the strongest prompt.
The other reason to evaluate an application is to get a sense of how well it’s likely 
to perform in production. This information can be used to make a final decision 
about whether the model is likely to perform sufficiently well (that is, should it be 
released?) and to help gauge how much trust to put in the output it produces. Even 
very strong models have some error rate, and it can be important to quantify this. 
This is normally done once we have the final (optimized) model, but it’s also useful 
along the way, including after training the first (baseline) model, as we’ll be doing 
here. This sets up the evaluation framework we can use going forward when improv-
ing the prompts.
Figure 4.1 again shows the major steps associated with creating an LM-based classi-
fier, this time highlighting the middle section, baseline evaluation, which we cover in 
this chapter.
Baseline classiﬁer Baseline evaluation Optimization
2. Deﬁne
input/output
DSPy
signature
4. Predict
several
examples
with DSPy
predictors
1.
Prepare
dataset
and EDA
5. Prepare
a test set
using DSPy
examples
7.
Evaluate
baseline
module
6. Deﬁne
an
evaluation
metric
8. Add
prompt
techniques
9. Deﬁne
train set for
optimization
with DSPy
examples
3. Deﬁne
baseline
LM
10. Compile
DSPy
optimizers
11. Run
evaluation
and
compare
Figure 4.1 The middle stage of prompt programming: baseline evaluation
Evaluation is substantially more practical with DSPy (or another library that can assist 
with LM response evaluation) than without it. Without such tools, responses must be 
evaluated manually, and determining whether one prompt is preferable to another is 
difficult. To evaluate a given prompt (created manually or using a tool such as DSPy), 
you must test it many times. With the airline classifier, for example, we want to test how 
each prompt performs on a test set of many user messages. 
In addition, the output from LMs can be random. Many LMs provide parameters 
(for example, temperature, top_k, and top_p) that can control the randomness of the 
output, though many LMs don’t support this. In some cases, such as classification, it’s 
preferable to set the temperature to zero, which should result in the same response 
every time you call the same LM with the same prompt. But with other types of tasks, 
such as asking the LM to generate longer pieces of text, setting the temperature to zero 
can result in text that tends to be dry and uninteresting. In these cases, we can set the 
temperature higher, which tends to result in more readable output, but it also means

## Page 112

105Creating a dataset for evaluation
there will be some variability, and using the same prompt multiple times will produce 
different responses. 
Assuming we’re working with an LM and LM parameters where the output may be 
somewhat random, we’d ideally test each prompt with each user message several times 
to ensure the LM’s responses are consistent (that is, check that the results from the LM 
aren’t too different from one call to another with the same user message). This requires 
a lot of testing and becomes a massive job, as well as being tedious and error prone, if 
done manually. DSPy provides a good infrastructure to automate this process, leading 
to not only more accurate estimates of the quality of each prompt but also a more con-
sistent evaluation.
To set up a good evaluation process, we need two things: a good set of test data and 
a meaningful metric for evaluating each LM response. The evaluation metric is often 
the hardest thing to set up. If you’ve tried to manually compare responses from differ-
ent LMs or different prompts before, you know it can be difficult to determine which 
is best, especially when the LM returns long pieces of text. Some may be more concise, 
others clearer, and others more nuanced. But in the end, we need to define some way to 
say which is best, which often requires balancing these concerns. 
Once this is set up, though, you’ll be able to reliably determine which LM and 
prompting technique work best. With DSPy, this means determining which combina-
tion of LM, module (the general prompting technique), and optimizer works best. In 
this chapter, we set up this process and apply it to evaluating the baseline model.
4.1 Creating a dataset for evaluation
To properly evaluate an LM-based application, good test data is crucial. It’s important 
to ensure, as much as possible, that the test data has a distribution similar to the data 
in production or, at minimum, that it covers the same set of classes (user intents, in 
this example) as will be encountered in real-world usage. In addition, we need to be 
mindful of the size of the test set because tradeoffs are associated with it. The larger 
the test set, the more optimally we can tune the model and the more accurately we can 
estimate how well it will perform. But a larger test set also results in a slower and more 
expensive process. 
Larger test sets also require more data to be collected. What often makes this diffi-
cult is labeling the data. Although labeled data isn’t always necessary with DSPy, when it 
is (as with the airline intents classifier), labeling is generally the difficult part of collect-
ing good test data. For example, with the airline chatbot, there may be logs listing many 
real-world user messages, so collecting unlabeled data may be fairly easy. But labeling the 
data is necessary to evaluate a classification model, and if there were an easy way to do 
this, we wouldn’t need the classifier. Odds are, the data will need to be manually labeled 
or automatically labeled by an LM, with a person double-checking it. 
Compared with traditional machine learning, one thing that makes this easier is that 
far less data is normally needed. Usually only tens or hundreds of examples are needed, 
though more will be useful in more complex cases or when accuracy is critical.

## Page 113

106 chapter 4 Evaluating DSPy programs
The data used will likely be a mixture of real and synthetic data, with the synthetic 
data created by your team or by another LM. It’s best to use all three sources, as each 
can be limited in some ways. The real data available may not cover all the cases you 
can think of or expect to encounter, and synthetic data may not be realistic and may 
miss some cases. In addition, synthetic data created by a person and data created by 
an LM are likely to be somewhat different and can complement each other well; when 
combined, they can provide better test coverage. When starting a new project, you may 
face a cold-start problem, in that you don’t have any real data yet. In this case, relying 
entirely on synthetic data to start may be the best option.
In this example, we’ll assume the airline has a large collection of labeled real data 
and begin by using just that. We’ll simulate this data using the publicly available dataset, 
but we’re essentially pretending it is real, private data. Although using publicly available 
data to evaluate LM-based applications is possible, we must be cautious. The LM may 
have seen this data during training; if you’re able to find the data, there’s a good chance 
the teams training the LM could too. Therefore, the data may be easier for the LM than 
the data it will actually see in production, and your estimates of its skill may be overly 
optimistic.
It’s also common and helpful, once applications are put into production, to collect 
more samples of real-world data and use these samples to augment the test set. Cases 
that are unusual or in which the LM is currently failing can be particularly useful addi-
tions to the data and may make future rounds of optimization and evaluation more 
effective, or at least more thorough.
4.1.1 Using the Example class
DSPy provides a small set of tools to help you streamline the evaluation process. The 
first is a class called Example. This class wraps a single example from the set we use for 
evaluating our model. Listing 4.1 creates an instance of this class. This assumes listing 
3.4 has been executed and the unique_intents variable is filled with the list of possible 
intents.
Listing 4.1 Creating a DSPy Example object
import dspy
example_1 = dspy.Example({
   "message": "I would like to find a flight from charlotte to las vegas that
              "makes at most one stop in between", 
   "labels": unique_intents, 
   "intent_label": "Flight Booking Request"}).with_inputs("message", 
"labels")
This code creates an Example instance from a Python dictionary. Once created, the 
DSPy Example class behaves a lot like a Python dictionary: it’s used simply to hold infor-
mation. In addition to using a dictionary, we can create an Example object by specifying 
the fields, such as

## Page 114

107
Creating a dataset for evaluation
example_1 = dspy.Example(
   message = "I would like to find a flight from charlotte to las vegas that
              “makes at most one stop inbetween", 
   labels = unique_intents, 
   intent_label = "Flight Booking Request").with_inputs("message", "labels")
During evaluation, each Example is used to execute the DSPy program being tested, 
prompting an LM call and capturing its response. Therefore, each Example must pro-
vide all the necessary information required for execution—specifically, all the input 
fields defined in the signature (in this case, "message" and "labels").
In addition, each response from the LM is evaluated, which means the Examples 
must also contain the output fields necessary to evaluate the response. Here, we need 
to know the true intent label for each Example to evaluate the response, so the intent_
label field must be included in the Examples, as shown here.
When the signature includes output fields that are not used to evaluate the response, 
these may be included in the Examples, but they aren’t required. For instance, if we 
asked for a confidence score or the reasoning for the intent prediction (as well as the 
intent prediction itself) but we didn’t use these in scoring the result, we wouldn’t need 
to include these fields in the Examples.
One thing you’ll notice with the Examples is that they include a with_inputs() 
method. This is used to indicate which fields are used in any calls to the LMs. Generally, 
this is simply a list of the input fields. 
When creating a test set, we create a list of instances of the Example class, as shown in 
the following listing.
Listing 4.2 Creating a test set as a list of Example objects
import dspy
test_examples = [
  dspy.Example({
   "message": "I would like to find a flight from charlotte to las vegas that
              "makes at most one stop in between", 
   "labels": unique_intents, 
   "intent_label": "Flight Booking Request"}).with_inputs("message",
       "labels"),
  dspy.Example({
   "message": "What time does my flight to charlotte arrive?", 
   "labels": unique_intents, 
   "intent_label": "Time Inquiry"}).with_inputs("message", "labels")
]
This list has just two examples. A real-world case would have many more, but the idea is 
the same. Creating a test set this way requires a bit of work, so it’s easier to first define 
the test cases in a simpler structure and then convert them to a list of Examples, as in 
listing 4.3. This method keeps just the necessary data in a list of tuples, which are fairly 
easy to work with, and then converts the tuples to a list of Example objects using a list

## Page 115

108 chapter 4 Evaluating DSPy programs
comprehension. In this case, we don’t need to store the set of possible labels in each 
tuple, because it is constant. We do include these labels in the Example objects, though, 
because we’ve defined our classifier in a general way: it’s not coded specifically for 
any one classification problem and so doesn’t assume a specific list of possible labels, 
instead taking this list as input with each call to the DSPy program. 
Listing 4.3 Creating a test set from another list
test_set_simple = [  
   ("I would like to find a flight from charlotte to las vegas that 
     "makes at most one stop in between",
    "Flight Booking Request"),
   ("What time does my flight to charlotte arrive", 
    "Time Inquiry")
]
test_examples = [  
   dspy.Example({
      "message": x[0], 
      "labels": unique_intents, 
      "intent_label": x[1]}).with_inputs("message", "labels") 
   for x in test_set_simple
]
Our test data for the airline classifier is in a pandas dataframe collected from the ATIS 
dataset on Hugging Face. This dataset has already been split by Hugging Face into 
train and test sets; for this chapter, we use the test set, which has 876 rows after remov-
ing rows with multiple intents. Listing 4.4 shows code that converts a pandas dataframe 
into a list of Example objects. This assumes we’ve executed listing 3.3 and ATIS_INTENT_
MAPPING is defined. We’ll also use the method defined here, create_examples_from_
set(), throughout the chapter. 
Listing 4.4 Creating a test set from the ATIS pandas dataframe
import dspy
import pandas as pd
from datasets import load_dataset
def create_examples_from_set(set_name, n=-1):
   ds = load_dataset("tuetschek/atis")
   ds.set_format(type='pandas')
   df = ds[set_name][:]  
   df['intent'] = df['intent'].map(ATIS_INTENT_MAPPING)
   df = df.dropna(subset='intent')
   unique_intents = df['intent'].unique()
   if n > 0:
      df = df.sample(n=n, random_state=42)  
   examples = []
   for index in df.index:  
Defines a list of tuples with
the fields necessary for
executing and evaluating
the DSPy program
 Creates an array of Example 
objects from the list of tuples
Creates a pandas dataframe 
with the test data
 Samples the specified 
number of rows
Loops through the rows of the test data 
and places each in the examples array

## Page 116

109
Creating a dataset for evaluation
       row = df.loc[index]
       examples.append(
           dspy.Example(message=row['text'],
                        labels=unique_intents,
         intent_label=row['intent']).with_inputs('message', 'labels')
       )
   return examples
test_set = create_examples_from_set('test', 100)
4.1.2 Dividing the data into train and test sets
Although this distinction is not necessary for the tasks in this chapter, note that when 
working with LM applications like this, we normally use at least three sets of data: the 
training data, the validation data (also referred to as the evaluation set), and the test data. 
The training data is used to provide demonstrations within the prompt, which help 
train the LM to follow the prompt instructions; the validation data is used for optimi-
zation; and the test set is used to estimate the model’s skill. Each of these, in DSPy, is in 
the form of a Python list of Example objects.
In this example, we use four sets: training, validation, development, and testing. This 
isn’t as common as using three sets, but it works well when there is sufficient data. The 
terms are sometimes used in different ways, and validation and development are often 
used to mean the same thing. For this example, though, we’ll treat them differently: 
the optimizers will use the validation set to help tune the prompts, and we’ll use the 
development set to determine whether the application’s performance is improving as 
we proceed. We could also use the validation set or the test set for this purpose, but it’s 
preferable to keep these separate as much as possible. 
To use DSPy to optimize a module, we generally use a training set and a validation 
set. The training set is used to provide demonstrations included in the prompt (with 
DSPy, the optimization process usually determines which training examples are best 
to include in the prompts), and the validation set is used by the optimizer to evaluate 
which prompt (of the prompts it generates) works best. If we also want to test multi-
ple LMs, modules, and optimizers, it’s preferable to use a specific development set to 
ensure that we haven’t overfit to the validation set and that the prompts generalize well 
to new data. So using two different sets for optimization and for evaluating the optimi-
zation process is preferable if possible. 
Ideally, we use the test set only once, at the very end of the process, to get an unbiased 
estimate of how strong the model is. For this reason, it’s often called a hold-out test set. If 
we used it more often, we would tend to overfit to this test set and could no longer use 
it to reliably estimate the skill of the program. Consequently, we’ll use the development 
set to evaluate the baseline module and each iteration of the module. For the final ver-
sion, though, we’ll also use the test set. This gives us the most accurate estimate of how 
well the DSPy program will do on future data.
As we run the application in production and find additional real-world cases that we 
want to use, we can add these to training, validation, development, or test sets. We may

## Page 117

110 chapter 4 Evaluating DSPy programs
want to add the rarer but more challenging cases to the training or validation sets, while 
leaving the development and test sets with typical data (including some difficult cases 
but generally reflecting real-world distributions to provide a realistic estimate of quality 
on production data). Normally, though, we simply split the available data randomly 
into all the sets we’re using.
Splitting data into separate sets is a place where prompt programming builds on the 
experience we’ve developed over decades of training traditional machine learning (ML) 
models. In that setting, when training a classifier (for example, a neural network or ran-
dom forest), we would also typically divide the available data into train, validation, and test 
sets. Again, using more sets is possible (for example, a separate set may be used for calibra-
tion or other postprocessing), but using three sets in this way is the most common practice.
In traditional ML, the training data is used a bit differently—it’s what’s used to actu-
ally create the model—but the idea is similar. The validation set is used for the tuning 
process, as it is with LM-based applications. In traditional ML, we train many models on 
the train set (or some sample of that set). Each will be different in some way (for exam-
ple, using different features, different model hyperparameters, different preprocess-
ing, and so on). We select the best-performing model, as determined by performance 
on the validation set. The test set is also used in the same way as with LM-based applica-
tions: as a final, one-time test before putting the model in production or, if necessary, 
determining that the model isn’t strong enough for production.
Ideally, though, with LM-based applications, we’d use cross-validation. In this 
approach, we use a single dataset for both training and validation, splitting it into sep-
arate training and validation sets multiple times. This provides more reliable estimates 
of the model’s skill, because single train-validation-test splits can be sensitive to the ran-
dom choices of which examples go in which sets. In other words, some examples may 
be more challenging for the model and, if left out of the training set but included in the 
test set, may suggest lower model performance than if the reverse occurred. Cross-vali-
dation is more effective than a single train-validation-test split, but it’s also more expen-
sive. This is much more common with traditional machine learning because it doesn’t 
have the costs associated with LM calls. 
DSPy tends to assume train-validation-test splits. For example, it provides a number 
of sample datasets (like scikit-learn and other libraries often do), such as the HotpotQA 
dataset. To collect the data from DSPy, you specify the sizes of the training, develop-
ment, and test sets (normally using the same data for validation and development). In 
this book, we also use single splits of the data, usually into three or four sets, but we can 
also make use of the lessons from traditional machine learning and take advantage of 
the greater power of cross-validation where warranted. 
4.1.3 The sizes of the sets
When working with LM-based applications, we tend to use relatively few examples in 
the prompts, often only about 5 or 10. The training set, though, will usually be larger 
than this, as DSPy often works to select the most effective subset of the training data to

## Page 118

111
Creating a dataset for evaluation
use as the few-shot examples in the prompts during optimization. So, to find a good set 
of, say, 5 few-shot examples, we may start with 30, 40, or more.
In prompt engineering, there’s also an approach to prompting called many-shot, 
which can pass hundreds of examples to an LM. Although this can be effective for some 
tasks with some LMs, it’s more expensive (because each prompt contains many more 
tokens) and can sometimes confuse the LM as much as guide it. DSPy supports passing 
any number of demonstrations in prompts, so many-shot prompting is possible, but 
using far fewer demonstrations normally works well enough.
So, when working with LMs, we usually split our data into training, validation, and 
test sets (assuming we use three sets). This split is different from traditional machine 
learning, where we may use a 65-20-15 split (about 65% of the available data for train-
ing, 20% for validation, and 15% for testing). The ratios vary, but usually the bulk of the 
data is used for training. With LM-based applications, we may use 15-70-15 or 20-30-50, 
meaning only a small fraction is used for training. So, although we generally use far 
fewer examples for validation and testing with LM-based applications than with tradi-
tional machine learning (we may use only dozens or hundreds of examples), the pro-
portions are much larger.
With DSPy, it’s not always necessary to explicitly separate the training and validation 
data. Most optimizers will accept just a training set and, if no validation set is provided, 
will automatically split it into training and validation sets. The MIPRO optimizer, for 
example, uses a 20/80 split for this. In general, DSPy recommends using about 30 to 
300 examples for each of training and validation, with the bulk of these reserved for 
validation.
4.1.4 Splitting the ATIS data
In listing 4.5, we divide the data into training, validation, development, and test sets. 
This assumes listing 4.4 has been executed, and the create_examples_from_set() 
method has been defined.
Listing 4.5 Dividing the ATIS data into sets
import numpy as np
train_val_set = create_examples_from_set('train', n=100) 
np.random.shuffle(train_val_set) 
train_set = train_val_set[:20]
val_set = train_val_set[20:]
dev_test_set = create_examples_from_set('test', n=100)  
np.random.shuffle(dev_test_set)
dev_set = dev_test_set [:50]
test_set = dev_test_set[50:]
Here, we use the training set collected from Hugging Face, which we divide into train-
ing and validation sets. We use 20 rows for the training set and 80 for validation. We 
Uses the training set 
from Hugging Face 
for our train and 
validation sets
Uses numpy’s shuffle method to ensure the 
sets are randomly ordered before splitting
Uses the test set from 
Hugging Face for our 
development and test sets

## Page 119

112 chapter 4 Evaluating DSPy programs
also use the test set collected from Hugging Face and divide it into our development 
and test sets, using 50 rows for each. Normally, we would use more of the available data 
(this uses only 200 rows in total), but we’ll use these smaller sets for most of the evalua-
tions here to keep costs and the time required down.
4.1.5 Using DSPy to generate examples
A problem we often face when working with LM-based applications is a lack of real-
world data. We may also not be confident that the data we have at present covers the 
range of cases we’ll realistically encounter in production. In these cases, it’s useful to 
generate synthetic data. We’ll look at two approaches for generating data. The first is 
to ask an LM to generate realistic examples based on the labels.
Listing 4.6 Generating synthetic data
import dspy
from typing import List
class CreateSynthSignature(dspy.Signature):
   """
   Generate a list of 5 queries. Ensure all 5 are distinct from each other.
   """
   intent: str                  = dspy.InputField()
   example_questions: List[str] = dspy.OutputField()
lm = dspy.LM(model='gpt-4o-mini', cache=False, temperature=1.5)
dspy.configure(lm=lm)
generator = dspy.Predict(CreateSynthSignature)
synthetic_examples = []
for intent in unique_intents:   
    prediction = generator(intent=intent)
    for example in prediction.example_questions:
        synthetic_examples.append(
            dspy.Example(message=example, 
                         labels=unique_intents,
                         intent_label=intent                     
                         ).with_inputs('message', 'labels')
        )
This loops through each of the possible intents and generates five examples of each. 
Be sure to check these examples (or at least spot-check them) before using them to 
create or evaluate a classifier, as they may not all be usable. In this case, we create only a 
moderate number of examples, so it’s quite doable. Here, we used the Predict module 
to generate the examples, but an optimized DSPy program may be able to do better. 
For a real application, it may be worthwhile to optimize this DSPy program using the 
same methods for optimizing any DSPy program.
This generates all five synthetic questions for each intent in one LM call. You can 
generate these five questions one at a time, but generating them in one call is more

## Page 120

113
Evaluating a module with a test set
efficient and more reliable for ensuring that the five questions are distinct from each 
other. Ideally, though, the code should check for duplicates and re-execute until it has 
created the specified number of distinct synthetic utterances.
Once we have a certain amount of realistic data available (that’s confirmed to be 
well labeled), another approach is to ask an LM to create multiple variations of each, 
as shown in the next listing. The data we start with may be from the actual application, 
from a public dataset, created by hand, or created by an LM. 
Listing 4.7 Generating synthetic data
import dspy
lm = dspy.LM(model='gpt-4o-mini', cache=False, temperature=1.5)
dspy.configure(lm=lm)
generator = dspy.Predict("user_message -> alternative_wording")
synthetic_examples = []
for original_example in test_set:   
  for _ in range(2):    
    prediction = generator(user_message=original_example.message)
    synthetic_examples.append(
        dspy.Example(message=prediction.alternative_wording, 
                     labels=unique_intents,
                     intent_label=original_example.intent_label  
                     ).with_inputs('message', 'labels')
    )
This code loops through each example in the test set and creates two new variations of 
each. For each new example, we use the same intent_label as the original example.
4.2 Evaluating a module with a test set
Now that we have our test set, we can use it to evaluate the current program in a two-
step process. The first step is specifying how individual LM responses are evaluated—
that is, how strong the LM responses are for the Examples they’re answering. With the 
airline intent classifier, specifically, we need to determine how to evaluate each of the 
intent predictions made by the LM.
The second step is determining how we assign an overall score to the program based 
on the full set of evaluated Examples. Currently, we’re using the development set, but 
during optimization, we’ll use the validation set and, during the final evaluation, the 
test set. In each case, we’ll determine an overall score relative to that set. 
4.2.1 Defining an evaluation metric
The first concern, defining a good evaluation metric for each individual response, is 
typically the most difficult step when working with DSPy (or any system where we want 
to carefully evaluate each prompt considered). DSPy provides only a handful of built-in 
metrics. Normally, we would define our own metric by providing a Python function

## Page 121

114 chapter 4 Evaluating DSPy programs
that takes as inputs both an Example and the LM’s response for that Example, then out-
puts a score indicating how strong that LM response is for that Example.
In this case, we have a classification problem, so the evaluation is straightforward: 
each response from the LM is either correct or incorrect. Given, for instance, the 
Example in listing 4.1, a response of 'Flight Booking Request' from the LM is consid-
ered correct, and anything else is considered incorrect. So the evaluation metrics for 
classification problems can usually return a Boolean indicating whether the response 
is correct.
We could, though, take a more nuanced approach to evaluating responses and 
assign a floating-point number to each one. For example, when two intents are very 
similar (and handled by the same processes in any case), such as 'Airport Location 
Inquiry' and 'Airport Distance Inquiry', we may penalize the response less for con-
flating them than we would with two labels that are very different (e.g., 'Aircraft Type 
Inquiry' and 'Flight Number Inquiry'). In the first case, we may give the response a 
score of 0.5 (considering it partially correct), while in the second case, we may give 
it a score of 0.0. We could also perform some fuzzy matching on the responses and 
penalize responses less when they are essentially correct but differ in spelling or capi-
talization, for example, when returning 'Airport Distance' instead of 'Airport Dis-
tance Inquiry'. Keep in mind that when a numeric score is returned, DSPy assumes 
that higher scores are better.
In our example, the signature specifies that the output should be only a class 
prediction. But if we wanted the LM to also return a confidence score along with 
each prediction (say, on a scale from 0.0 to 100.0), we could consider the confi-
dence scores when calculating the overall scores. When the prediction is correct, 
we could score higher for high confidence than for low confidence; when the pre-
diction is incorrect, we could penalize low confidence less than high confidence. 
If you’re familiar with traditional machine learning, this is the same idea behind 
evaluation metrics such as brier score and log loss. With this approach, the confi-
dence wouldn’t need to be passed in the Example, as we could calculate a suitable 
score given just the true label, the predicted label, and the predicted confidence. 
The answer is still either correct or incorrect; we just adjust the score based on the 
LM’s confidence.
A confidence could be passed in the Example when there’s some ground truth for 
what the confidence should be. For example, if a test utterance is 'Are there flights 
regularly to Montreal?', we may decide that the best matching intent is 'Flight Quan-
tity Inquiry', but because it’s not completely clear, the LM should ideally have a con-
fidence of about 80%. In that case, we can include this in the calculation of the scores 
and consider how close the predicted confidences are to the ideal confidences.
Having discussed some slightly more complicated ways to calculate the score, we can 
still say that with classification problems, even with some nuance to the scoring, defin-
ing the metric is straightforward: there’s a single, well-defined ground truth we should

## Page 122

115
Evaluating a module with a test set
get for each utterance that’s classified. With other task types, the metric can be much 
more difficult to define. For example, with examples such as summarization and style 
transfer, evaluating the strength of a response can be difficult. In these cases, there’s no 
single ground truth to compare against, but we need to evaluate the responses in some 
way. For this problem, we simply return True or False for each LM response, indicating 
whether it’s exactly the ground truth answer.
4.2.2 Defining a metric for the baseline model
DSPy specifies a simple format for defining your metric function. The logic within the 
function may be simple or more involved, but the function’s format is straightforward. 
The function we use for the airline chatbot, validate_answer(), is shown in listing 4.8. 
You may give the function any name you like. We’ve added parameter type hints for the 
validate_answer() function to reduce any ambiguity about the function’s parameters.
Listing 4.8 Custom evaluation function
def validate_answer(example: dspy.Example, prediction: dspy.Prediction, 
trace=None):
   return example.intent_label == prediction.intent_label
Metric functions must take three parameters:
¡	The example —This is an instance of the Example class. The metric function (vali-
date_answer() in listing 4.8) will be called once for each example in the test set.
¡	The LM response —This is an object of type Prediction. It contains the fields speci-
fied as output fields in the signature.
¡	A trace —This must be set to None by default. Traces are essentially a history of 
the calls to the LM (with different candidate prompts) and the LM’s responses, 
which can be used for optimization. During evaluation, this parameter will be set 
to None, so we can disregard it for now.
In listing 4.8, we know the Example classes contain the correct answer (often called gold 
values in LM applications), so we can simply check whether there is an exact match. 
We can also allow for a bit more flexibility by defining a metric function, as shown in 
the following listing.
Listing 4.9 A slightly more flexible evaluation function
def validate_answer_less_strict(example, prediction, trace=None):
   return example.intent_label.lower() == prediction.intent_label.strip().
lower()
This allows the response to contain some extra whitespace and possibly use incorrect 
case. In this case, though, we’ll ask for exact responses from the LM, so we’ll use the 
metric function in listing 4.8.

## Page 123

116 chapter 4 Evaluating DSPy programs
4.2.3 Calculating a final evaluation for the module
Once we’ve defined a metric to evaluate each example in the test set (and return a 
score for it), we need to calculate an overall score. The per-example scores may be 
Boolean (as we use for the airline chat model), integer, or floating-point values. How 
we combine these into a final score generally differs depending on whether they are 
numeric or Boolean.
If the per-example scores are numeric, the simplest approach is to take the mean 
average. For example, if there are 10 examples in the test set and the metric gives each 
response a score between 0.0 and 10.0, they may have scores such as [8.3, 9.0, 9.1, 4.2, 
0.4, 2.3, 8.5, 7.4, 3.6, 2.2]. Here the average is 5.5, which may be a good estimate of the 
skill of the module. We can also take the median score. On the other hand, we can 
calculate the final score in more nuanced ways if this is more appropriate for our appli-
cation. Consider two programs we can create in DSPy. One may have test scores such as
[6.5, 7.2, 5.9, 6.0, 6.5, 7.0, 7.0, 6.8, 5.9, 6.0]
The other may have scores such as
[3.5, 8.8, 2.9, 9.0, 3.9, 9.9, 9.8, 9.9, 1.0, 9.7]
The second performs better on average than the first, but it also often scores poorly; 
it can occasionally return weak responses (the test received scores as low as 1.0 and 
2.9). It may be more appropriate to use the second model when stronger average 
performance is preferred or the first if avoiding particularly poor responses is more 
important.
If avoiding bad responses is more important, we could use the minimum score to 
compare the sets of scores, taking the model with the largest minimum. Here, that 
would select the first model, with a minimum test score of 5.9, rather than the sec-
ond, with a minimum score of 1.0. Although this approach helps us avoid very poor 
responses, using the minimum isn’t generally a robust metric, because it relies on a 
single score from each program tested. Using a low percentile, such as the fifth percen-
tile, of the scores is similar to using the minimum, but it’s more robust to the occasional 
outlier or to very difficult examples that none of the modules get correct in any case 
(where this occurs, all programs likely have the same minimum score, or nearly). We 
could also use the harmonic average of the individual scores, which weights low values 
more heavily.
Here, though, we have a set of Boolean scores from the metric function. For this 
example, we’ll simply take the average, which calculates the proportion that is scored 
correctly. Since there is a specific ground truth class and a specific predicted class for 
each example, it’s also possible to use standard metrics for classification, such as the F1 
score, kappa score, Matthews correlation coefficient, or similar metrics. Many of these 
are provided in scikit-learn and explained there, though it can be difficult to determine 
which is the most appropriate for any given task. We’ll look at using the F1 score in a 
later section. But using the average is straightforward and appropriate in many cases. In

## Page 124

117
Evaluating a module with a test set
this case, if we pass 100 examples, and 90 come back with correct answers, we know the 
model is about 90% accurate. Still, there is class imbalance in this data (some classes are 
much more common than others), so this metric can be misleading as well. We’ll use it 
here for simplicity, but you’ll need to determine the most appropriate metric for your 
applications.
4.2.4 Evaluation for tuning versus final evaluation
Another important lesson we can take from traditional machine learning is that while 
we need a single metric for optimization (optimization is an automated process, and 
the system needs a clear, numeric evaluation of each candidate prompt to determine 
which works best), we may want to use multiple metrics for the final evaluation. There’s 
a phenomenon, not just in data science but generally, known as Goodhart’s law, which 
states “When a measure becomes a target, it ceases to be a good measure.” The idea is 
that any given metric may not tell the full story, and some things may appear to work 
well when measured a certain way, but they may have other problems that aren’t being 
captured. As we optimize for the metrics we’re using, we may neglect other consider-
ations, possibly to the point where the original metric is no longer useful; optimizing 
for one thing can cause a model to perform worse in other regards.
With LM-based applications, some prompts may result in responses that are more 
accurate, others that are more concise, others that are more cost effective, and so on. 
If our metric considers only accuracy, for example, we may end up with very slow and 
expensive prompts. We need to balance all of these concerns, and we hope to do that well 
with the metric used for optimization. But it’s good to measure the final program along 
each of these dimensions so that we have a clear understanding of how it performs before 
going into production. For the airline classifier example, we use just one metric for our 
evaluation of the baseline model, but this is something to keep in mind when evaluating 
LM-based applications: we often want to evaluate the modules in many aspects. This is 
particularly true of the final (fully optimized) module, as we need to determine whether 
it’s safe for production. Using multiple metrics is easy enough: we just define the metrics 
in the same way as in listing 4.8 and evaluate the test set using each of these metrics.
As more data is collected in production and reviewed, we may update not just our 
data but also our metrics. This is often an iterative process, as we discover more consid-
erations that the metric should include. The LM may occasionally return a response 
that is overly long, repetitive, unfriendly, or otherwise not preferred, but that behavior 
isn’t captured in our metrics. We can enhance the metrics over time, whenever the pro-
gram is next optimized, to improve the program in these dimensions as well. 
4.2.5 Testing the metric function
Because the evaluation metric is a regular Python function, we can call it directly, 
which allows us to create unit tests to ensure it works properly. For this, we should test it 
with a reasonably large and diverse set of test utterances and responses. We should also 
maintain the set of unit tests over time so that the metric functions can be retested as

## Page 125

118 chapter 4 Evaluating DSPy programs
necessary. To collect the data for the unit tests, we can use the same data as in the train, 
validation, development, or test sets, because we won’t be optimizing or evaluating a 
module here, just testing that the metric function returns an appropriate score for 
pairs of examples and predictions.
In this example, the metric function is very simple, though it’s still possible to intro-
duce a typo or similar mistake, so testing remains important. With more complex metric 
functions, it’s more difficult to determine whether they work properly. But the optimi-
zation of the modules and the final evaluation are only as good as the metrics we use, so 
it’s very important that we ensure these work well.
In listing 4.10, we create a single instance of an Example and a single instance of a Pre-
diction, pass these to the metric function, and check that it returns the result we expect. 
Normally, Prediction objects are returned by a call to a DSPy program, but because we’re 
focused only on testing the metric function, we manually create a Prediction object. 
Listing 4.10 Testing the metric function with a correct label
import dspy
from dspy import Prediction
def validate_answer(example: dspy.Example, prediction: dspy.Prediction, 
trace=None):
   return example.intent_label == prediction.intent_label
booking_flight_example = dspy.Example(
    message="I want to book a flight", 
    labels=unique_intents, 
    intent_label='Flight Booking Request').with_inputs("message", "labels")
booking_flight_prediction = Prediction(intent_label='Flight Booking Request')
print(validate_answer(booking_flight_example, booking_flight_prediction))
This outputs True, as we expected, since the intent_labels match, so the metric function 
is working properly so far. We should also test with at least one negative example. In the 
following listing, we test where the Example and Prediction don’t match. The example 
has 'Flight Booking Request' and the Prediction, 'Airport Distance Inquiry'.
Listing 4.11 Testing the metric function with an incorrect label
import dspy
from dspy import Prediction
booking_flight_example = dspy.Example(
    message="I want to book a flight",
    labels=unique_intents,
    intent_label='Flight Booking Request').with_inputs("message", "labels")
booking_flight_prediction = Prediction(intent_label='Airport Distance Inquiry')
print(validate_answer(booking_flight_example, booking_flight_prediction))

## Page 126

119
Evaluating the DSPy baseline model
This returns False, as expected. Because the metric function is simple, we used only 
two examples for testing. In other cases, we would likely take a substantial subset of the 
available data and use it to test whether the metric function works well. For each ele-
ment in the data, it’s good to test multiple different predictions that could be returned 
and check that each is scored well. This isn’t necessary here, but when evaluating, for 
example, a summarization or style transfer task, an LM could return any number of 
responses for a given example, so it’s good to test a range of weak, moderate, and 
strong responses for each.
4.3 Evaluating the DSPy baseline model
In general, a DSPy program is defined by the LM, signature, module, and optimiza-
tion. But because we haven’t yet performed optimization, our program is defined only 
by the LM, signature, and module. This is the program we now want to evaluate. DSPy 
allows us to evaluate programs either manually or by using the DSPy framework. We 
look at both methods, starting with a manual approach. 
4.3.1 Using custom Python code for evaluation
Listing 4.12 demonstrates a manual approach to evaluating a model: we loop through 
each example in the set, get a prediction for the example, and call the metric function, 
validate_answer(). We keep an array containing the per-example scores and, in the 
end, aggregate these into a final score, which is simply their average. This assumes list-
ing 4.5 has been executed and that we have a defined dev_set (the development set). 
This example uses the Predict module which, along with the LM gpt-4o-mini and the 
signature IntentSignature, is the baseline we’re now evaluating. The following listing 
assumes IntentSignature has been defined (see listing 3.5). 
Listing 4.12 Evaluating the baseline without DSPy Evaluate
import time
import dspy
from tqdm import tqdm
lm = dspy.LM("openai/gpt-4o-mini", cache=False)  
dspy.configure(lm=lm)
classifier = dspy.Predict(IntentSignature)  
scores = []
start_time = time.time()
for example in tqdm(dev_set): 
   prediction = classifier(**example.inputs())
   score = validate_answer(example, prediction)
   scores.append(score)  
end_time = time.time()
average_score = sum(scores) / len(scores) 
print(f"average score: {average_score}, total time: {end_time-start_time} 
seconds")
Sets caching 
to False
Initializes 
the classifier
Loops through 
each example
Saves the score for 
the current example Calculates the 
average score

## Page 127

120 chapter 4 Evaluating DSPy programs
This also shows a convenient way to work with Example objects, using the **example.
inputs() notation, which unpacks the fields specified in the with_inputs() method. In 
this case, the two fields message and labels are passed as parameters to the classifier, so 
this is equivalent to calling
prediction = classifier(message=example['message'], 
                        labels=example['labels'])
Listing 4.12 outputs the following:
average score: 0.83, total time: 49.82847094535828 seconds
Note that we set cache=False when creating the LM object. This setting prevents the 
LM from returning cached responses if given a query it has seen before. Caching is 
generally helpful, but it can throw off evaluations for consistency (covered later) and 
skew execution times.
Your times may vary, but we found this tends to take about 40 to 80 seconds on Goo-
gle Colab when running with only 50 examples in the development set. If we used the 
full ATIS test set with more than 800 rows, this would take over 10 minutes. Note that 
we used only 50 examples to reduce time and costs in the example. For an accurate esti-
mate of the skill of this program, we’d likely use several hundred examples. Using only 
50 examples, the results do vary significantly based on the data splits. 
This approach works, but it’s inefficient compared to using DSPy’s framework for 
evaluation. Listing 4.12 tests each example sequentially, though the test examples are 
completely independent and can be evaluated in parallel. You could add code to paral-
lelize this yourself, for example, using Python’s threading or multiprocessing libraries, 
but that’s extra work that duplicates something DSPy provides for free. We look at this 
next.
4.3.2 Using DSPy Evaluate
Because DSPy’s evaluation framework is multithreaded, it can make better use of the 
available hardware. In addition, much of the time will be spent waiting for the LM to 
respond to prompts, which is best done in parallel as much as possible. Parallelization 
is particularly effective when working with LMs. 
The evaluation framework used by DSPy is one example of how DSPy takes inspira-
tion from PyTorch and its approach to training neural networks. Although it’s relatively 
easy to set up your own code for evaluation along the lines of listing 4.12, it’s easier and 
usually cleaner (as it is with PyTorch) to use the provided framework. This saves devel-
opment time and helps ensure that both our evaluation code and our decisions based 
on the results are more consistent from one model evaluation to another.
Listing 4.13 performs the same evaluation but uses DSPy’s infrastructure. It uses the 
Evaluate class, which, like Example, was listed as one of DSPy’s key concepts. We define a 
function called evaluate_baseline(), which does all the work. This function includes a 
parameter for the number of threads, which allows for adjustment.

## Page 128

121
Evaluating the DSPy baseline model
Listing 4.13 Evaluating the baseline with DSPy Evaluate
import dspy
import time
import os
os.environ['OPENAI_API_KEY'] = OPENAI_API_KEY  
def evaluate_baseline(model="openai/gpt-4o-mini", num_threads=10):
    lm = dspy.LM(model, cache=False)
    dspy.configure(lm=lm)
    classifier = dspy.Predict(IntentSignature)  
    evaluator = dspy.Evaluate(devset=dev_set,  
                             num_threads=num_threads, 
                             display_progress=True, 
                             display_table=5, 
                             provide_traceback=True,
                             max_errors=100000)
    start_time = time.time()
    results = evaluator(classifier, metric=validate_answer) 
    end_time = time.time()
    print(f"total time: {end_time - start_time}")
    return results.score
overall_score = evaluate_baseline(num_threads=10)
In general in this book, we’ve assumed that the API key is set in an environment vari-
able, but when you use DSPy’s evaluation framework, this isn’t just convenient; it’s nec-
essary, so we’ve included a line in the code here to set this explicitly. You’d often do this 
using dotenv, but what’s important is that the environment variable is set securely one 
way or another. As you work with DSPy, you may see other places where setting API keys 
in environment variables is necessary. As a result, it’s a good practice to set this at the 
beginning of your code.
Here we specify the LM and create a DSPy program. We then create an evaluator of 
type Evaluate. For this, we specify the development set (the parameter is called devset 
because evaluators are often used on the development set, though they may also be 
used on the final test set), the number of threads, and some parameters related to the 
information displayed during evaluation. The ability to set these parameters is also a 
nice advantage of using Evaluate over explicitly evaluating each test example, as in list-
ing 4.12.
Using either approach should return roughly the same results; the call to Evaluate() 
simply replaces the for loop from listing 4.12. Also notice that when using Evaluate, we 
don’t call the program because DSPy handles this automatically. We also don’t need to 
calculate the final score of the evaluation. This score is the average of the evaluation 
scores for each individual example, and the Evaluate method provides it automatically.
The display_table parameter controls whether a table is displayed after execution. 
An example is shown in figure 4.2.
Specifies the API key in 
an environment variable
Creates the program 
that will be evaluated
Creates the 
evaluator
Executes the 
evaluator

## Page 129

122 chapter 4 Evaluating DSPy programs
The results variable captures a value of type EvaluationResult, which includes the 
final score and an element called results that contains a list of tuples. Each tuple is a 
triple consisting of the original example, the prediction, and the score given. This is the 
same information shown in figure 4.2.
Figure 4.2 Sample output from a call to Evaluate. For each of the five examples, all fields from the Example and 
from the Prediction are shown (here, a single field in the pred_intent_label column), and the score is given by the 
metric function. With this metric function, the scores are Boolean, so they will all be True or False.
Another important parameter used with Evaluate is max_errors, which specifies how 
many errors may be received from the LM before we halt the evaluation. If there are 
too many errors, such as during network outages, when the LM server is down or over-
whelmed, or when you hit rate limits, performing the evaluation can be misleading 
because it will rely on a small number of evaluations. Those evaluations may cover 
mostly the easy cases or mostly the difficult cases, producing a biased overall score. On 
the other hand, a small number of exceptions won’t substantially affect the accuracy 
of the evaluation and can be ignored. The default value is 5, but in this case, we set it 
to a very high number, which will allow the test to execute regardless of the number of 
exceptions. This is fine here because we’re just demonstrating and evaluating the func-
tionality, but to properly evaluate a model, we should set this much lower.
Executing listing 4.13 outputs
Average Metric: 45.00 / 50 (90.0%): 100%|█████| 50/50 [00:05<00:00, 8.40it/s]

## Page 130

123
Evaluating a manually created prompt using the OpenAI API
It was able to execute 8.4 tests per second and complete the full test in 5 seconds. Of 
the 50 test examples, 45 (or 90.0%) predicted the correct class. Although this result 
is slightly different from the result we achieved in listing 4.12, the difference is most 
likely due to the random nature of LMs. In general, getting about 85% to 90% isn’t bad 
for a classification problem with 17 classes, but we can likely do better; we’ll look at this 
later in this chapter. 
Although using the Evaluate framework is simple and clean, one advantage of cod-
ing the evaluation manually is that we can add code for early stopping when we deter-
mine that a given prompt is performing poorly enough that we don’t need to consider 
it thoroughly. When we can safely determine that a prompt won’t work adequately or 
as well as some other prompts already evaluated, it may not be necessary to measure 
exactly how well it does. For example, if it scores very low after testing with, say, 10% of 
the test cases, we can add code to exit, saving some time and money.
4.3.3 Rate limits
When performing evaluation, we must keep rate limits in mind. LM providers usu-
ally limit the number of requests you can make in a minute so they can serve all their 
clients appropriately without one client monopolizing resources. There may also be 
limits per second, per hour, per day, and so on. So if you’re evaluating with 10 threads 
in parallel, it’s very easy to hit a limit and eventually get more than 5 errors (or the 
number specified as max_errors), which will cause the evaluation to halt. If this occurs, 
we must reduce the number of threads specified. Still, it’s usually best to execute these 
tests in parallel as much as possible. Hitting rate limits is another area where there’s 
some advantage in writing your own evaluation code. We can, if necessary, add code to 
dynamically reduce the number of threads or add and adjust sleep statements between 
LM requests. 
4.4 Evaluating a manually created prompt using the 
OpenAI API
For comparison, in this section, we look at evaluating a manually created prompt, as 
opposed to a prompt generated by DSPy. This may be useful, for example, when we 
treat a manually created prompt as the baseline for comparison or when we want to 
determine whether we can manually create a prompt stronger than DSPy’s. We may 
also want to evaluate prompts created in earlier versions of the code, possibly before 
moving to DSPy. The following listing shows code similar to what we’ve seen earlier (it 
uses the same LM and test set) but using a hardcoded prompt and OpenAI’s API. 
Listing 4.14 Evaluating a manually created prompt using OpenAI
import time
from tqdm import tqdm
import numpy as np
import dspy
from openai import OpenAI

## Page 131

124 chapter 4 Evaluating DSPy programs
def classify_message_prompt(message: str, system_prompt: str):
    model = 'gpt-4o-mini'
    client = OpenAI()
    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": message}
    ]
    completion = client.beta.chat.completions.parse(
        model=model,
        messages=messages
    )
    return completion.choices[0].message.content
def evaluate_openai_manual_prompt(system_prompt):
    scores = []
    start_time = time.time()
    for example in tqdm(dev_set):
        prediction = classify_message_prompt(example.message, system_prompt)
        score = validate_answer(example,
                dspy.Prediction(intent_label=prediction))
        scores.append(score)
    end_time = time.time()
    print(f"Accuracy: {np.mean(scores)}, total time: {end_time -
                       start_time}")
system_prompt = f'''You are an expert of intent classification. Your task is 
to classify the intent of customer messages of an airline company into 
one of the provided labels. 
Input: customer message
Output: One of the following classes: {",".join(unique_intents)}'''
evaluate_openai_manual_prompt(system_prompt)
This outputs
100% 50/50 [01:30<00:00, 1.80s/it]Accuracy: 0.88, total time: 
90.23819518089294
The final accuracy is 0.88, about the same as with the DSPy-generated prompt in 
this case (it’s slightly lower, but probably not significantly, given the small size of the 
test set). This is a good example of where using DSPy doesn’t always produce better 
prompts than a more manual process can, at least with unoptimized prompts like we 
have here. But we did need some time to develop and tune the manual prompt, includ-
ing significant time spent learning and keeping on top of best practices for prompting 
generally, particularly for more recent LMs. While DSPy did about the same in terms of 
score, it did so without requiring the user to handcraft the prompt. In addition, we’re 
now set up to begin automatically optimizing the prompt with DSPy.
4.5 Evaluating per-class performance
So far, we’ve looked at the overall scores for the model, which is enough to give us a 
good understanding of how well a model performs. But with classification problems,

## Page 132

125
Evaluating per-class performance
it’s also useful to look at the model’s accuracy on each class, at least in cases like this 
with a moderate number of classes (it can be less feasible when there are hundreds of 
classes or more). Looking at the individual classes can identify where a model struggles 
to accurately predict a class or where it tends to overpredict it. Code to look at the 
results by class is shown in listing 4.15. This uses the classification_report method 
provided by scikit-learn. Scikit-learn also provides a number of other metrics and 
the ability to easily plot confusion matrices, which can help us understand where the 
model is doing well and where it’s having difficulty. To get more meaningful results, we 
use the full 876 test records for this, which allows us to cover most of the classes at least 
once.
Listing 4.15 Running a classification report
import time
import os 
from sklearn.metrics import classification_report
import dspy
from dspy.evaluate import Evaluate
os.environ['OPENAI_API_KEY'] = OPENAI_API_KEY
lm = dspy.LM("openai/gpt-4o-mini", cache=False)
dspy.configure(lm=lm)
classifier = dspy.Predict(IntentSignature)
examples = create_examples_from_set('test')  
evaluator = Evaluate(devset=examples, num_threads=8, display_progress=True,
                     display_table=5, provide_traceback=True)
start_time = time.time()
res = evaluator(classifier, metric=validate_answer)
predictions = []
groundtruths = []
for triplet in res.results:  
    example, prediction, score = triplet
    groundtruths.append(example.intent_label)
    predictions.append(prediction.intent_label.strip("'"))  
end_time = time.time()
print(f"total time: {end_time - start_time}")
print(classification_report(groundtruths, predictions))  
The classification report output will look like this:
                                              precision   recall   f1-score   support
  Abbreviation and Fare Code Meaning Inquiry       1.00      0.85      0.92        33
           Aircraft Seating Capacity Inquiry       1.00      1.00      1.00        20
                       Aircraft Type Inquiry       0.60      1.00      0.75         9
                 Airfare and Fares Questions       1.00      0.40      0.58        47
Uses the entire test 
set from HuggingFace
Loops through the results 
for each example
Removes any extra 
quotes from the 
predictions
Generates a report of 
the precision, recall, 
and f1-score per class

## Page 133

126 chapter 4 Evaluating DSPy programs
                 Airline Information Request       0.85      1.00      0.92        35
                    Airport Distance Inquiry       0.82      0.90      0.86        10
Airport Ground Transportation and Cost Query       0.00      0.00      0.00         0
             Airport Information and Queries       0.88      0.82      0.85        17
                    Airport Location Inquiry       0.00      0.00      0.00         5
                       Cheapest Fare Inquiry       0.00      0.00      0.00         0
                      Flight Booking Request       0.99      0.88      0.93       606
                       Flight Number Inquiry       0.31      1.00      0.47         8
                     Flight Quantity Inquiry       0.00      0.00      0.00         2
                  Flight Restriction Inquiry       0.00      0.00      0.00         0
          Ground Transportation Cost Inquiry       1.00      1.00      1.00         6
               Ground Transportation Inquiry       1.00      0.97      0.99        35
               Inquiry about In-flight Meals       0.30      1.00      0.46         6
                                Time Inquiry       0.00      0.00      0.00         0
                                    accuracy                           0.86       839
                                   macro avg       0.54      0.60      0.54       839
                                weighted avg       0.96      0.86      0.90       839
Your results may appear slightly different, as LMs are inherently stochastic and may 
perform differently each time they are invoked. The classification report shows several 
underperforming classes, such as Airfare and Fees Questions. This class has an F1 
score of only 0.58, and the scoring is likely reasonably accurate because there are 47 
examples of this class in the test data. One way to improve underperforming classes is 
to add examples of these classes to the prompt.
We may also want to generate an overall metric, such as the F1 score, which we show 
in listing 4.16. Because we’ve already created lists of the ground truths and the predic-
tions, this is simply a matter of passing them as parameters to the metric provided by 
scikit-learn.
Listing 4.16 Calculating the F1 score
from sklearn.metrics import f1_score
f1_score(groundtruths, predictions, average='macro')
This uses the macro F1 score, which may or may not be the most relevant metric for 
your project. But it’s important to select a metric that matches the business needs of 
your project as closely as possible. Unlike average accuracy, the macro F1 score weights 
each class equally, considering both its precision and its recall.
4.6 Evaluating the consistency of responses
As we’ve discussed, it’s important to check the consistency of models as well as their 
accuracy. One way we can do this is to test normally, as in listing 4.13, but repeat each 
training example multiple times, as shown in listing 4.17. So instead of testing with, say, 
800 rows, we can test each row 10 times, for 8,000 tests in total. This tests both accu-
racy and consistency, returning a single score for overall accuracy. That is, it doesn’t

## Page 134

127
Evaluating the consistency of responses
specifically test for consistency, but it is still more meaningful than testing each row 
only once. This method is also slower and more expensive, so use it only when an accu-
rate assessment is necessary.
Listing 4.17 Duplicating the test data
new_dev_set = []
for _ in range(10):
  new_dev_set += dev_set
It’s also possible to test more specifically for consistency, as in the following listing, 
which explicitly tests how consistent the LM’s responses are for each example. 
Listing 4.18 Testing for consistency
from collections import Counter
import dspy 
lm = dspy.LM('gpt-4o-mini', cache=False)
dspy.configure(lm=lm)
classifier = dspy.Predict(IntentSignature)
for example in dev_set:
    examples = [example] * 10
    evaluator = dspy.Evaluate(devset=examples, num_threads=10, 
                              display_progress=False,
                              display_table=False,provide_traceback=False,
                              max_errors=100000)
    res = evaluator(classifier, metric=validate_answer)
    predictions = [prediction.intent_label for _, prediction, _ in res.
results]
    print(predictions)
    print(Counter(predictions))
This loops through each test example, duplicates it 10 times, and calls Evaluate for the 
set of duplicates, generating a lot of output. We go through the results, place the set of 
predictions into the variable predictions, and then count how often each prediction was 
made. Perfect consistency results in only one prediction, with a count of 10. Near-perfect 
consistency results in two predictions, one with a count of 9. The worst case is 10 differ-
ent predictions. There are different ways to measure consistency, but one is to take the 
count of predictions that are different from the most popular prediction (this strictly 
tests consistency and doesn’t consider accuracy). As an example, if there are 8 predic-
tions of 'Aircraft Type Inquiry', 1 of 'Airport Distance Inquiry', and 1 of 'Flight 
Quantity Inquiry', then there are 2 predictions other than the most frequent. 
Testing along these lines is a way to get more value out of a test set, which can be 
very important when the test set is fairly small. Testing methods like these are also use-
ful when we’re trying to distinguish between two prompts that appear to work equally 
well. By increasing the size of the test data, either by creating synthetic examples or by 
duplicating examples, we may be able to better determine which is stronger. When the

## Page 135

128 chapter 4 Evaluating DSPy programs
differences are small enough that we need to do this, they may be irrelevant, but they 
can be important in applications where small differences in accuracy matter. Another 
approach we may use to perform an evaluation is to execute a test, as in listing 4.13, but 
repeat it multiple times, as shown in the following listing. 
Listing 4.19 Testing for accuracy multiple times
overall_scores = []
for _ in range(5):
   overall_scores.append(evaluate_baseline(num_threads=10))
In this case, we evaluate the full test set five times. We can then take the average of 
these scores, or, as we saw when choosing between programs, we can be more conser-
vative in how we combine them. In this case, there are only five executions (we may 
perform more than five but likely not many more), and each is over a large number of 
test examples, so taking the minimum of the five scores is reasonable. We should note, 
though, that even with a large amount of variability in each example, the overall scores 
over the full test set tend to average out to about the same value, so this may not iden-
tify where the model is inconsistent. Another approach, which will usually work better, 
is shown in listing 4.20. This loops through each example, makes 10 copies of each, 
executes the model for the full set of copies (using Evaluate), and takes the minimum 
score from these.
Listing 4.20 Testing each example multiple times
import dspy
dspy.configure(lm=lm, cache=False)
classifier = dspy.Predict(IntentSignature)
test_set_scores = []
for example in dev_set:
    examples = [example] * 10
    evaluator = dspy.Evaluate(devset=examples, num_threads=10,
                              display_progress=False,
                              display_table=False, provide_traceback=False,
                              max_errors=100000)
    res = evaluator(classifier, metric=validate_answer)
    scores = [score for _, _, score in res.results]
    print(scores)
    test_set_scores.append(min(scores))
Using the minimum may be more natural with numeric scores, but it can be useful 
even here with Boolean scores. This sets the example as correct only if all 10 copies of 
it scored correct. 
4.7 Evaluating other LMs and modules
In listing 4.13, we evaluated using gpt-4o-mini, but it would be useful to test other LMs 
as well. Because of how the evaluate_baseline() method was written, this is actually

## Page 136

129Evaluating other LMs and modules
pretty easy: we can just pass the name of another LM as the model parameter. If we 
want to test with a module other than Predict, we can swap it out within the body of 
evaluate_baseline(). Or, preferably, we can update the code within evaluate_ base-
line to accept a parameter specifying the module type and then use that parameter to 
dynamically create the appropriate module type with code such as
if module_type == "predict":
   classifier = dspy.Predict(IntentClassifier)
elif module_type == "cot":
   classifier = dspy.ChainOfThought(IntentClassifier)
else:
   assert False, f"Module type {module_type} not supported"
In the next test, we evaluate gpt-4o-mini and gpt-4.1-nano using both the Predict and 
ChainOfThought modules. To do this, we updated the testing code.
Listing 4.21 Code to compare LMs and modules
import time
import os
os.environ['OPENAI_API_KEY']  = OPENAI_API_KEY
def evaluate_baseline(num_examples, model, module_type, num_threads,
                      dataset="test"):
    lm = dspy.LM(model, cache=False)   
    dspy.configure(lm=lm)
    if module_type == 'cot':  
      classifier = dspy.ChainOfThought(IntentSignature)
    else:
      classifier = dspy.Predict(IntentSignature)
    examples = create_examples_from_set(dataset, n=num_examples)
    evaluate_atis = dspy.Evaluate(devset=examples, num_threads=num_threads,
                                  display_progress=True, display_table=False,
                                  provide_traceback=True, max_errors=100000)
    start_time = time.time()
    overall_score = evaluate_atis(classifier, metric=validate_answer)
    end_time = time.time()
    print(f"total time: {end_time - start_time}")
    return overall_score
for module_type in ['predict', 'cot']:  
   for model_name in ['openai/gpt-4o-mini', 'openai/gpt-4.1-nano']:  
      for _ in range(3):  
        print()
        print(f"Model: {model_name}, Module: {module_type}")
        overall_score = evaluate_baseline(num_examples=876, model=model_name,
                                          module_type=module_type,
                                          num_threads=10)
        print(f"Overall score: {overall_score}")
The results are shown in table 4.1. Running each test case multiple times is important 
because LLMs have some randomness, both in their execution time and in the quality 
Sets caching to False when test
suites may cover the same test
case multiple times
Uses either a Predict or 
ChainOfThought module
Lists the modules 
we’ll test
Lists the 
LMs we’ll 
test
Tests each 
combination 3 times

## Page 137

130 chapter 4 Evaluating DSPy programs
of their responses. Calculating the mean and standard deviation of the scores across 
runs can also be useful, though estimating the standard deviation accurately requires 
more than the three executions per model that we performed here. Tests were per-
formed on Google Colab. 
Table 4.1 Comparison by module type and LM
Module LM Trial # Accuracy (%) Duration (seconds) Exceptions
Predict gpt-4o-mini 1 92.1 82.9 0
2 93.1 102.1 0
3 93.1 77.1 0
Predict gpt-4.1-nano 1 85.9 83.2 0
2 86.2 121.9 0
3 86.8 86.2 0
ChainOfThought gpt-4o-mini 1 90.5 167.6 0
2 93.8 205.4 0
3 92.8 196.5 0
ChainOfThought gpt-4.1-nano 1 88.9 78.5 0
2 89.5 108.6 0
3 89.6 84.6 0
In terms of accuracy, 4o-mini appears to do better here than 4.1-nano. Testing with 
gpt-4.1 showed accuracy similar to 4o-mini at around 92%. Predict does about as well 
here as ChainOfThought. More often, ChainOfThought will outperform Predict, so the 
DSPy examples and more advanced workflows tend to use ChainOfThought more than 
Predict. But where it doesn’t, as in this case, it’s preferable to use Predict because it’s 
often faster and uses fewer input and output tokens. In this experiment, in terms of 
execution time, there’s likely more variability within the cases than between them, so 
there’s no clear winner here.
This experiment also tracked the number of exceptions. With these two LMs, we nor-
mally get few errors and, in our testing, we achieved zero while performing this exper-
iment. Some LMs can output more exceptions, and this is important to track when 
estimating which model may be preferred for an application.
With respect to accuracy, execution time, and exceptions, the larger the test set (we 
again used the full test set here) and the more executions performed, the more accu-
rately we can evaluate the choice of LM and module. Where the scores are similar, the 
one with the strongest score is our best estimate of the most appropriate choice, but 
we should be careful not to be, as Nassim Taleb (author of The Black Swan) would say,

## Page 138

131Evaluating other LMs and modules
“fooled by randomness.” Some may happen to perform better because of train-valida-
tion-test splits or random responses from the LMs.
In listing 4.21, we tested only OpenAI models. In the next experiment (see the fol-
lowing listing), we tested with mistral-tiny and hit rate limits much more readily, so we 
updated the code to contain sleep statements and to test in a single-threaded way. 
Listing 4.22 Code to evaluate mistral-tiny
import os
import time
from time import sleep
import dspy
from tqdm import tqdm
lm = dspy.LM("mistral/mistral-tiny")
dspy.configure(lm=lm)
os.environ['MISTRAL_API_KEY'] = MISTRAL_API_KEY
# Initialize classifier and examples
classifier = dspy.ChainOfThought(IntentSignature)
examples = create_examples_from_set('test', n=100)
scores = []
# Running predictions and saving scores
start_time = time.time()
for example in tqdm(examples):
   sleep(1)
   prediction = classifier(**example.inputs())
   score = validate_answer(example, prediction)
   scores.append(score)
# Calculate average score
end_time = time.time()
average_score = sum(scores) / len(scores)
print(f"average score: {average_score}, total time: {end_time-start_time}")
This resulted in scores much lower than those for the models tested in listing 4.21. 
Here, most runs produced a score of around 30% to 40% accuracy. The execution 
times were also longer, usually taking around 200 seconds, even with a smaller test set, 
though this was due largely to the sleep statements and lack of parallelization. Testing 
was also done with claude-3-haiku-20240307, which was considerably slower than the 
OpenAI models (tests took about 50% longer) and had many exceptions, including 
134 in one test.
Out of the LMs and modules tested, the top-performing LM appears to be gpt-4o-
mini; there is no clear winner with respect to the module. At this point, we can say that 
using gpt-4o-mini with Predict (our baseline model) still appears to be the best choice. 
If any did perform notably better than the baseline, this would become our new cur-
rent-best. We could then continue trying to improve upon this by trying more modules, 
more LMs, or more optimizing, trying one or more of the optimizers provided by DSPy.

## Page 139

132 chapter 4 Evaluating DSPy programs
Summary
¡	Evaluation is central to prompt programming, well supported by DSPy, and 
important both to optimize models and to estimate how well they would perform 
if put into production.
¡	We normally split the data we have into at least three sets: the training, validation, 
and test sets, though more sets may be used.
¡	Defining a metric function is typically the most difficult part of working with 
DSPy, but it’s straightforward for classification problems. It scores a single LM 
response for a single example. It’s important to test a metric function before 
using it to evaluate a module.
¡	To determine whether we’re improving the model, it’s useful to evaluate the first 
(baseline) model as well as other programs we create later.
¡	For optimization, we use a single metric function, but for evaluation, we may 
want to use multiple functions to gain a fuller picture of how well the module 
performs.
¡	Creating unit tests allows us to maintain a set of tests for the metric functions.
¡	Evaluating LM-based applications without tools such as DSPy is possible but 
requires more effort and more code.
¡	As well as the quality of the LM responses, it’s useful to evaluate their consistency.