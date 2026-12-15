---
layout: post
title:  "The Worst Possible AI Server: Build log"
date:   2026-12-10 14:11:00
categories: blog
thumbnail: /assets/blog/ai-server/rig-dec26.jpg
---

I've posted [elsewhere]({% post_url 2026-12-10-worst-possible-ai-server-intro %}) about the overall aims for The Worst Possible AI Server project; in summary, I've been trying to work out how to build a cheap AI server from used parts that is just good enough to run useful models. It won't compete with AI services provided by big tech companies, but for a surprising amount of everyday use, that's just fine. 

This post concentrates on technical details of the build. You can read [the other post]({% post_url 2026-12-10-worst-possible-ai-server-intro %}) for more on the motivation.

> If you're here because you're interested in running AI/LLMs on your own computer, but you don't really care about the details of building a whole server, the short answer is: one of [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/) will do the job for you. LM Studio is the more user-friendly option if you're new to all of this, Ollama is the more powerful option. Both will run on a computer that's been made within the last 4 or 5 years or so, although you'll need a graphics chip (GPU) with at least 8GB of memory, ideally more, to run most AI models at a usable speed.
{: .note}

I'm using AI & LLM interchangeably in this post. For accuracy: this rig is focussed on running Large Language Models - LLMs.

# The current build

The current build of the server is something like its third iteration. Bear in mind that the design constraints I've set myself are to balance price of a part (which more or less correlates with age) against functionality - all the parts should be "just good enough" to carry out their function. I'm also aiming for low power consumption; more on that in time. This iteration of the rig was built for about £250GBP/$320USD in 2025 - sadly, prices on a few components have gone up since then.

## Key hardware components

### Base unit: Lenovo ThinkCentre M710q
Chosen for its energy efficiency and, crucially, M.2 slots (more on that shortly). Try to find one with at least 8GB RAM and 128GB SSD. Any smaller, and you'll have trouble running much software, or storing any models. 

Cost in 2025: £70GBP/$90USD.

### M.2 to PCIe riser: [ADT-Link R43SG](https://www.adtlink.cn/en/product/R43SG.html)
This is the bit that makes the whole thing viable. It turns out M.2 is just PCIe in a different shape, who knew? Armed with this information, we can attach a PCIe GPU to an M.2 slot using a suitable riser. 
Cheaper risers are available, and eventually I'd like to shift to using those - but I've had power delivery issues with the cheaper ones. Power is rock solid with this riser, so I'm sticking with it for now. 

Cost in 2025: £30GBP/$38USD.

### GPU power supply: Dell DA-2
Oh my god power distribution. I won't go into detail here, but power has been the most difficult and temperamental part of this project. Long story short, use one of these and the riser listed above, and you should be fine. The Lenovo + riser combination by itself can't provide nearly enough power to run an energy-hungry GPU, so you'll need an external power supply, and the DA-2 is cheap, plentiful, and has a connector that's already the right shape for powering a GPU. 

Cost in 2025: £16GBP/$20USD.

### GPU power cable
Small but essential part. This will carry power from the riser to the GPU. Make sure you get a good quality 8-pin one; as noted above, power distribution has been the most annoying thing in this whole project so far, and using a cheap cable made the GPU unreliable.

Cost in 2025: £4GBP/$5USD.

### GPU: GeForce RTX 2060 12GB
The most important component, by a long way. The rest of the system really only exists to be a "good enough" harness to support the GPU.

The trick here is to look for GPU cards which are listed as **faulty** or **not working**, where the fault is on the video port. We want cards that will power on (the fans spin), but produce flickering, or completely dead output. It's a bit of a gamble, but it does mean you can pick up a card at a steep discount - and we don't need video output to use the card to do AI computing!

I'm currently using a GeForce RTX 2060 12GB, because it's from the oldest generation of NVIDIA GPUs whose architecture is fully supported by current LLM tooling, and the 2060 is the cheapest way to get 12GB of VRAM on it. I picked 12GB because running LLMs is a memory-hungry enterprise, and the more RAM you can muster, the better. 

