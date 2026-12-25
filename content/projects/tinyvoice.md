+++
title = 'TinyVoice'
date = 2026-12-13T00:00:00Z
draft = true
description = 'A lightweight voice dictation application utilizing machine learning models'
status = 'active'
+++
TinyVoice was a project I did over the weekend as I was frusturated with the
current options available for ML assisted voice dictation. The two major ones
which were available are WisprFlow and Granola, but both had things I didn't
like. Not only are both proprietary, but they both are trying to focus more on
doing meeting notes so they're not even fully designed for voice dictation.

What about the open source options available? Well the most popular one is
FluidVoice, and I really wanted to give it a shot but my goodness. How much bulk
can one dictation app have? Apparently the answer is all of it, the application
was a slow, buggy mess on my laptop with so many additional effects which
weren't necessary I was getting a headache just from it.

Luckily for me, since FluidVoice is open-source I was able to take a peek under
the hood. The entire application is written in Swift, including the CLI so it's
only compatible with Macs, while all FluidVoice does is wrap whisper.cpp (and an
open-source voice transcriber model) in a flashy UI in order to compete with
WhisprFlow.

Perfect, now I know what I need to do.

My strategy to build my own version of FluidVoice would entail the following:
1) Port the core from Swift to Go so I can build a Linux binary in the future.
2) Reduce the entire UI to a single applet which lives in the menu bar.
3) Multilanguage support as I'm bilingual (we can use a multilingual variant of
Wisper for this).
4) Simplicity is beautiful, reduce as much code as possible (the port to Go
helps massively as with Go we can remove any additional packages or dependencies
for the CLI).

I won't lie, I wasn't about to go through 100k+ lines of Swift code to port the
core and CLI to go, but GPT-6.3-Astra had just released and I wanted an excuse
to play around with it. So the port was performed using a LLM, and when it was
done I was shocked by how much code reduction there was. The core went from
approximately 115,000 lines of Swift code, to 804 linus of Go, *INCLUDING* the
command line interface. The binary also shrunk from 80 MiB for FluidVoice to
2.1MiB for TinyVoice, excluding the model.

For the UI, I only care for voice dictation so I knew I could reduce everything
to a small applet that sits in my menu bar with selectors for language, model,
microphone, a way to set a custom shortcut, and a toggle for recording mode (so
I wouldn't have to hold down my shortcut while dictating). Now, I don't know the
first thing about Swift code, but since there was no "real" UI, I felt okay
letting Codex handle the basic UI. Yet again, reducing the codebase even more as
the Swift applet is only 801 lines of Swift, while maintaining full
functionality. The applet also allows one to select a custom model if they
prefer to use a different model for their dictation (such as a more powerful Mac
than my base model MacBook Air).

Finally, despite all the optimizations which already ran I did decide to have an
AI review for optimizations one more time just to see if any other optimizations
were possible.
