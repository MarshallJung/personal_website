---
title: "A Jagged Frontier"
slug: "2026-11-30-a-jagged-frontier"
date: "2026-11-30"
description: "This week’s newsletter centers on a theme: AI capabilities and the jagged frontier. In certain spaces, AI has proven to reach what most would call super intelligence, while still lagging woefully behind in others..."
coverImage: "/images/blog/2026-11-30-a-jagged-frontier/image-01.png"
tags: ["Reasoning Models & RL","AI Coding & Developer Tools","Enterprise AI Adoption & ROI"]
readTime: "4 min read"
---

![Figure](/images/blog/2026-11-30-a-jagged-frontier/image-01.png)

### A Jagged Frontier

This week’s newsletter centers on a theme: AI capabilities and the jagged frontier. In certain spaces, AI has proven to reach what most would call super intelligence, while still lagging woefully behind in others. But that is changing. To see why we will look at some news from this past week, along with a couple of projects I built in just a day to demonstrate what AI tools can do in the hands of curious, creative AI natives.

### Math Problems

If you follow the bleeding edge of AI, you have likely heard that a mathematician (Levant Alpoge) recently claimed (I *think* fully verified at this point) to solve the Riemann hypothesis using Anthropic’s AI models. This comes right on the heels of OpenAI's solution to Navier-Stokes a couple of months ago.

AI clearly shows real promise in mathematics, especially directly through programming code. As you might have already noticed, the more verifiable the field of study, the better AI seems to perform. A summary follows:

![Figure](/images/blog/2026-11-30-a-jagged-frontier/image-02.png)

Many people might wonder why proving esoteric math problems matters so much, but it really deserves our attention. With frontier AI tools, we are entering an era where problem-solving looks fundamentally different from how it did in the past. As Abhishek Saha puts it, “This is not theory-building in the usual sense. It is something much weirder and more alien. The best human mathematicians know how to build theory, painstakingly, to reach a goal. But no human brain, on its own, is capable of creating a wormhole that requires a 25,000 page long tour through existing theory with no obvious or realistic connection to the goal. But huge credit to Levent here: I think no current AI, on its own, is capable of this either.”

Solving difficult problems in fields like engineering, mathematics, life sciences, or cyber defense used to be limited by how much context a person or team could retain. Adding more data or more people often backfired, as coordinating everyone and connecting the dots became too complex. AI is fundamentally changing this dynamic. For the first time, our ability to drive discoveries and productivity is decoupled from human context limits.

Now, every piece of prior art, past research, internal decision, or unrelated breakthrough can fuel new discoveries. This applies to everything from routine enterprise cyber operations to cancer research. Agents can scan every bit of organizational data and connect entirely unrelated projects to solve tough challenges. The resulting solutions might not always be as elegant as before, but there will be far more of them. While the long-term implications remain to be seen, this will undoubtedly drive a ton of change.

Yikes…maybe not this kinda change?

![Figure](/images/blog/2026-11-30-a-jagged-frontier/image-03.png)

### Sooo…what’d I do about it?

A cornerstone of the Riemann hypothesis proof was the Lean programming language. Lean codifies mathematics so that the code will not compile unless the underlying math is correct. This offers a way to verify scientific inquiry by ensuring the programming behind an application is mathematically sound.

Some of you might remember the side project I built a couple of months ago, which analyzed race car suspension kinematics. I turned it into an app that helps track drivers diagnose car behavior and adjust their setups for better performance. A lot of calculus and algebra powers that tool, so I decided to use Lean to verify that my math is actually correct.

I will spare you the fine details here, but I wrote a separate blog post showing the math behind the app, its complexity, and several examples of how Lean verifies mathematical programming.

[https://codeandsteel.net/blog/?post=2026-11-25-paddock-kinematics-math-and-lean4-verification](https://codeandsteel.net/blog/?post=2026-11-25-paddock-kinematics-math-and-lean4-verification)

### Just Build It

One of the most frustrating things for AI natives is the slow pace of development in the average enterprise. Legal and compliance concerns are real, but too much work stalls simply because teams try to solve every problem theoretically before building anything.

If there is one thing I have learned—and will demonstrate later in this newsletter—it is that the marginal cost of software development today is essentially zero. There really is no excuse for not building a prototype.

I am certainly not the first person to take this approach. If you think hypersonic flight is so complex as to need every detail solved, this picture from Lockheed Martin's Skunk Works team illustrates the point nicely.

![Figure](/images/blog/2026-11-30-a-jagged-frontier/image-04.png)

### Speaking of a Prototype

The other night in the shower, I was thinking about a common problem in our house: picking what to watch in the evening. I thought it would be funny to build an app to solve it. After drying off, I headed downstairs, wrote out a detailed prompt of what I wanted, and pointed Gemini Neon at the task. Thirty minutes later, the prototype was ready. You can check out the GitHub here:

[https://github.com/MarshallJung/date_night_movie_app](https://github.com/MarshallJung/date_night_movie_app) - Disguise any Friday-night action thriller as a sweeping Jane Austen period romance—complete with a secret host studio, an encrypted spoiler-free share link, an interactive Regency mood quiz, an AI-painted period-drama faux poster, a dramatic velvet curtain reveal, and a Mercy Veto escape hatch for genuine costume dramas.

And try the app here: [https://the-parlor-dispatch-760186425320.us-east1.run.app/](https://the-parlor-dispatch-760186425320.us-east1.run.app/)

### What Matters

From here: [https://www.anthropic.com/research/working-with-ai](https://www.anthropic.com/research/working-with-ai)

First, the most value from AI comes from changing the organization. Second, “Give me a dashboard of actionable insights” never fails to disappoint.

![Figure](/images/blog/2026-11-30-a-jagged-frontier/image-05.png)
