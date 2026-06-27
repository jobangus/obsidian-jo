---
tags:
  - cs/agentic
source:
date: 2026-06-25
updated:
aliases:
contexts: Career
status: In Progress
---
## Further Reading


# High Level Overview of Hermes 
Gateway - connect to ur messaging services like telegram
CLI
API
Tools
Skills
Memory 
	External
		mem0
	Internal 
		Session Transcripts
		Soul.md - agent's personality
		User.md

# Agent Loop
1. User sends a message
2. Agent builds context 
	uses the internal memory as well as user prompt
	System Prompt
	Soul.md, user.md
	message history
3.  Send prompt to LLM 
4. LLM may execute a tool
5. LLM outputs Response
6. Agent considers to update memory
# Context
Soul.md - Personality of your agent
	Claude System prompts are beautifully written. Replicate it 
memory/user.md
	Hermes updates it automatically to build context of the user
memory/memory.md
	Holds arbitrary facts
	How to use tools 
	diffferent workflows 
	Interesting things it learns from the user 
Summarizes messages once it reaches a threshold
## Context Compression
By default it will trigger a compression when it reaches 50% capacity.
Checks before:
	The agent is turned on 
How does it do it? 
	uses an approximate context size by calculating character/4. 
	If exceeds threshold, trigger compression.


# Gateway
Listens for messages from messaging services.
Puts the message in the right context to send to the LLM.
Starts an Async.io loop to listen. 
Each messaging services uses different methods to listen:
1. webhook
2. tiny loop every second to poll an api 
3. websockets 
Every gateway must be configured individually. 
	e.g. create a bot ID, user ID for telegram 
When Constructing context,
	It must do it for every first message from a messaging service. 
	Message History 
		has an identifier for the messaging services.
		stores the session ID in a local SQLite database.
		The SQLite database will have an ID like "telegram-sessionid"
		which will store all the previous messages.
Session Manager
When receiving another message while agent is processing current message,
	it can steer
	interrupt 
	queue the message.
Use Commands like /steer, /interrupt.

# Memory
Markdown files:
	Soul.md
	memory/memory.md
	memory/user.md
SQlite Database stores every single message and interaction 
	Contains the raw text messages, allowing easy search. 
External Memory 
	Providers such as: Mem0, supermemory, honcho.
	each uses different methods for querying memory,
	happens after the first message. 

# Cron Jobs
Uses its own Cron that ticks every minute. 
Stored as a json file
	.hermes/cron
		jobs.json
		output 
			jobid
				run.md

