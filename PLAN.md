# Small model first

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Use a small fast world model or reflex for easy moments and call the large slow one only when it is unsure or wrong.

## Has anyone done it?
Only in papers. Papers already let a fast path act and call the costly world model only when needed, but after five more searches I still found no company selling a switch or fallback between small and large world models.

## What is still missing
A tool that works across different makers' world models, learns from the next real camera frame which one to trust, and beats one well-tuned small model on real robots. I found no buyer asking for it. I opened Reactor's posts on DreamZero and on its automatic tuning tool, and neither mentions switching between small and large models. I could not confirm how Chinese carmakers trigger any slow planning model; one search returned only papers. Galbot's home page lists a large and a small model but does not say how they hand over.

## The simplest thing people would do instead
Use one small or shrunken model everywhere, or a fixed schedule or hand-written rule such as ordinary motion planning in free space and a learned controller only at contact.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
