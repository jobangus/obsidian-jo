---
title: "Hermes Architecture EXPLAINED: Memory, Context & Gateways"
source: "https://www.youtube.com/watch?v=n32qq7Kwzh0&list=PL_i8wvcIPsZa5DnIkwmqx66IZ75Cbh0xY&index=15"
author:
  - "[[Hugging Face]]"
published: 2026-06-17
created: 2026-06-25
description: "Hermes is an always-on AI agent with a simple but useful architecture: an agent loop, memory, context construction, gateway integrations, and scheduled cron jobs. In this video, I walk through how Her"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=n32qq7Kwzh0)

Hermes is an always-on AI agent with a simple but useful architecture: an agent loop, memory, context construction, gateway integrations, and scheduled cron jobs. In this video, I walk through how Hermes builds context, talks to external services like Telegram and Slack, compresses long conversations, and learns from previous interactions.  
  
\---  
🤓 \*Topics Covered\*  
\- Hermes agent architecture  
\- Context, memory, and compression  
\- Gateways, SQLite, and cron jobs  
  
\---  
⏱️ \*Timestamps\*  
00:00 - Intro  
00:57 - Bird's-eye view of the architecture  
03:49 - Agent loop  
07:31 - Context  
13:28 - Context compression  
18:28 - Context compression prompt  
19:59 - Gateway  
28:00 - Memory  
34:37 - Cron jobs  
  
\---  
🔗 Links  
\- Written version: https://alejandro-ao.com/hermes-agent-architecture/  
  
\---  
👋 Connect with me  
\- https://x.com/\_alejandroao/  
\- https://www.linkedin.com/in/alejandro-ao/

## Transcript

### Intro

**0:00** · Good morning, everyone. How's it going today? Today, we're going to be taking a look at the Hermes agent and its architecture.

**0:07** · So we're going to be covering a pretty high level overview of how this agent is built so that you understand a little bit better how to use it and also how to build one like this one if you ever want to build your own.

**0:19** · So we're going to be taking a look at the high level architecture, first of all, then we're going to be taking a look at the agent loop and how it works.

**0:27** · then we're going to be taking a look at cron jobs then we're going to see how Hermes deals with memory and we're also going to see how it builds up its context and before i forget i also want to talk about the gateway that it has in order to and that allows it to connect to different messaging services and its prompts if we have time we're going to see how its prompts are constructed okay Okay, so without any further ado, let's actually start working on this.

### Bird's-eye view of the architecture

**0:58** · All right, so the first thing that we're going to do is we're going to start with a very quick bird side view of the entire architecture and the structure.

**1:07** · And it's has very simple components.

**1:09** · Okay.

**1:09** · So first of all, let me just switch right here.

**1:12** · First of all, we're going to talk about the AI agent core, which is going to be its agentic loop.

**1:19** · Okay.

**1:20** · and there are multiple ways to connect to it.

**1:24** · So there is, of course, the CLI that you can use to connect to your AI agent.

**1:30** · That happens when you just type Hermes on your CLI, on your command line.

**1:35** · And there is also the gateway.

**1:38** · And the gateway is the system that is always running that allows you to connect to your Hermes agent via Telegram, email, Slack, etc.

**1:48** · So this is kind of like the gateway that allows you to connect to your messaging services.

**1:54** · And there is also the possibility of connecting to it via an API.

**1:58** · And all of this come together and allow you to connect to your AI agent, okay, which is going to be the core of the whole thing.

**2:06** · And talking about the AI agent, this one right here has a bunch of other services that it also connects to.

**2:13** · So first of all, when you install Hermes Agent, it comes with a bunch of different things that are pre-installed and ready for you to use out of the box. So it comes with a bunch of tools So it has all these tools available It also has a bunch of skills available that you can use It has a memory as well And that is here is an interesting thing to keep in mind So it has a memory but the memory comes in two different parts.

**2:39** · So it comes in the form of external memory, which we're going to be talking a little bit more about later in the video, which can be external providers such as mem0, supermemory, etc.

**2:55** · And there is internal memory, which are essentially just the session transcripts.

**3:07** · So every conversation is stored in your AI agent in its internal memory in the form of session transcript.