12GB does feel a bit like cheating, actually, given this whole thing is an exercise in trying to do as much as possible with as minimal hardware as possible - the previous iteration of the server ran a GTX 1060 with 6GB - but 12GB gives the headroom to try more out, and makes the rig considerably more useful.

Cost in 2025: £125GBP/$160USD.

## Software

This is just an overview of the daily software stack; see below for more detailed installation notes.

### Ubuntu Server
Used because I wanted to build a Linux rig, and Ubuntu is nice and easy to get running, and well-supported. A good default choice. The current rig runs version 24.04, but only because that was the LTS (long term support, most stable) version when I started the project. I don't see any reason why a more recent LTS version wouldn't be fine.

### Ollama 
This is the part that handles running LLMs on your hardware. I've read that [llama.cpp](https://github.com/ggml-org/llama.cpp) can perform better (and [vLLM](https://github.com/vllm-project/vllm) even better), but there's a configuration and maintenance cost there - Ollama more or less Just Works. 

### Open WebUI
Provides a ChatGPT-like web interface on top of Ollama. Out of the box it doesn't do much beyond a simple chat with an LLM, but it's very extensible. By enabling its web search feature, you can make it behave much more like a mainstream AI service.

# Putting it all together
You'll need a medium level of tech tinkering skills to build the server, or get a bigger AI to help. I'm describing the basic steps below; you may need to tinker and tweak as you go along, and adjust configuration settings to taste. This isn't a complete how-to guide, in other words - that'll come in time. This information should, however, get you a good distance towards a working rig.

###  1. Install Ubuntu Server on the base unit
We'll put the hardware together later. Nothing special about this - just write the Ubuntu Server ISO to a USB stick and boot it on the ThinkCentre. You'll need a monitor and keyboard connected to do this, and you may need to tweak the BIOS settings so that the machine will boot from USB.

During the install process, make sure that **remote SSH login** is enabled by installing **OpenSSH server**. This is so you can detach the keyboard and monitor and run the machine as a headless server once the install process is complete, logging in from your usual working computer.

###  2. Put the hardware together
- **Shut down** the base unit if it's not already off.
- **Flip it over** and take the cover off the M.2 slots on the **underside**. 
- Fit the **M.2 connector** on the end of the riser's ribbon cable into a **spare M.2 slot**.
- Figure out a way to have the PCIe end of the riser sit on top of the base unit. I'll leave this up to you and your spatial intelligence and what fits best in your workspace! Mine looks like [this](/assets/blog/ai-server/rig-dec26.jpg).
- Fit the **GPU card** into the PCIe slot on the riser.
- Plug **power** from the DA-2 into the power socket at the **PCIe end of the riser**. If you got the same one as me, there's a section of the power input block which is handily labelled "Dell DA-2".
- Connect the power cable from the **power out** socket on the riser to the **power in** socket on your GPU card.

That's it! You've got the hardware assembled. Now to install some software.

###  3. Install NVIDIA drivers
Power the system back on again - making the DA-2 is powered on before powering on the ThinkCentre. You should see the fans on your card spin. Log in over SSH. Installing NVIDIA drivers on Linux is infamously finicky and fraught with peril; I think it's got better recently, but be prepared to exercise some persistence. I'd recommend starting with Ubuntu's own guide [here](https://ubuntu.com/desktop/docs/en/latest/how-to/graphics/install-nvidia-drivers/) - hopefully that will Just Work. I use driver version 580 - `nvidia-driver-580` - as I've had problems with newer versions of the driver on older cards. I also use the **nonfree version**, because apparently the free version can also be glitchy on older cards.

If you run into problems, there's plenty of information online, and you can, of course, ask a bigger AI for help. It will work eventually!

When you've successfully installed the drivers, run `nvidia-smi` to check that the drivers are installed and the card is recognised.

