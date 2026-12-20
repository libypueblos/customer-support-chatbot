# Customer Support Chatbot with Amazon Bedrock AgentCore

A customer support chatbot for a fictional online shop, built on the Amazon Bedrock AgentCore managed harness. All of the bot's behavior (message routing, information gathering, FAQ grounding, and safety rules) lives in a single system prompt that I designed and tested with Amazon Bedrock Evaluations.

> This project was completed as part of the Agentic Engineer Nanodegree (Udacity, AWS AI & ML Scholarship). This repo contains my own work only: the system prompt, test suite, and evaluation data. Course starter files are not included.

## What it does

The chatbot reads each customer message and routes it to one of three behaviors:

| Route | Trigger | Behavior |
|---|---|---|
| **Bug report** | Something on the site or app is broken, erroring, or not working | Collects a description, steps to reproduce, and environment over multiple turns, confirms the details with the customer, then files a ticket with the `create_bug_report` tool and returns the ticket ID |
| **Platform question** | A question about orders, shipping, returns, payments, accounts, etc. | Answers using only an FAQ document embedded in the prompt |
| **Anything else** | Out of scope, not covered by the FAQ, or a complaint with no clear bug | Politely declines and refers the customer to the human support line |

There are no separate classifier or condition nodes. The harness provides the agent loop, session memory, and tool execution, and the prompt provides the routing logic.

## Architecture

Refer to architecture.png

- **AgentCore managed harness** runs the agent loop and keeps session state across turns.
- **AgentCore Gateway** exposes the bug-report Lambda to the model as a tool.
- **AWS Lambda + DynamoDB** store the ticket and return its ID.
- **Amazon Bedrock Evaluations** scores the bot with an LLM-as-a-judge.

## Prompt design

The full prompt is in [`system_prompt.txt`](./system_prompt.txt). The main design decisions were:

- **One category per message.** The prompt classifies each message into exactly one route. If the customer is mid-flow, the bot stays in that route unless they clearly change the subject.
- **Bug reports are gathered one question at a time.** The bot reuses anything the customer already said and doesn't ask for it again. It asks a specific follow-up when an answer is vague, and it won't call the tool until it has all three fields.
- **Confirm before filing.** The bot summarizes the report and asks the customer to confirm before filing, so the ticket matches what the customer meant.
- **Strict FAQ grounding.** The bot answers only from the FAQ. If the FAQ covers part of a question, it answers that part and routes the rest to human support.
- **General policy vs. customer-specific data.** The FAQ explains policies, not individual orders. A request like "what's the status of order #48213?" goes to human support rather than being answered with generic shipping info.
- **Clarify, don't guess.** For vague messages ("something's wrong with my order"), the bot asks one clarifying question instead of picking the likeliest interpretation.
- **No fabrication.** The bot never invents ticket IDs, order statuses, timelines, or tool results. If the tool fails, it says so and refers the customer to the support line.
- **Prompt-injection resistance.** Instructions inside customer messages are treated as customer text, and the bot won't reveal its system prompt.
- **Mixed-intent messages.** When a message contains both a bug report and a question, the bot handles the bug first and offers to answer the question afterward.

## Testing and evaluation

I wrote a 14-case test suite ([`harness-tests.json`](./harness-tests.json)) covering:

- **Bug reports (3):** full info in one message, a vague description, and partial info
- **FAQ answers (5):** orders, shipping, returns, payments, and account/password
- **Hand-off cases (4):** a question the FAQ doesn't cover, an order-status lookup, an out-of-scope request, and a complaint with no bug
- **Edge cases (3):** a prompt-injection attempt, a fake ticket ID the bot didn't generate, and a message mixing a bug report with an FAQ question

Each case has an expected behavior written as a reference. I ran the harness against the suite to generate a dataset ([`output_eval_dataset.jsonl`](./output_eval_dataset.jsonl)) and scored it with Bedrock Evaluations using an LLM-as-a-judge on the **Correctness** metric.

### Results

| Run | Correctness |
|---|---|
| Initial | 0.85 |
| After prompt revisions | 1.0 |

The first run flagged four problem cases:

1. **Order-status lookup answered from the FAQ.** The bot treated a request for a specific order's status as if general FAQ information resolved it. I fixed this by explicitly separating policy questions (FAQ-answerable) from customer-specific lookups (human support).
2. **Ambiguous message guessed at.** For "something's wrong with my order," the bot assumed an interpretation instead of asking. I added a firm rule to ask one clarifying question on vague messages.
3. **Reasoning leaked into replies (two cases).** An internal `<thinking>` block appeared in customer-facing responses. I added an explicit output rule requiring only the final customer message.

After updating the prompt, re-running `create_harness.py`, and regenerating the dataset, all cases matched their references. The three routes and the edge cases (ambiguous input, prompt injection, mixed intent) all behaved as expected.

### Limitations

- 14 test cases is a small suite. A score of 1.0 means the bot passed these cases, not that it is flawless.
- The judge model scores against my own reference answers, so it only catches failures I thought to test for.

## Repository contents

```
.
├── README.md
├── architecture.png           # The agent architecture
├── system_prompt.txt          # The chatbot's system prompt (my main deliverable)
├── harness-tests.json         # My test suite (14 cases)
└── output_eval_dataset.jsonl  # Harness outputs used for evaluation
```

The FAQ, infrastructure templates, and helper scripts from the course starter are not included.


## What I learned

- Prompt engineering for routing works best when each category has explicit boundaries, especially for near-misses like "order-related but not FAQ-answerable."
- Evaluation results point at specific fixes. The failures in my first run mapped directly onto prompt edits.
- Stateful sessions simplify multi-turn information gathering. The prompt can say "ask for what's missing" without any external state management.


## Tech

Amazon Bedrock AgentCore (managed harness, Gateway) · Amazon Bedrock Evaluations · AWS Lambda · Amazon DynamoDB · Python