**3:16** · And there are also other files that it can modify, such as its soul.md, its user.md that tell the agent information about its personality and about the user that is currently using it.

**3:32** · Okay, so these are the main elements of the entire system.

**3:37** · As you can see, it's actually very simple, but we're going to be taking a look at them a little bit more in detail in just a moment.

**3:43** · So here we're going to just save it like this, and we're going to call it bird side view.

### Agent loop

**3:50** · All right, so that was the bird side view.

**3:53** · Now let's take a little bit of a closer look at the agent loop.

**3:58** · So the agent loop that we have inside Hermes.

**4:04** · And this loop right here actually is very, very simple.

**4:08** · It's similar to what you would see in other more minimalist agents, such as the PyAgent, OpenCode, etc.

**4:15** · This is just a very simple loop in the sense that what happens is that it is a system that happens every single time that the user sends a message.

**4:26** · So let's say that the first step is the user sends a message like this.

**4:33** · then after the user sends a message the Hermes is going to build its context and the context is going to come from all of this internal memory that it has and also the prompts that it has prepared for it which come out of the box and once that is done the entire context and the message history is going to be sent to the LLM Right here in the context by the way we have the system prompt We have all the sole.md files.

**5:16** · We have the user.md files.

**5:19** · We're going to talk a little bit more about the actual context in just a moment.

**5:22** · But just to give you a quick idea, we have the message history.

**5:29** · And if you don't know what the sole end users MD found, I'm going to also cover them a little bit later in the context section.

**5:36** · But sole is essentially a markdown document, a text document that gives your agent its personality, like what it actually is, like what it inspires it, what kind of tone it uses.

**5:49** · and user.md is basically just a description of you who are using the agent.

**5:57** · So once the whole context is built and everything is sent to the language model, the language model can decide to call a tool.

**6:05** · And if the language model calls a tool, then we're going to call the tool, execute it, and give back the result to the language model.

**6:13** · And that's going to continue happening as long as it has to happen, as long as the language model decides that it wants to continue using tools.

**6:21** · And after finishing all the tool calls that it needed, so for example, it may have used a web search as a tool or a write file or read file or update some files in your file system.

**6:34** · And then after that is done, it is going to give you a final response.

**6:39** · And here is a final part of the loop, actually, because after it gives you a response, there is another part called memory update.

**6:50** · And this essentially tells the agent to analyze that message and to see if there is anything worthy of being remembered and being written into the memory to actually be able to learn throughout the entire interaction so that it will have learned the next time you ask it something similar.

**7:12** · And that's basically what makes Hermes an agent that is continuously learning and improving the more you use it.

**7:20** · Okay, so that's about the agent loop.

**7:23** · It's very, very straightforward.

**7:24** · Let now take a look at a little bit more fun parts of this agent that are a little bit more All right so there we go We have pretty much very well understood the agent loop already.

### Context

**7:39** · As you can see, it's very straightforward.

**7:41** · And we have a little bit of a better understanding of what's actually going on right here.

**7:46** · As you can see, it's just a loop that runs time after time, every single time that the user sends a message.

**7:52** · Now let's take a look at the context that it puts together.

**7:55** · So we briefly mentioned it right here, but I want to give it its own section because this is quite an important thing when you're building an agent.

**8:03** · So the context, let me just open a new branch right here, the context like this.

**8:10** · And the context of Hermes is actually very, very straightforward and very minimalist.

**8:15** · It consists of a few markdown files, okay?

**8:20** · So first of all, you have your soul.md file.

**8:25** · And this one right here is going to be the personality.

**8:28** · Okay?

**8:30** · The personality of your agent.

**8:32** · In other words, right here, you're going to write what kind of tone you want the agent to use, what inspires it, what are its goals, what it needs to do.

**8:44** · I mean, what kind of approach it takes to you.

**8:46** · and basically anything that you want your agent to behave like.

**8:51** · So if you have seen, for example, the huge prompts from Claude, for example, those are beautifully written system prompts, that is precisely what you want to write here, and you want to personalize it for yourself.

**9:07** · And for the record, this one right here is usually completely empty when you just install Hermes.

