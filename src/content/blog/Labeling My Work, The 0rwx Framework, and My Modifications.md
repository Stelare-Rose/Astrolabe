---
type: astrolabe
title: Labeling My Work, The 0rwx Framework, and My Modifications
description: A short article regarding how I personally use the 0rwx framework
publish: 2026-11-27
slug: labeling-my-work
tags:
draft: false
topics:
  - AI
  - Opinion
---
# tl;dr
> I add 2 new categories as sub-categories of AI:W under [0rwx](https://0rwx.com).  
> AI:W (Utility): AI wrote non-essential parts of this project (e.g. Boilerplate, Tests)  
> AI:W (Core): AI wrote at least some essential, core logic of this project  
> "Essential" is defined as core logic. "If I had written it myself, would the project be the same?". Yes? Utility. No? Core.  

As for why I've decided to make this distinction, read further into this blog post.

> This article is [AI:0](https://0rwx.com), I did not use AI during any part of the process, including research.
## 0rwx
0rwx is a framework developed by [Namtao Productions](https://www.namtao.com/nb/) (Who produces [No Boilerplate](https://www.youtube.com/c/NoBoilerplate)). The framework's goal is to be able to label our work in relation to the usage of AI within that work, according to the permission structure of Unix's rwx permission structure. In general, the framework itself does a really good job in categorizing AI-use in projects, and for myself it's also caused me to use less AI in general (with the goal of using a lower-permissive AI label)[^1]. Personally, I now strive to have my projects be AI:R or AI:0. This also means starting to refactor projects such as [Atelier-Magnolia](https://magnolia.starrytea.cc) to make them fall under AI:R instead of AI:W.[^2]

## I want more labels
If there's one place I feel like the framework doesn't fit my needs, it's the write-permissive section. AI:W simply covers too much for me, both personally and as a communicative tool.[^3] Personally, I feel AI:W covers way too much, from "I used it to generate a test" to "I generated some of the core logic with AI". This I think is best illustrated in my work with Horologium and Magnolia. At the time of writing, they're both AI:W, but Horologium has significantly less AI-written code compared to Magnolia, and I'd say that I'd trust Horologium as a project to give to my friends, but I wouldn't trust Magnolia the same way. Other than that, personally, it's also blurred the lines for me. There's this urge that "Well, it's still AI:W", and end up using more AI, since in my head I've already labeled it as AI:W. In other words, there's also a sense of "How much AI I've explicitly accepted in this project".

## Utility and Core split
Personally, I've decided to split my AI:W usage into 2, "Utility" and "Core". An example follows

| AI Usage                                                                                   | Reasoning                                        |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------ |
| [AI:W](https://0rwx.com) ([Core](http://astrolabe.starrytea.cc/blog/labeling-my-work/))    | I've used AI to write core parts of the logic    |
| [AI:W](https://0rwx.com) ([Utility](http://astrolabe.starrytea.cc/blog/labeling-my-work/)) | I've used AI to write non-core parts of the code |

Note that neither of these usages are my ideal usage scheme. I target myself to be in AI:R personally, but it also gives both a way to communicate to others, and a way to communicate to myself, how much I'm willing to use AI in a certain project. This is again useful because it lets me stop myself from using more AI later, establishing a contract that AI usage can only go down, from AI:W Core to Utility to eventually AI:R.

As for why these specific labels, I think there's a significant difference between AI usage to write core parts of your code (note that we're talking in the context of AI:W, so all these are assuming you're just using AI as a "faster keyboard" in a way) and AI usage to write non-core parts of your code. For example, most of the components in Magnolia was written by AI, but only the tests were written by AI in Eridanus. This is also my way of communicating a "Yes I used AI, but the project itself is probably reliable".

## Labeling Conventions
To ensure compatibility with the 0rwx framework itself, I've decided to label it according to the example above. This lets me link the 0rwx label to the 0rwx website, and then for the AI:W labels, I'll have a link to this blog post explaining the difference. This means for people who don't care, they can simply see the AI:W label and understand "This project had AI write a portion of it". People who are curious can simply read (and get linked to) this post (hi!).

I don't really think everyone should use this personal framework of mine. It's one of those things where I've simply noticed a weird quirk in my thinking, and something I thought I'd fix with a simple blog post and a simple additional label. Feel free to adopt it though, I have no qualms about people using it at all.

## Author's Notes
I promise the Nix post is next, I just wanted to get this out to have a proper AI-marking framework. That is all.
[^1]: In the video, it's actually stated that the labels aren't meant to be a "virtue-signalling" mark, however I personally still find more pride from claiming AI:R or AI:0 over AI:X projects. Perhaps this reflects an internal bias of mine.

[^2]: It's my personal view that these labels are both attached to projects and can change as the project matures. For example, a project that initially has AI-written code that's been rewritten completely by hand would fall under AI:R in my view.

[^3]: After thinking about it, I think it might be the case that everyone has their own version of this- "I'm actually doing x, not y!", which is why I'm not replacing AI:W, but adding a supplementary label for my own purposes.
