---
layout: post
title:  "Introducing: The Worst Possible AI Server"
date:   2026-12-10 13:34:00
categories: blog
thumbnail: /assets/blog/ai-server/intro-thumb.jpg
---

<iframe title="Introducing: The Worst Possible AI Server" src="https://peertube.org/videos/embed/x9W3SFvWG5D1gJAaegjm6e" allow="fullscreen" sandbox="allow-same-origin allow-scripts allow-popups allow-forms" style="border: 0; width: 100%; aspect-ratio: 16 / 9;"></iframe>

The Worst Possible AI server is something that I've been tinkering away on for a while now. It cost about £250 in used parts from ebay, and it can do a suprisingly useful amount of stuff.

This post is an overview of the project, and my motivations for doing it at all. There's a [companion build log]({% post_url 2026-12-10-worst-possible-ai-server-build %}) if you're interested in the technical details.

> If you're here because you're interested in running AI/LLMs on your own computer, but you don't really care about the details of building a whole server, the short answer is: one of [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/) will do the job for you. LM Studio is the more user-friendly option if you're new to all of this, Ollama is the more powerful option. Both will run on a computer that's been made within the last 4 or 5 years or so, although you'll need a graphics chip (GPU) with at least 8MB of memory. Ideally more to run most AI models at a usable speed.
{: .note}

Why build a terrible AI server at all? Well, there's a few reasons.

First: It'd be fair to say that AI is not a controversy-free technology. And one of the most heated controversies right now is the massive datacentre build-out we're seeing, all over the world. Providing AI services at scale needs an enormous amount of computing power, and those computers need to live somewhere. There's been a lot of [backlash](https://www.bbc.co.uk/news/articles/cv986j48l66ko) from the people already living at datacentre locations, concerned about the disruption caused by their construction, the drain they make on local water and electricity supplies, noise, pollution, and so on. There's even been some [reporting](https://www.404media.co/american-voters-overwhelmingly-reject-ai-data-centers/?googsrc=ai-uk) on the recent midterm elections in the US that claims that data centres were a decisive issue for many voters.

The thing is: giant, centralised data centres aren't the only way of running AI processes. For a few years now, there's been a lot of people working to make it possible to run AI models locally - where local usually means on a computer near to you, that you own yourself. 

And that is very cool and interesting, but I've noticed that even in these communities, who care about running AI on their own hardware, there's a tendency to want to build the most powerful systems possible. Certainly a lot of stuff I've seen about running local AI has been centred on expensive hardware: things like Apple's Mac Mini - a £900 computer, or Mac Studio, which starts at £2500. NVIDIA make a [desktop workstation](https://www.nvidia.com/en-gb/products/workstations/dgx-spark/) that starts at around US$7000, and even people building their own rigs tend to fill them with as many high-end GPUs as they can. 

This is fair enough - in many cases, folks are trying to get the best performance they can, to see how close they can get to the level of power provided by the big guys. But it does tend to put this kind of experimentation and self-direction out of reach of most people. I don't know about you, but I definitely don't have a few grand lying around to spend on computers.

But here's another thing: a lot of everyday use of AI systems isn't the high-end stuff. It's using them as a smarter search engine, helping to find things online, or using them to work through a quick idea, or technical query. You don't need mammoth amounts of computing power for that.

The Worst Possible AI server is my attempt to answer all of this. It can be built pretty cheaply, from used parts - which also contributes to a circular economy, keeping things out of landfill. And because it's built from used parts, you're not trying to buy new hardware in a market that is currently pretty crazy. It can run capable enough models to meet everyday uses, without needing a giant datacentre in your neighbourhood, or handing over your data to tech giants whose motives you may not share. 

Sometimes you don't need hyperscale. Sometimes, you need just enough compute for your home, or street, or building. A friend of mine described it as an "AI smallholding", which I love. 

In the video version of this post, I show a demo of [Open WebUI](https://openwebui.com/) for some basic chat and web search cases, and I've also had some success running [OpenCode](https://opencode.ai/) on the rig for code assistance / vibecoding, [nanobot](https://nanobot.wiki/) for personal assistance, and [Kokoro](https://github.com/hexgrad/kokoro) and [WhisperX](https://github.com/m-bain/whisperx) for speaking and transcribing speech.

I've put a detailed build log [here]({% post_url 2026-12-10-worst-possible-ai-server-build %}) if you'd like to try building one yourself, and there's a demo of it in use in the [video version of this post](https://peertube.org/w/x9W3SFvWG5D1gJAaegjm6e). As I continue to chip away on the project, my aim is to publish full how-to guides, along with workshop material. I'd love to see just-good-enough AI servers popping up all over the place, serving groups of friends, households, community projects. People taking the means of access to technology into their own hands. I'm not the only one, either: my pal (and occasional co-conspirator) Wesley Goatley is [scratching at a similar set of ideas](https://www.instagram.com/p/Det7_VqFyEm), and I was interested to see artist Simon Wilkinson of BRiGHTBLACK talk about [self-hosted AI for artists recently](https://brightblack.substack.com/p/punk-ai?r=4ifp3&utm_source=notes-share-action&utm_medium=web), along with a vision of a decentralised network of DIY AI services, run by its users.

And then, given that low-end also means low-power, I'm going to see if I can run the whole thing off solar :)