**9:14** · So what's going to happen is that if you do not set this one manually or ask Hermes to write it itself, this is going to be replaced by the default system prompt that essentially just tells your agent that it is Hermes, virtual assistant, that is always on, etc, etc.

**9:36** · But you probably want to have your own soul.md to actually have your agent tailored to you.

**9:42** · So that's the first and most important part of the context that is sent to you to the language model.

**9:49** · After that, you're going to have inside the memory directory, you have a couple of very important files.

**9:57** · The first one is user.com.

**9:59** · So, useRMIS.md.

**10:01** · Okay.

**10:02** · And this one, unlike Sol.md, Hermes will automatically update it whenever it learns something about you.

**10:09** · So, let's suppose that you're talking with your agent and telling it about yourself.

**10:15** · And you're telling it, oh, yeah, by the way, so I am a software engineer and I am working on this.

**10:19** · Or I am a market analyst and I'm working on this.

**10:22** · Then since the agent identified that that is information about yourself, it is going to store it inside here.

**10:28** · So user info from conversations, okay?

**10:33** · Then inside the memory directory as well, you have another markdown file called memory.md.

**10:42** · And this one right here is more of an arbitrary memory of arbitrary facts, okay?

**10:48** · So the agent, this one right here, also the agent will update it manually.

**10:52** · unless, of course, you ask it to update it itself or you go yourself and update it yourself.

**10:59** · But this one right here is going to be not necessarily information about you, but information about how to use tools, about different workflows, about interesting things that it learned during your conversations with it.

**11:13** · So it's arbitrary memory.

**11:18** · Okay?

**11:19** · And this basically means that it will just learn anything, whenever it learns something from you, and it finds that interesting or useful for future conversations, depending, of course, also on its goals that were set on Sol.md, it will save them in memory.md. Now, that's about the markdown files. And as you can see, it's very straightforward. So these are the markdown files. But apart from that, usually, you also get other different things in the context. So you can get also information, information about past threats for past sessions or past conversations with it.

**12:00** · And this one right here will also appear if you have external, external memory set up, okay, if you have not set up your external memory, this is not going to appear.

**12:14** · We're going to talk a little bit more about memory later on.

**12:17** · But this right here is basically just a summary of past conversations that might be irrelevant to the conversation that you currently having But again this only happens if you have set up external memory This is not going to be the case by default if you do not set that up After that you will find other interesting

**12:38** · things such as the skill descriptions and the tools descriptions. Okay, and then of course, the messages, the latest messages that you that you have been interacting with Hermes, It can be the entire conversation or if the conversation exceeds a certain threshold, what Hermes does is that it summarizes the summary of the conversation after it has reached a certain threshold of the context window of your agent.

**13:11** · Okay, so that is the basically the context that is sent every single time that you send a message to the to Hermes. And that's basically what happens right here during the build context step of the of the loop. Okay, so that's for the context.

### Context compression

**13:29** · All right, so now that we're talking about context, I think it's also a good moment to talk about context compression.

**13:39** · And let me just add a new branch right here.

**13:44** · I'm just going to call it context compression.

**13:49** · And what happens right here is that, you know, whenever you're talking to a large language model, there is a certain context window.

**14:01** · It can be a certain number of tokens, so usually it's between 250,000 or maybe even a million tokens.

**14:08** · And what happens with Hermes is that when you're setting up Hermes, you're asked when you wanted to trigger a compression for the message history.

**14:21** · And usually, by default, it happens at 50% of the context.

**14:27** · So if you have used 50% of the context, Hermes will trigger a compression function and will compress all your messages and summarize them.

**14:36** · But basically compression, that's what it means.

**14:38** · That whenever you cross this threshold right here, it will go into summarize previous messages and then append that summary to the context.

**14:53** · And of course replace the previous messages with this summary This however of course is customizable So when you setting up Hermes if you are setting it up with a bit more detail it asks you whether you want to leave it on default, which is 50%, or if you're using a smaller model or a model with not huge context window, you can also set it to 70% or 80% if you want.

**15:20** · It's probably a better call.