> **Throttling the GPU for stability.** I've seen the card in this rig fail after being pushed at 100% GPU utilisation for a while, suddenly starting to output garbage characters. If you're seeing strange behaviour under sustained load too, read the [troubleshooting tip](#throttling) at the end of this post.
{: .note}

###  4. Install Ollama
This bit's easy, you can follow the [Linux guide](https://docs.ollama.com/linux) provided on [ollama.com](https://ollama.com). Once it's installed, check everything's working by running a model, e.g. `ollama run qwen3.5:9b`, then run `ollama ps` in another terminal: it should show the model running 100% on the GPU. If it says CPU, something's gone wrong with the drivers.

> **Choosing a model.**
> It can be hard to know what model to run if you're new to all of this. My shortest answer to this is: the biggest version of [qwen](https://ollama.com/library/qwen3.5) that'll fit in your GPU's VRAM. [More notes on model choice](#choosing-a-model), and what all the numbers mean, below.
{: .note}

###  5. Install Open WebUI
The [documentation](https://docs.openwebui.com/getting-started/quick-start/) lists two main methods: Docker and Python. I prefer Python, because I've found the connection to Ollama from Open WebUI to be finicky to set up when it's running through Docker. I'd also recommend running it with **uv**, per the docs.

Once it's running, you'll need to do some setup. Point your browser at the instance of Open WebUI you just set up - remember that you're setting this up on a remote machine, so if you see any URLs during the setup process containing names like `localhost` or `127.0.0.1`, you'll need to replace that with the name or network IP address of your rig. The first user account created will be the admin user.

You'll need to connect Open WebUI to Ollama. Do that by clicking your username in the bottom left of the browser window (assuming you're the admin user), then **Settings** > **AI** > **Connections**. The base URL will most likely be http://localhost:11434 (`localhost` is correct here because you're telling Open WebUI, which is running on your server, to talk to Ollama, which is also on your server).

I'd also recommend setting up Web Search in the admin settings, so that models can search the web. The setting is in **Settings** > **Capabilities** **Web Search**. I found Tavily the easiest (and most free) search engine to set up - you'll need to sign up at [Tavily's site](https://docs.tavily.com) and get an API key.

## Huge success!

Once you have these building blocks all working together, you have the basis for a complete system, congratulations! Time to start playing with it and seeing what you can do. Take a look at the video in the [introduction post]({% post_url 2026-12-10-worst-possible-ai-server-intro %}) to see this rig in action - in the video, I demonstrate some basic chat and web research use cases with Open WebUI.

# What's next?

Once you've got everything working, there's a few things you can try next.

First, an easy one: I'd recommend setting up some `systemd` services, so that all of the software pieces will start automatically when the machine boots up. See the [note on that](#system-services) below.

Second: on top of the software mentioned above, I've also been test-driving the following, with some success:
- [OpenCode](https://opencode.ai/) for code assistance / vibecoding
- [nanobot](https://nanobot.wiki/) as personal assistant 
- [Kokoro](https://github.com/hexgrad/kokoro) for generating speech
- [WhisperX](https://github.com/m-bain/whisperx) for transcribing speech

I've also been experimenting with [Qwen4-35B-A3B](https://huggingface.co/blog/qwen4) via [Strata](https://github.com/niko1221/strata) to get a really powerful model running on the rig. I'll be giving all of these use cases their own writeups as the tinkering shakes down to a steady state for each one.
# Notes

> ### Troubleshooting tip: Throttling the GPU for stability. {#throttling}
> On the particular GeForce card in this rig, I was noticing an intermittent failure mode while running LLMs. After a little while, the text output would just become strings of garbage characters, usually long lines of `\\\\\\\\\\\\\\\\\\\\\\\\\\\`. This would persist across runs: once the failure mode had been hit, I'd just get the garbage, even if I tried different models, restarting Ollama, switching to llama.cpp, whatever. The only thing that fixed it was a reboot. 
>
> Eventually, I figured out that the card was becoming faulty under extended load: that is, after it'd been processing at a solid 100% capacity for an extended chunk of time. The fix was to **underclock it**, using `nvidia-smi`'s `-lgc` (lock GPU clock) and `-pl` (power limit) options. I'd recommend trying the same if you see this problem, or other instability under prolonged load. 
>
> Here's my particular recipe - it'll be different for different cards. My advice is to start with conservative settings, maybe half of the card's capacity (`nvidia-smi -q -d POWER` and `nvidia-smi -q -d CLOCK` show its limits), and see if that fixes the problem. If it does, edge the limits upwards until you see it failing again. Then back off to the last setting that worked consistently. 
> ```
> nvidia-smi -lgc 300,1095
> nvidia-smi -pl 125
> ```
> These settings don't persist on reboot, so to apply them every time, make a script and a service file as [outlined below](#system-services). Make it `Type=oneshot`, as it doesn't need to stay running, and leave out the User/Group lines, as the `nvidia-smi` commands need root.
>
> My assumption here is that an old, faulty card just can't cope with being thrashed at full power!
{: .note}

> ### Choosing a model, and understanding model naming. {#choosing-a-model}
> The rule of thumb I gave above is a decent one: the biggest version of [qwen](https://ollama.com/library/qwen3.5) that'll fit. I've generally found that models from the Chinese labs perform best on limited hardware, particularly Qwen and [DeepSeek-R1](https://ollama.com/library/deepseek-r1). Une mention d'honneur to [Mistral](https://huggingface.co/mistralai), too. Honestly, Ollama makes it so easy to try different models, I'd just recommend trying some I've just mentioned, plus having a look at what's popular on [Ollama's model page](https://ollama.com/search).
> 
> In order to better understand how models are named and released, let's dissect one.
>
> **qwen3.5:9b-q4_K_M**
> - **qwen3.5**: the model name and version number
> - **9b**: 9 billion parameters. Parameter count is roughly a measure of how much information the model retained from its training data when it was trained. More parameters means a model with a wider breadth of knowledge. 
> - **q4_K_M**: quantized to 4-bit. You can think of quantization a bit like compression - it reduces the size of a model file. The fewer quantization bits, the smaller the model, but this also reduces its accuracy. In practice, this feels like a model becomes less smart (and less coherent) as the quantization loses accuracy. A **q3** model is noticeably less effective than a **q4**.
>
> Most people reckon **q4_K_M** is the sweet spot for quantization: it doesn't lose *too* much accuracy, and results in more manageable model sizes. Ollama usually defaults to **q4_K_M** models for this reason. As a general rule, while trying to find a model that fits your GPU memory, parameter count is more important than greater quantization accuracy. In other words: a model with more parameters at a less accurate quant will feel more powerful than a model with fewer parameters and a more accurate quant.
{: .note}

> ### Setting up system services. {#system-services}
> This can be intimidating if you've not done it before, but really a systemd service file is just a text file telling systemd about the piece of software you'd like to run as a system service - that is: always on in the background, starting when the system boots. The Ollama docs [outline](https://docs.ollama.com/linux#adding-ollama-as-a-startup-service-recommended) how to do it for Ollama specifically, but you can adapt the method there to make any service. 
>
> For Open WebUI (and other things), I write a little script in my home directory that launches the app, and then make a service file that runs the script on startup. The benefit of doing it this way is that I can tweak and debug the launch script without having to change the service file every time - I can just set up the service once, then leave it alone.
>
> ~/start-openwebui.sh
> ```
> #!/bin/bash
> export DATA_DIR=~/.open-webui
> exec ~/.local/bin/uvx --python 3.11 open-webui@latest serve
> ```
>
> /etc/systemd/system/open-webui.service
> ```
> [Unit]
> Description=Open WebUI
> After=network-online.target
> Wants=network-online.target
> 
> [Service]
> Type=simple
> User=some-user
> Group=some-user
> Environment="HOME=/home/some-user"
> Environment="PATH=/home/some-user/.local/bin:/usr/local/bin:/usr/bin:/bin"
> WorkingDirectory=/home/some-user
> ExecStart=/home/some-user/start-openwebui.sh
> Restart=on-failure
> RestartSec=5
> 
> [Install]
> WantedBy=multi-user.target
> ```
>
{: .note}