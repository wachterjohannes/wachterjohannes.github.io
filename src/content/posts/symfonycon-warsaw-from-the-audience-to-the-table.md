---
title: "SymfonyCon Warsaw: from the audience to the table"
description: "A year after watching SymfonyCon Amsterdam from the audience, I spent Warsaw on stage, in a core team Q&A and at the table where the next steps were discussed. What changed, and what worries me."
pubDate: 2026-12-09
category: "// PERSONAL"
readingTime: "6 min"
heroImage: "/images/posts/symfonycon-warsaw-from-the-audience-to-the-table-header.png"
heroAlt: "Title card: Warsaw. From the audience to the table, one year after Amsterdam. A terminal card lists talk on Friday and hackday on Saturday."
tags: [symfony, ai, conference]
draft: false
---

*By Johannes Wachter, Sulu core developer and Symfony AI core team member.*

On Thursday the Symfony core team stood on stage in Warsaw and answered questions from the room. One of them was about skills: are there plans to share the guardrails, skills and best practices for working with LLMs? Fabien Potencier and Nicolas Grekas answered first. Then the microphone came to me, and I said what I could. The first skills already live in my own [symfony-skills](https://github.com/wachterjohannes/symfony-skills) repository, and only there for now. We are working on more, and we need help from the community. The man who asked found me in the hallway afterwards. The next day he sat in the audience of my talk.

A year ago I would have watched that Q&A from a seat in the room. This time I was one of the people answering, and it was the first time I did that as a core team member. What stays with me is how unremarkable it felt. Nobody seemed surprised that I took the microphone on this topic, nobody talked over me, and during the session one of the others walked over to add two remarks. The people up there maintain things that many others use every day, mostly for free. Being counted among them still feels slightly unreal.

## On stage

That Thursday also had me on the main stage, introducing speakers. Robin Chalas was the first, and we already work together on the OAuth bundle. Chris Hertel followed, and the minute before his talk went to a thank you for the last year. He took it with quiet grace, then walked onto the stage. One of the other speakers was nervous before going on, and a few calm words helped a little.

My own talk was on Friday. My voice was already hoarse, so the first session of the day went to rest and a last run-through. Mathieu Santostefano gave me a warm introduction, and it was clear he had read up on who I am. Then came the jumping jacks, my children's answer to the question of how to break the ice. It's the moment with the most adrenaline and the least memory, so what the room did is a blank. Kevin Bond took a photo from the audience, and it looks funny enough.

![Johannes mid jumping jack on the SymfonyCon Warsaw stage, the Symfony Mate title slide behind him.](/images/posts/symfonycon-warsaw-jumping-jacks.jpg)

I had also tested whether a hoarse voice gets better when you shout at each other in a bar for two evenings. The short version of my study: no.

The talk was titled *Symfony Mate: From Hallway Idea to Daily Driver*, and it told the year in a few stops. The hallway in Amsterdam, a prototype on the way home, the first release of Symfony AI with Mate inside, the presentation in Berlin, 100,000 installs a month later, and more than 800,000 now. Those are installs, not users. [Mate](https://github.com/symfony/ai-mate) hands an agent what the profiler, the logs and the container already know, so that it does not have to guess from source files what the last request did.

The part that was most fun to tell was a measurement. My assumption had always been that the MCP server made Mate useful, so I built a small lab: two Symfony apps, a small model, and one question, does the agent use Mate at all. With the server it rarely did. With a plain CLI it never did. That was a visibility problem, not a transport problem. Once skills told the agent that the CLI exists, it used it in every run of the easy task, and in the harder one more often than it had used the server. One model family and a few runs are a pattern and not a proof, but it was enough to remove the MCP server in Mate 0.13. The talk closed with three lessons: measure, make your tools visible, and be ready to delete your own code. One more thing went in at the end, a podcast about the people behind the code, *Friends with Commits*, which starts in January.

## The hallway

The conference was smaller than in earlier years, and the hallway felt fuller because of it. People asked about the talk, about skills, about how Symfony can work better with agents. Commerce Weavers filmed a short vlog with me in a quiet corner about what Sulu is doing right now. There were a lot of conversations with people I have known for years and mostly only see at these conferences, among them Bernhard, Oskar, Kevin, Chris and Nicolas. It feels like a class reunion: you know most of the people, you talk to the same ones, and there's still a new idea every time.

On Friday afternoon the winners of the Symfony AI and MCP hackathon were announced on the big stage, and that job landed on me. It was not planned either, and it was a big pleasure. The results get their own short piece.

## At the table

On Saturday, at the hackday, Nicolas, Chris, Oskar and I ended up at one table early in the morning, talking about what comes next. A year ago I waited to hear what the people at the front decide. Now I was standing at that table, with my own ideas in the discussion. We talked about skills for Symfony, about making Symfony agent readable, about whether Mate is more than a CLI, about what it takes to get Symfony AI to 1.0, and about a few wild ideas for a future where agents do most of the coding.

Robin and I also talked about the profiler. Nothing is decided, just ideas bouncing between two heads. The profiler depends heavily on the HttpKernel, and he wants to build something new that is not tied to the request, an inspector. My idea was a profile for every run, which Mate could use directly. Built from scratch, it could be agent readable, and not only for development but for production as well. I've no idea where the time for this comes from. It would come out of my free time, like most of what I do in Symfony AI.

My commits normally happen between bedtime and bedtime, so the list and I have a long relationship ahead.

## What worries me

The people who were not there. Earlier conferences drew noticeably more people, and you can tell in the conversations. In the years before, the world still felt in order and the hallway talked about code. In Warsaw it was more about tokens and big concepts. The people who came were enthusiastic and afraid at the same time, many of them for their jobs, and I recognised myself in that. I use agents every day and I am fascinated by what they make possible, so I am inside this change too. What I don't know is how long conferences, and the community around them, can afford to shrink. I would like to hear how others see that.

The list for the next weeks is concrete: Symfony AI to 1.0 so that we can collect feedback, then skills for Symfony, and over the holidays I am thinking about starting the inspector, in between some time off. The next SymfonyCon was announced for Rotterdam. I don't know yet whether I can be there, but I hope so.