**15:22** · but that is by default how it works and when does it actually check the compression so it checks on two different moments two moments two moments two moments two moments checks and these two moments are first of all before each message so before before the language model is called so before each turn and second on error okay so whenever the whenever the llm returns an

**15:58** · error about the context window then of course it's going to check its context and summarize it else if it has not reached the maximum context window then before every turn so after you send each message, it is going to check the context on every single iteration. And in order to actually check it, so how does it do it? So there are two ways in which it does it.

**16:19** · First of all, since whenever you are preparing your message, and you haven't sent anything to your large language model, it just built its entire context, as we saw before, it has its whole list of messages and you're going to send the message to the LLM.

**16:37** · Now you do not yet have data on how many tokens your current context is so there is no clear way of saying how many tokens you're going to be sending unless you actually use a tokenizer which you could do but actually what they do is more straightforward and simple. They basically just take the total number of characters divided by 4, and that is the approximative context.

**17:09** · And if that context is above the 50% threshold or whatever threshold you set up, it's going to trigger a summary compression.

**17:20** · So that is on first message, okay?

**17:23** · On first message.

**17:25** · After the first message there is actually a better way because whenever you send a message to the LLM and it returns an answer to you it actually gives you a usage response So whenever you send a message and the message, the LLM gives you a response, there is a parameter in the response with the usage and then you just have to add that.

**17:47** · And so it sometimes includes input, it sometimes includes output tokens, it sometimes includes a usage parameter.

**17:52** · It really depends on the LLM provider.

**17:55** · But here is a more accurate description of the total tokens that you're using, since it, of course, uses the same tokenizer as the model that you're using.

**18:03** · And we could naturally, of course, use that same tokenizer at this stage right here.

**18:09** · That is just too expensive.

**18:10** · And this is a good enough way to measure it.

**18:16** · And it's not very expensive.

**18:18** · So that is how it actually happens.

**18:20** · and if you're interested in which prompt it actually uses to do this let me see if I can find it right here for you and here we go so we have the context compressor prompt right here if

### Context compression prompt

**18:36** · you want to take a look at it it's inside the context compressor.py file as you can see right here and it is at about the line 1400 or something like that I mean it really changes whenever they refactor some stuff but it's somewhere around here and as you can see it basically you can pause the video if you want to actually read it but it asks the LLM to summarize the whole thing

**19:02** · and to create multiple different sections in the summary so for example the full goal of the whole thing, constraints, completed actions, active state, some historical progress, what the agent is blocked done currently, the key decisions it has made, the resolved questions that it already has, some relevant files, critical context, previous summaries, next turns to incorporate, turns to summarize, etc.

**19:26** · So, I mean, you can see that there is a lot of different things.

**19:29** · It's definitely less minimalist than Pi, for example.

**19:32** · I remember that in the previous video, I talked about how the Pi architecture works, and we also saw the context summarizing prompt for that one.

**19:42** · and it's a much, much smaller one and minimalist one.

**19:48** · But in this case, as you can see, it's much richer and it gives more context necessarily to your agent about what's actually going on.

**19:56** · So that is the context from Pressure Prompt.

**19:58** · Take a look at the next section right now.

### Gateway

**20:02** · All right, so we have covered quite a bit, actually, on the Hermes agent.

**20:06** · We know a little bit more about how the agent loop works, how the context is built during the agent loop.

**20:14** · And we have still a pretty good bird side view of the architecture.

**20:18** · I figure that it's actually a good time to talk about this, the gateway, because this is what allows you to call, to talk to your agent via different messaging platforms such as Telegram, WhatsApp, email, text message, etc.

**20:32** · Slack.

**20:34** · And even though that is not necessarily the most difficult or complex thing about Hermes, I think that it is the part that made it as mainstream or as popular as it became.

**20:46** · So let's talk about it right now right here.

**20:48** · So let's open a new branch and call it gateway like this.

**20:54** · Okay.

**20:55** · So what is this gateway?

**20:57** · So I was telling you it is this way that allows you to, this system that allows you to talk to your agent through different message providers.

**21:07** · And essentially what happens is that it opens a gateway to talk to the AI agent through many different message providers.

