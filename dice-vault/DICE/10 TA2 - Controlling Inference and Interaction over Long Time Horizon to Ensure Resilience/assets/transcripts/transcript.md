---
title: "Transcript — 10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience"
section: "10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience"
source: "sources/dice-transcript.txt"
video: "https://www.youtube.com/watch?v=tyJBshRQxyQ"
source_lines: "185-208"
start: "24:44"
end: "27:38"
---

# Transcript — 10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience

> Verbatim ASR transcript excerpt. Timestamps are from the source transcript file.

**[24:44]** The second tier as I mentioned is going to focus on control. Uh again it's a local controller so all it has access to

**[24:51]** is the model itself the agent the single agent and u there are a bunch of candidate approaches here. uh I believe

**[25:00]** that there will be two sets of approaches. One which will deal with uh openweight models where you have access to the activations and then second which

**[25:08]** will have to deal with uh closed models where we do not have access to activations and we would require you to propose methods for both uh because it's

**[25:17]** hard to predict at this point uh the race between openw weight models and closed models where that will end.

**[25:24]** For openweight models, activation steering has been very widely studied.

**[25:28]** It's quite effective. People have shown it uh shown that you can use activation steering to jailbreak models. Uh some of that can also be used to actually

**[25:35]** control models, keep them aligned to a specific role. U there's also this whole area of being able to design memory

**[25:42]** better. The Google's work on Titan and plethora of work that has gone into coming up with hierarchy of memories that could be relevant here. uh doing better context engine could be useful.

**[25:53]** Uh looking at uncertative quantification methods for blackbox models u and uh trying to use multiple queries to

**[26:01]** determine semantic entropy all those could be relevant as different mechanisms to be able to do local control.

**[26:08]** Um there are several challenges here.

**[26:11]** Obviously we want coherence. We all know that if you interact with these agents over a longer duration and particularly if agents are interacting with other

**[26:18]** agents, they become incoherent very quickly. The variance in their performance goes up uh quite rapidly. U

**[26:26]** being able to limit that is going to be very important even for scalability and definitely for resilience. But one thing critical that I will point out here is

**[26:34]** that it is not just about being able to control these agents but also do the right trade-off between uh keeping control on their behavior uh and keeping

**[26:43]** them creative. I think that balance is going to make this a really interesting control problem. Uh most people who have a control background would realize that

**[26:51]** there are often two opposing forces which makes controller design really interesting. So here I think creativity and uh controlling the behavior to align

**[27:00]** with the mission those two are the objectives that should make controller design interesting. We want to make sure that we don't design controllers which

**[27:09]** force the agent to always pick the same choice given the context. Uh we wanted to be capable of coming up with diverse courses of action because many

**[27:17]** applications might actually benefit strongly from that.

**[27:22]** Again in terms of metric what we're going to look here would be that u uh we want to see whether we can maintain coherence over a longer duration. So how

**[27:30]** many turns of interaction each agent can have without losing coherence uh first in benign setting and then we will try to excite them through adversarial

**[27:38]** perturbations and see whether we can still sustain uh these models to remain coherent.
