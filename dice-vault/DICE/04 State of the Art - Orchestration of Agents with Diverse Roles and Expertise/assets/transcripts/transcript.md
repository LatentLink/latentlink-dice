---
title: "Transcript — 04 State of the Art - Orchestration of Agents with Diverse Roles and Expertise"
section: "04 State of the Art - Orchestration of Agents with Diverse Roles and Expertise"
source: "sources/dice-transcript.txt"
video: "https://www.youtube.com/watch?v=tyJBshRQxyQ"
source_lines: "47-62"
start: "06:25"
end: "08:34"
---

# Transcript — 04 State of the Art - Orchestration of Agents with Diverse Roles and Expertise

> Verbatim ASR transcript excerpt. Timestamps are from the source transcript file.

**[06:25]** As I mentioned earlier, the goal of DICE is to develop a team of AI agents, not to improve the single AI brain where the

**[06:34]** focus of the commercial world currently is. We do expect commercial world to create better foundation models, then be able to wrap these foundation models

**[06:43]** with roles, memory, and tools to create better agents. And then more recently as you might have uh realized both in the

**[06:52]** commercial world and in academic literature there is a growing recognition that complex tasks require multiple agents with different roles and

**[07:00]** expertise. A single agent is unable to accomplish that. One example that I have here is agent vers which is a slightly old reference but this was one of the

**[07:09]** first papers which showed that you can take a multi-agent system with really few number of agents using much smaller

**[07:18]** model to be able to out outperform frontier models with trillions of parameters.

**[07:24]** that used benchmarks from mathematical reasoning and coding. But the crux of that has been uh uh the main message that you can have multi-agentic systems

**[07:33]** beat larger single agents has been replicated across multiple different applications.

**[07:38]** Now the simplest architecture for a multi- aent system is to have single agents solve different tasks and then have an aggregation and the simplest

**[07:46]** aggregation could be that you both you can go to the next step and say that well I can have these multiple agents uh uh interact with each other through debate or through a Reddit style forum.

**[07:57]** uh if you followed the whole bold book uh fiasco that happened uh earlier this year, it was essentially an instance of this kind of debate Reddit style forum integration of multiple agents.

**[08:09]** But this centralized orchestration would work well for commercial needs where you have a workflow available. You know what roles different agents have to play and

**[08:17]** how they should interact with each other. But DOW missions which will operate in completely novel environments

**[08:25]** which could change dynamically when workflows are not available. What we need is a decentralized self-organization of AI agents that can

**[08:34]** adapt to the mission and change in environment.