**21:18** · So for example, Telegram, email, Slack, et cetera, okay?

**21:24** · And the gateway's responsibility is to put those messages in the right...

**21:29** · I mean, first of all, to listen to those incoming messages once the gateway is configured.

**21:35** · And then put them in the right format and send them to the AI agent after putting all the context together and building the entire conversation.

**21:44** · So what happens first is that this starts an async.io...

**21:50** · async sorry about your grammar async io loop that will continuously loop through I mean run continuously and wait on or pull different gateways so this one right here is going to listen to as we were saying telegram, discord email SMS WhatsApp etc And every single one of those actually has a different way to be pulled So some of them work with webhooks Some of them are actually a tiny loop that runs every second that calls that system

**22:40** · For example, Telegram also has this.

**22:42** · You can run a tiny little loop that runs every second and pulls the Telegram API to see if your chatbot has new messages, etc.

**22:51** · some of them work with web sockets etc so as you can see this is a bit of a huge part of the whole thing because every single integration with a third party gateway has to be configured independently so this is not just a single gateway that works with everything by default every single gateway has to be configured by Hermes and this of course happens when you do

**23:19** · Hermes set up gateway and then you set it up for Telegram for example and then you create your bot ID and then you create your user IDs that are going to be allowed to communicate with your Hermes agent etc.

**23:37** · So that is what happens right here but the gateway is not only receiving the messages it's also putting the message conversation and everything together and since we are not building the whole thing within the command line right here so it's not like a direct interface that keeps your conversation and sends the entire history of the conversation back we're going to have to construct the context

**24:06** · so construct context and this is more similar to what we had right here so the build context part of the loop actually makes more sense when we're in the gateway because it really builds it from scratch on every single message that it receives. So for example, when the gateway receives a message from Telegram, it receives the single message. It doesn't receive the entire conversation. So your gateway has to put together the message history and the context, etc. We already saw how it sets together the rest of the context, but it also will set together the message history.

**24:40** · Okay, and the message history is going to come from the from the session ID from the session ID and then a telegram or so I mean this is going to be kind of its identifier the first part of the identifier of your message history is going to be the telegram

**25:08** · session the telegram the name of the gateway so the name of your session identifier is going to be telegram then the session ID that telegram returned and then some other IDs to build the whole thing. And this is going to be stored in a local SQLite database. Okay, so all of your messages of all of your conversations from previous conversations with your agent are always going to be stored in SQLite as we're going to see in just a moment. And what happens is that when the gateway receives a new message from Telegram, it is going to check in your SQLite database.

**25:40** · Okay, so we're talking about telegram so we're going to take the telegram prefix to it we're going to append to it the system the session id that was returned by telegram and then from there it's going to query all the history of all the messages from your sqlite database and then append them to your context and then that is what is going what it is going to send to your ai agent so as you can see the gateway is doing quite a bit.

**26:16** · It's not just receiving the messages, because if it was just receiving the messages, we would not have message history. The message history is built like this, as you see right here. And something else that I should not forget to mention is that the gateway also has some sort of a session, let's just call it like a session manager.

**26:46** · And this is important because it handles what messages actually reach the large language model and depending on when you send them.

**26:56** · So for example, if you send a message right after you just sent another message and the agent is already working on it, this session manager will decide whether to interrupt interrupt your agent or to steer it or to queue it up and this of course depends on how you send the message if you use slash interrupt for example in Telegram it is going to interrupt it if you just send it like that it going to queue it up If you send slash steer it is going to steer it etc So that is what going to happen with the gateway

**27:34** · As you can see, it is a pretty fun part and one that you could also code yourself for another kind of agent.

**27:41** · I actually have my own Pi gateway where I run my Pi instance in my VPS and I can communicate with it on Telegram, for example.

**27:51** · So this is a very, very fun part.

**27:53** · and very, very useful because it allows you to connect your Hermes agent with all of these messaging systems.

**27:59** · Now, on to the next section.

### Memory

**28:03** · All right, so we have covered quite a bit, as you can see right here.

**28:07** · Next thing that I want to cover right now is memory.

**28:10** · And we have already mentioned a little bit about it and talked about it on context compression and the gateway in the agent loop.

