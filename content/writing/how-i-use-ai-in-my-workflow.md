+++
title = 'How I use AI in Software Development'
date = 2026-12-05T00:00:00Z
draft = true
+++
Over the last few months, I've had some time to experiment with agent-driven
software development and develop some opinions of how this technology could be
used, which I want to share. I think that there's a place for AI/LLMs such as Codex in
coding and software engineering, but I believe that there are five key
principles that us software developers would benefit from remembering and
following:

## Avoid the trap of "tokenmaxxing"

For those of us who are not chronically online, "Tokenmaxxing" is a term which
describes "the practice of incentivizing employees to maximize their AI token
usage". Companies were encouraging tokenmaxxing and began using it as a measure
of employment productivity simply by how many tokens they were using per day.
Sound familiar? It's just LOC (lines of code) with a fresh coat of paint on it.
The problem here is that if we're burning tokens just for the sake of burning
tokens, what are we acomplishing? I think a better mentality is being
intentional with where we use agents by being concise, direct, and
scope-limiting what we want the agent to do.

##  One agent at a time is plenty

Going along with my first point, this entire idea of "2,000 agents running
concurrently" is so annoying because there's no real way you actually know what
is being done. Most software still operates on a ownership model, meaning that
if you submitted code, you're responsible for it. Now if you're leading a team
of 2,000 computer programs, do you really want to be taking responsibility for
all of them? You don't need 500 agents on your coding project, one agent is
enough because then you can utilize it like a "pair programmer" where you write
code and it helps review it, or vice versa. I find that much more helpful in my
solo dev work than any potential code generation from hundreds of these agents.

## Best practices still apply even in the age of agents.

Just because GPT-6.2 can one-shot your entire project that you want made doesn't
mean anything if you don't follow best practices. You're still the one in
charge, and should be writing the specsheet, tests, etc. You should be leading
the agent, not the other way around. The second you surrender the decision
making to an agent, you've lost the point of using these tools to assist you and
instead it becomes a crutch.

##  Stick to what you understand, unless you don't want to ship production grade.

This can be applied to both programming concepts as well as programming
languages. If you don't know how to write Rust, you shouldn't just use an agent
to write a backend in Rust just because it's memory safe, because you have no
idea how that language works or if the code even is valid.

## Automate tedium, not cognition.

The fifth point has been Cal Newport's rallying cry for how people should use
LLMs since the beginning, and I 100% agree with him. If you're using a computer
program to replace cognitive load (and by that I mean you're using AI to replace
the actual hard decisions that you have to make), then you're not doing anything
except being a proxy for the computer program and making sure it doesn't blow
up. Be intentional, you can use technology to build but the intention matters.

In my personal workflow with AI, I typically have neovim open with the file I'm
working on in one pane of my multiplexer, and OMP (Oh-My-Pi) as my coding agent
open in another pane. Typically I'll be writing the framework, wiring up a basic
form of what I want, then I'll begin utilizing the agent to help poke holes in
my code logic, analyze areas where I could optimize and improve the code, and
even implement some feature that I might have forgotten about but is a simple
code change. The key here is that I'm the one leading it, and more importantly
I'm the one who's still calling the shots and making the coding decisions. I
don't just stop writing code, I continue to write code and use the tools at my
discression in order to build/ship faster while still understanding.
