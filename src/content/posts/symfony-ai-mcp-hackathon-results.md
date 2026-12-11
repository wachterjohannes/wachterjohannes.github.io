---
title: "Symfony AI & MCP Hackathon: the results"
description: "78 projects, 69 judged. What the Symfony AI & MCP Hackathon produced, and the idea about agent-readable Symfony I took away from it."
pubDate: 2026-12-10
category: "// SYMFONY AI"
readingTime: "2 min"
heroImage: "/images/posts/symfony-ai-mcp-hackathon-results-header.png"
heroAlt: "Title card: The results. 78 projects, 69 judged by five jurors, and one idea worth keeping."
tags: [symfony, ai, mcp, hackathon]
skipFeatured: true
draft: false
---

*By Johannes Wachter, Sulu core developer and Symfony AI core team member.*

Seventy-eight projects were submitted to the Symfony AI & MCP Hackathon. 69 of them arrived complete, with a public repository and a 90-second video, and those 69 were judged. On Friday I announced the winners on the big stage in Warsaw and handed over the prizes. The jury explains the ranking better than I could, so here is their video:

▶ https://www.youtube.com/watch?v=3eh8IhX-XzA

My personal favorite was [Draw It If You Can](https://symfony.com/hackathon/projects/draw-it-if-you-can). It's funny, and it's a good showcase of what Symfony AI can already do.

One entry has stayed with me: [Workflow Gate](https://symfony.com/hackathon/projects/workflow-gate), the one Fabien Potencier picked for the Core Team Selection. It takes the enabled transitions of a Symfony Workflow and turns them into the tool list of the agent. They are checked again on every call, so the agent can't start an action that isn't possible at that moment. The idea builds on something Symfony already has. The evaluation that came with the entry is just as interesting: according to the video, it suggests that the project may not work much better than a plain skill.

That sits close to what I measured for my talk. Mate got used once skills told the agent about it, and the transport mattered much less than being visible. Our topic on the hackday was how to make Symfony agent readable, and I had expected that to mean new things we have to build. These two results may point at something else: part of it could be offering what Symfony already has in a form an agent can use. A workflow is a small, well defined case, so I don't know how far this carries. I would like to see it tried on something messier.

The full leaderboard, every repository and every project video are in [Chris' post](https://symfony.com/blog/symfony-ai-and-mcp-hackathon-results-and-winners?utm_source=blog&utm_campaign=symfony-ai-mcp-hackathon-results).
