---
title: "Transcript — 08 TA1 - Self-Organization for Distributed Planning and Execution"
section: "08 TA1 - Self-Organization for Distributed Planning and Execution"
source: "sources/dice-transcript.txt"
video: "https://www.youtube.com/watch?v=tyJBshRQxyQ"
source_lines: "145-168"
start: "19:17"
end: "22:21"
---

# Transcript — 08 TA1 - Self-Organization for Distributed Planning and Execution

> Verbatim ASR transcript excerpt. Timestamps are from the source transcript file.

**[19:17]** evaluate them evaluate such a large collective dive in a little bit deeper into tier

**[19:23]** one u this is focused on self-organization and as I mentioned earlier distributed

**[19:32]** planning vision of information uh there are I think some candidate approaches that we have seen

**[19:41]** which could fit well into this particular TA1. But I will emphasize that in the VA as well as in the presentation, the candidate approaches

**[19:50]** that I've listed are methods that already exist. And if the methods that already exist were sufficient, why would be doing this program? So uh take that

**[19:58]** as uh helping all these examples of approaches as a way to be able to explain the problem through solution which is a weird way to do things but uh

**[20:06]** sometimes it helps to give you candidate solutions which somewhat come close to solve the problem. So all the candidate approaches that I describe as I mention

**[20:13]** that I mentioned here they are just to be able to explain the problem. It's not that we believe that they are uh sufficient. It is possible that they

**[20:21]** could be extended to be able to solve the problem but definitely as they are today they have limitations. So here for example we have a distributed auctions.

**[20:29]** Um uh you could start with a process where you get a mission and then this mission gets broadcasted to some of the nodes and each node comes up with a bid

**[20:37]** saying that well this is the role and the task I could possibly do and this is the cost that I will have and then you could have iterations of messages passing through the network that will

**[20:45]** eventually conver converge and say well this is the right decomposition of the mission that different agents can possibly do and then if there's a

**[20:53]** perturbation something goes bad with the network itself or the environment has a disruption then you could have uh this auction process be restarted locally

**[21:01]** where you look at the subtask which now will fail and you do a red composition of that based on the auction. That's one

**[21:09]** approach. Obviously multi- agent reinforcement learning there's a lot of work there. Uh but it's at much smaller scale. Uh everything that we have seen currently has been less than 100 agents.

**[21:19]** If you can get to 100,000 agents using multi-agent reinforcement learning definitely it would be a promising approach. Um and then there are methods

**[21:27]** to be able to fuse information more uh robustly in presence of contrary information that could be applicable here. Consensus methods. There have been

**[21:35]** people which have taken the classical consensus approaches lifted them to LLM based agentic uh framework as well as game theoretic methods because as these

**[21:43]** models have becoming uh more and more better at reasoning they do seem to react to mechanism design.

**[21:50]** uh the way we'll look at tier one and evaluate it is across the metrics which measure scalability and adaptability. So uh the number of agents number of

**[21:59]** iterations of communication between them uh would help us measure scalability but as I mentioned earlier we need a better metric about how complex missions are

**[22:08]** and what we want is that TA1 should enable us to be able to handle those complex measures.

**[22:14]** Then we will introduce uh perturbations both externally as well as within the network and then see how quickly the

**[22:21]** network can adapt and be able to get back to its original performance. That will be the way that we will look at uh measuring adaptability.