**28:18** · But I figured that it actually requires its own section right here.

**28:22** · So let's just write down here memory like this.

**28:27** · And let's just write it like this.

**28:30** · And memory actually comes in three different ways.

**28:35** · The first one is the markdown.

**28:37** · Whoops.

**28:38** · The first one is the markdown files that we already mentioned.

**28:47** · And those are, as we said before, there is sol.md, there is memory.md, and there is user.md.

**29:00** · And these two are inside memory, okay?

**29:03** · So memory and memory right here.

**29:07** · And those are essentially just the marked on files, and they will be always appended to the context window right after the system prompt.

**29:17** · But something very fun right here is that this, so Hermes has the ability of recalling previous conversations.

**29:26** · And all the previous conversations are, of course, not going to be stored right here as a Markdown file.

**29:32** · So it actually also has a SQLite database that stores every single message of every single interaction that you have with Hermes.

**29:44** · So there are many different tables in this system and many different rows and many different data models, but all of them are actually the same thing, just maybe different ways displaying the same thing and it is essentially just full transcripts full transcripts of all the sessions okay so every single session is stored in sqlite and it has different ids etc

**30:16** · and that is where where the sessions that come from the gateway are going to be pulled from okay So maybe in your Telegram, in your SQLite database, you're going to have a session ID and you're going to also have an identifier saying that it came from Telegram.

**30:35** · Then that is the one that it is going to pull to continue the conversation on Telegram.

**30:40** · But very, very interesting thing right here.

**30:43** · It also has a bare text section, bare text table with only the text of all the conversations to make it easy to actually perform some similarity search on it.

**30:53** · very, very useful to have a SQLite memory right here. And something else that is also very, very important, very useful is not the SQLite part, but the external, external memory. And this one, as I mentioned before, this one is not configured by default. So the external memory actually comes from different external providers.

**31:23** · And there are a bunch.

**31:25** · So there is, for example, Mem0.

**31:28** · There is SuperMemory.

**31:30** · There is Honcho.

**31:33** · And there are a lot of different external memory providers that Hermes Agent supports.

**31:39** · And what happens is that every single provider works differently.

**31:44** · But all of these providers are specialized in providing intelligence or memory for agents.

**31:52** · And what they do is they basically do it in different ways.

**31:56** · For example, I believe that it is Mem0, which uses similarity search or something like that.

**32:02** · Honcho does differently.

**32:04** · SuperMemory requires you to send the entire history of your conversation after every turn for it to store it.

**32:12** · And then it uses a language model, if I remember correctly, to actually extract the right memory from it.

**32:19** · We can actually do a dedicated video on this external memory systems because I mean this would be going into too much detail for an architecture on Hermes And most people actually do not enable this external memory anyways But I do recommend that you do it There are a bunch of external memory providers that are supported that are actually free.

**32:43** · And that will, of course, improve a lot the way that Hermes actually learns from you.

**32:48** · So very, very important to do that.

**32:51** · So that's for external memory.

**32:53** · And just for the record, when external memory is set up, it will query that external memory on every second message.

**33:03** · Okay?

**33:04** · Not on every second message.

**33:05** · So after the first message.

**33:07** · Okay?

**33:08** · So after the first message.

**33:11** · And what happens is that, for example, let's suppose that you start a conversation about a new feature or a new workflow that you're starting.

**33:20** · and you start a conversation, the LLM responds to you and after that first message, you will not have queried the database.

**33:29** · I mean, before that first message.

**33:30** · But after that first message, once the agent already knows what you are talking about, after it has already responded, it will query the database, I mean, the external memory, trying to guess what your next question is going to be about.

**33:44** · It's basically kind of like what a human does when you ask a question and they just respond and then at the same time they're thinking about the previous conversations that they had about this in the past.

**33:54** · And then if they remember something using these external memories, it will come in the following messages.

**34:01** · So something important to know about.

**34:03** · So in the future, if you're talking with Hermes and on the first try it doesn't remember something and you have external memory set up, you can just on the first message describe what you're trying to remember and then have a follow-up message asking more about it, and it will have queried the external memory system.

