# What was found: Small model first

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Only in papers.

## Signs anyone wants it
The cost pain is real but indirect. The V-JEPA 2 paper reports 16 seconds of planning per action for its own model and 4 minutes with Cosmos (https://arxiv.org/html/2506.09985v1). KIWI measured 630 ms per chunk with imagining always on against 226 ms with it off (https://arxiv.org/html/2612.08995). No buyer was found asking for a router between world models.

## Who might pay
Possibly companies hosting live world models (for example Reactor) and robot teams running large world-action models. This is a guess; no buyer was found.

## What the second check changed
The status stays the same. I added a closer match the first answer missed: a July 2026 Carnegie Mellon thesis (ForesightIL) in which a robot acts on its fast controller and sends only the uncertain steps to full planning with a world model. I also added an April 2026 paper pairing a small and a large video model. Two of the first answer's 'same' matches are really 'near'. Promise stays at 2: the measured gains are modest. In KIWI, choosing when to imagine scored 68.20%, against 65.76% for random and 66.14% for fixed-interval switching.

## Closest matches
- [Imagining Before Acting (ForesightIL), Carnegie Mellon master's thesis by Hengkai Pan](https://publications.ri.cmu.edu/imagining-before-acting-learning-and-using-world-models-for-robot-manipulation) (paper, same): A robot's fast learned controller proposes moves, and a small check predicts when the world model will be wrong and sends only those steps to full planning; the author reports the same results as always planning at about half the planning rate and up to twice lower cost, on four simulated suites and two real-robot tasks.
- [Speculative Decoding for Autoregressive Video Generation (SDVG)](https://arxiv.org/abs/2604.17397) (paper, near): A small 1.3B video model drafts each block and a quality score decides whether to keep it or have the 14B model redo it; the authors report 1.59 times faster at 98.1% of the quality. It is a video generator, not one that responds to actions.
- [Dual-Frontier: When Can an Agent Trust Its World Model?](https://arxiv.org/abs/2609.26293) (paper, near): Lets an agent act on its world model's advice only when the predicted benefit is larger than a proven limit on the model's error, and otherwise spends effort checking the model. It decides when to trust one model, not which of several to use.
- [Boston Dynamics Atlas split, described by SemiAnalysis](https://newsletter.semianalysis.com/p/a-brain-too-big-to-carry-on-device) (in house, loose): Atlas runs a smaller control model on the robot and a very large planning model in a data centre that is called every few seconds; neither is described as a world model, and the big one is not called only when the small one is unsure.
- [SpecWM: Turning Verification into Refinement for Streaming World Models](https://arxiv.org/abs/2611.26211) (paper, same): A small video world model drafts each chunk and the large one checks it, then accepts, touches up or redoes it; the authors report a 1.63 times speedup over the large model alone on one navigation benchmark.
- [KIWI: An Adaptive Robot Policy with Key-Interval World Imagination](https://arxiv.org/abs/2612.08995) (paper, same): One robot model decides for each short stretch of motion whether to imagine the future or act directly; it scored 68.20% against 67.23% for always imagining and 64.70% for never imagining, with 55% less added delay than always imagining.
- [Adaptive Dynamics Orchestration for Model Predictive Control](https://arxiv.org/abs/2606.00085) (paper, near): An off-road robot keeps a library of vehicle motion models from cheap to accurate, replays its real actions through them to see which predicts well on which ground, and picks one live. These are vehicle motion models, not video or JEPA models.
- [Calibrating World Action Models: From Adaptive System 2 Takeover to Self-Evolution (JiL)](https://arxiv.org/abs/2611.30188) (paper, near): A fast world-action model estimates its own chance of success and calls a slow AI agent only when that drops, then learns from the agent's takeovers; code is public. The slow helper is an agent, not a larger world model.
- [Does Depth Survive Composition, and Can a Router Use It? Adaptive Compute in Latent World Models](https://arxiv.org/abs/2607.10203) (paper, same): Tests spending more or less computing per prediction step in a small latent world model and finds that no trained router beat a simple fixed setting when planning at equal cost, although a perfect chooser would have helped.
- [adaptive-world-model-reasoning-for-robotics (GitHub)](https://github.com/maxvell-arulraj/adaptive-world-model-reasoning-for-robotics) (open source, same): A hobby-scale simulated test where a fast language model acts and a confidence check calls the LeWM world model in risky moments; the version with the world model solved fewer one-cube scenes (52 of 57) than the fast model alone (57 of 57).

## Turned out not to match
- adaptive-world-model-reasoning-for-robotics (GitHub): marked 'same' but only 'near'. The fast part is a language model, not a small world model, and the world models on their own solved 0 of 57 one-cube scenes, so it is not a fair test of the idea.
- Does Depth Survive Composition (arXiv 2607.10203): marked 'same' but only 'near'. It varies how much of one small model is run per step; it does not choose between a small and a large model. Its negative result is still useful.

## World model companies whose pages mention it
- [Daxiao Robotics (大晓机器人, ACE Robotics)](https://www.acerobotics.com/news/282.html) (does it in house): The on-robot model finishes 76.4% of runs alone and calls a large cloud model only at difficult moments, about 1.09 times per run, finishing tasks 7.2 times faster than when the large model controls everything; the large model is a language model, not a larger world model.

## LLM companies it came from
Conifer, Experiential Labs, Mentlio, Tracer, RouterPlus, Riften, All Purpose, ThirdBrain Labs
