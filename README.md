# Make It Fast

> WeCode Coding Club · Challenge #4 · Performance

## The story

The club keeps a log of every check-in at its events: who came, to which event, and when. A small Python script turns this log into a report: how many events each member visited, and the busiest event of each month.

The script gives the right answer. But with one million check-ins it takes minutes. The club wants the report in a few seconds.

The script, a tool that makes the test data and a benchmark script will be added to this repository when the challenge opens.

## Your mission

Make the script as fast as you can. The report must stay **exactly the same**, character for character.

## Rules

- This is a **solo** challenge. You work alone, in a private copy of this repository. We will show how when the challenge opens.
- Python standard library only: no extra packages.
- The benchmark script decides. It measures the time and checks that your report is the same as the original one.
- Don't share your solution before the review.

## What you hand in

- your faster script
- the benchmark result on your computer, before and after
- a short note: what was slow, and why your version is faster

At the review, we run every script on the same computer and make a leaderboard. You explain why your version is faster.

## What you will learn

- **Code:** measuring before you change code (profiling), choosing the right data structure, why some code gets slow when the data grows (Big O)
- **Beyond code:** making something better without breaking it

## Tools

Python with `time` and `cProfile`. Everything is free.