**34:23** · And yeah, maybe we can later make a ranking of these external memory systems because they're very different.

**34:29** · Some of them work with enriched LLM queries.

**34:32** · Some of them work with semantic search, et cetera.

**34:35** · So that is for external for memory in Hermes.

### Cron jobs

**34:39** · All right.

**34:40** · So as you can see, we have covered quite a bit.

**34:42** · Now let's talk about something that is also very important and very characteristic of this kind of events, which are the cron jobs.

**34:52** · And cron jobs are very straightforward If you have worked with servers before you probably know they usually a system process that runs every minute that pulls whatever tasks were scheduled for that particular minute and just executes them whenever that minute arrives That's basically what happens.

**35:12** · And Hermes is pretty much the same thing.

**35:15** · Now, for the record, cron on Hermes is not tied to the server cron process.

**35:21** · In Hermes, the cron process is its own loop that runs every minute.

**35:25** · And every minute, it runs a function called tick, like this.

**35:30** · So it ticks every minute.

**35:34** · and it pulls the list of jobs that you have scheduled in your cron jobs and actually executes them on that spot.

**35:44** · And before I go any further, just in case you don't know what cron jobs are in Hermes, cron jobs are what allows you to tell your Hermes agent things like, okay, so every morning send me an email with the latest news on AI.

**36:04** · or every day send an email or send a message on Slack to my community telling them about the new developments in AI, or every Friday send an email to my boss telling them about this.

**36:18** · So it basically allows you to automate some tasks for Hermes to do on a very specific moment, and this runs continuously every week or every day or every month, etc.

**36:29** · And what happens is that there is this tick function that runs every minute and checks if there are any tasks scheduled for that particular minute.

**36:40** · And this is actually where it becomes a little tricky, especially on the documentation side, because the documentation says that the cron jobs are stored in SQLite.

**36:53** · But in my analysis, I did not find any cron jobs in my SQLite database.

**36:59** · actually and the code also doesn't seem to pull them from SQLite what actually happens is that the cron jobs are stored as plain json okay so there is a json file let me actually tell you exactly where it is.

**37:16** · So inside dot Hermes slash cron, there is a jobs dot JSON And this one right here is where all the cron jobs are listed with their prompts and what it should do, et cetera, so that Hermes checks this JSON file every time that it ticks and it figures out if it has to run a job or not.

**37:49** · And then after that, or after you update a cron job, it is updated right here.

**37:56** · And also inside the cron directory, there is an output directory where you will find a bunch of job ID directories.

**38:07** · And inside each job ID, you will have each run, each run that, I mean, the markdown file of all your runs that have happened for this particular job.

**38:22** · so basically that's all that happens a very straightforward function that runs in loop every minute and every minute it checks your jobs.json file to see if there are jobs to be run on that at that moment if there are it executes them and then stores the result in run.md i mean in your markdown file for that particular run now something important to notice right here, I mean, just kind of a trivia, Cron does not automatically send you a message on Telegram or whatever you want. It will send you a message on your home messaging platform.

**39:04** · So when you're setting up your gateway, so for example, with Telegram or with Discord or with Slack, it will ask you if you want that particular gateway, like for example, in Telegram, it will ask you if you want your particular user ID to be your home for that gateway. And what will happen is that whenever you run a cron job, it will deliver the notification on your home, on your home integration or your home messaging app. And that's what happens. So cron does not use the send message function or send message tool.

**39:37** · It will automatically send you a notification message on the system, not the agent calling a send message tool.

**39:51** · And that's basically all there is about Hermes.

**39:54** · I mean, there is, of course, a lot more, but this we have covered quite a bit already.

**39:58** · And I figured that this is a very good high level overview of the whole thing.

**40:01** · I hope that this has been useful.

**40:04** · I hope that this will help you build better agents or better claws, such as Hermes or OpenClaw, etc.

**40:10** · We can do more architecture overviews later if you're interested, if you like the format and the concept.

**40:16** · Please let me know if you have any questions and if you would like to see more videos like this here in the channel.

**40:21** · Thank you.

**40:22** · Thanks a lot for being here and for watching.

**40:23** · And I will see you in the next one.