---
title: "Transcript — 05 Key Limitations of SOTA MAS for DoW Applications"
section: "05 Key Limitations of SOTA MAS for DoW Applications"
source: "sources/dice-transcript.txt"
video: "https://www.youtube.com/watch?v=tyJBshRQxyQ"
source_lines: "63-92"
start: "08:38"
end: "12:30"
---

# Transcript — 05 Key Limitations of SOTA MAS for DoW Applications

> Verbatim ASR transcript excerpt. Timestamps are from the source transcript file.

**[08:38]** Now the centralized orchestration which could be centralized because of presence of workflows or it could be in terms of

**[08:45]** architecture because you have debate or some red style forum or you have a central planner. Uh all of them have

**[08:53]** three common weaknesses limitations. The first one is scalability.

**[08:59]** And let me dive a little bit deeper into what scalability means here because it's not just the number of agents because you can imagine a browsing task and you can have a million agents go and do

**[09:07]** browsing uh uh and come back and pull their uh solutions. That's not what we think as large scale mission.

**[09:16]** Defining what mission complexity metric should be that measures scalability accurately will be actually one of the research challenges in the evaluation

**[09:24]** component. But I can give you some intuition here. uh definitely the number of agents is one metric that we should

**[09:31]** require that mission to be solved by a large number of agents. The interactions between them are also going to be important. We need uh interactions which

**[09:40]** are more denser. Uh it's not that they go and work independently and then they just pull their solutions back. But there could be other uh metrics here as

**[09:49]** well. You could take the mission create a task graph out of it look at values of that and then start looking at diameter of the graph and so on. And you could

**[09:56]** define metrics on mission that way. But uh for now uh in literature what people have done is that they have just looked

**[10:04]** at basically the number of agents and interactions. And what you will see here in the first plot on the uh your left u

**[10:13]** there are different foundation models with different orchestration frameworks to be able to create these multi-agentic systems. And across them what you will

**[10:21]** notice is that as the number of agents grows as the complexity of the task grows uh the benefit of using

**[10:28]** multi-agentic systems the performance of multi-agentic systems actually deteriorates that's across different foundation models across different

**[10:35]** orchestration frameworks and the current limit I would say would be something around 50 to 100 depending on what exactly is the task that you're looking at.

**[10:44]** DICE, as you will notice later, is trying to go four orders of magnitude beyond the current state-of-the-art by the end of the program.

**[10:54]** That's scalability, which is limited for currently multi current multi-agent systems. The second has to do with adaptability. So, as I mentioned

**[11:01]** earlier, whenever you have a workflow, you know what role to assign to different agents. You can put them all together in the right order. The

**[11:09]** interactions are pre-programmed. Uh so when you have structured tasks with workflow typically you see a gain with

**[11:16]** multi-agentic systems and here in the middle part what you will see is that for financial analyst tasks where you know what the usual uh workflow is you

**[11:25]** see something around 80 81% improvement when you use multi-agentic systems but when you have unstructured tasks uh

**[11:32]** Minecraft any kind of game environment that is evolving then actually using multiple agents becomes much worse and the reason is obvious if you think about

**[11:41]** because the overhead of coordination takes away the advantage that you have now multiple agents.

**[11:47]** And then we've also noticed that if you have multiple agents, if you compromise one agent, then very quickly that agent can actually end up infecting every

**[11:56]** other agent in the network. And the rightmost plot uh shows you that that you start with one agent infected and as the agents become larger rapidly, as the

**[12:05]** multi-agent system becomes larger, very rapidly this infection spreads and more and more agents get compromised. And these limitations are not fleeting

**[12:13]** weaknesses that can go away just through engineering. They are backed by fundamental limitations of the way we train these models, the way we build

**[12:22]** these agents and how we organize them into multi-agentic systems. And that's why DICE as a fundamental research program is looking for foundationally

**[12:30]** new methods to be able to build these multi-agent systems.
