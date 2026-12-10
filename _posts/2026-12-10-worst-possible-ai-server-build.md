---
layout: post
title:  "The Worst Possible AI Server: Build log"
date:   2026-12-10 14:11:00
categories: blog
---

I've posted [elsewhere]({% post_url 2026-12-10-worst-possible-ai-server-intro %}) about the overall aims for The Worst Possible AI Server project; in summary, I've been trying to work out how to build a cheap AI server from used parts that is just good enough to run useful models. It won't compete with AI services provided by big tech companies, but for a surprising amount of everyday use, that's just fine. 

This post concentrates on technical details of the build. You can read [the other post]({% post_url 2026-12-10-worst-possible-ai-server-intro %}) for more on the motivation.

> If you're here because you're interested in running AI/LLMs on your own computer, but you don't really care about the details of building a whole server, the short answer is: one of [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/) will do the job for you. LM Studio is the more user-friendly option if you're new to all of this, Ollama is the more powerful option. Both will run on a computer that's been made within the last 4 or 5 years or so, although you'll need a graphics chip (GPU) with at least 8MB of memory, ideally more, to run most AI models at a usable speed.
{: .note}

I'm using AI & LLM interchangably so far - for accuracy, this guide is focussed on running LLMs - Large Language Models.

# The current build

The current build of the server is something like its third iteration. More on that below. Bear in mind that the design constraints I've set myself are to balance price of a part (which more or less correlates with age) against functionality - all the parts should be "just good enough" to carry out their function. I'm also aiming for low power consumption; more on that later. This itetation of the rig was built for about £250GBP.

## Key hardware components

### Base unit: Lenovo ThinkCentre M710q
Chosen for its energy efficiency and, crucially, M2 slots. Try to find one with at least 8GB RAM and 128GB SSD. Any smaller, and you'll have trouble running much software, or storing any models.

### M2 to PCIe riser:
This is the bit that makes the whole thing viable. It turns out M2 is just PCIe in a different shape, who knew? Armed with this information, we can attach a PCIe GPU to an M2 slot using a suitable riser. 
Cheaper risers are available, and eventually I'd like to shift to using those - but I've had power delivery issues with the cheaper ones. Power is rock solid with this riser, so I'm sticking with it for now.

### GPU power supply: Dell DA-2
Oh my god power distribution. I won't go into detail here, but power has been the most difficult and tempramental part of this project. Long story short, use one of these and the riser listed above, and you should be fine. The Lenovo + riser combination by itself can't provide nearly enough power to run a energy-hungry GPU, so you'll need an external power supply, and the DA-2 is cheap, plentiful, and has a connector that's already the right shape for powering a GPU.

### GPU power cable
Small but essential part. This will carry power from the riser to the GPU. Make sure you get a good quality one; as noted above power distribution has been the most annoying thing in this whole project so far.

### GPU: GeForce RTX 2060 12GB
The most important component, by a long way. The rest of the system really only exists to be a "good enough" harness to support the GPU.

The trick here is to look for GPU cards which are listed as **faulty** or **not working**, where the fault is on the video port. We want cards that will power on (the fans spin), but produce flickering, or completely dead output. It's a bit of a gamble, but it does mean you can pick up a card at a steep discount - and we don't need video output to use the card to do AI computing!

I'm currently using a GeForce RTX 2060 12GB, because it's from the oldest generation of NVIDIA GPUs whose architecture is fully supported by current LLM tooling, and the 2060 is the cheapest way to get 12GB of VRAM on it. I picked 12GB because running LLMs is a memory-hungry enterprise, and the more RAM you can muster, the better. 12GB does feel a bit like cheating, actually, given this whole thing is an exercise in trying to do as much as possible with as minimal hardware as possible - the previous iteration of the server ran a GTX 1080 with 6GB - but 12GB gives the headroom to try more out, and makes the rig considerably more useful.

## Software

This is just an overview of the daily software stack; see below for more detailed installation notes.

### Ubuntu
Used because I wanted to build a Linux rig, and Ubuntu is nice and easy to get running, and well-supported. A good default choice. The current rig runs version 24.04, but only because that was the LTS (long term support, most stable) version when I started the project. I don't see any reason why a more recent LTS version wouldn't be fine.
### Ollama 
This the part that handles running LLMs on your hardware. I've read that [llamacpp](https://github.com/ggml-org/llama.cpp) can perform better (and [vLLM](https://github.com/vllm-project/vllm) even better), but there's a configuration and maintenance cost there - Ollama more or less Just Works. 
### Open WebUI
Provides a ChatGPT-like web interface on top of Ollama. Out of the box it doesn't do much beyond a simple chat with an LLM, but it's very extensible. By enabling its web search feature, you can make it behave much more like a mainstream AI service.

## Putting it all together
You'll need a medium level of tech tinkering skills to build the server, or get a bigger AI to help. I'm describing the basic steps below; you may need to tinker and tweak as you go along, and adjust configuration settings to taste. This isn't a complete how-to guide in other words - that'll come in time. This information should, however, get you a good distance towards a working rig.

# 1. Install Ubuntu on the base unit
We'll put the hardware together later. Nothing special about this - just write the Ubuntu ISO to a USB stick and boot it on the ThinkCentre. You'll need a monitor and keyboard connected to do this, and you may need to tweak the BIOS settings to that the machine will boot from USB.

During the install process, make sure that remote SSH login is enabled. This is so you can detach the keyboard and monitor and run the machine as a headless server, logging in from your usual working computer.

# 2. Put the hardware together
- Shut down the base station if it's not already off.
- Flip it over and take the cover off the M2 slots on the underside. 
- Fit the M2 connector on the end of the riser's ribbon cable into one of the slots.
- Figure out a way to have the PCIe end of the riser sit on top of the base station. I'll leave this up to you and your spatial intelligence and what fits best in your workspace! Mine looks like this: [pic]
- Plug power from the DA-2 into the PCIe end of the riser. If you got the same one as me, there's a section of the power input block which is handily labelled "Dell DA-2"
- Fit the GPU card into the PCIe slot on the riser
- Connect the power cable from the power out socket on the riser to the power in socket on your GPU card.
That's it! You're good to go.

# 3. Install NVIDIA drivers
Power the system back on again. You should see the fans on your card spin. Log in over SSH. Installing NVIDIA drivers on Linux is infamously finicky and fraught with peril; I think it's got better recently, but be prepared to exercise some persistence. I'd recommend starting with Ubuntu's own guide [here](https://ubuntu.com/desktop/docs/en/latest/how-to/graphics/install-nvidia-drivers/) - hopefully that will Just Work. I use driver version 580 - I've had problems with newer versions of the driver on older cards. I also use the nonfree version, becuase apparently the free version can also be glitchy on older cards.

If you run into problems, there's plenty of information online, and you can, of course, ask a bigger AI for help. It will work eventually!

When you've successfully installed the drivers, run `nvidia-smi` to check that the drivers are installed and the card is recognised.

> throttling gpu for stability
{: .note}

# 4. Install Ollama
This bit's easy, you can use the instructions and script provided on [ollama.com](ollama.com).

> choosing a model
{: .note}

# 5. Install Open WebUI
The [documentation](https://docs.openwebui.com/) lists two methods: Docker and Python. I prefer Python, because I've found the connection to Ollama from Open WebUI to be unreliable when it's running through Docker.

# 6. (optional) set up some services


Once you have these building blocks all working together, you have the basis for a complete system, congratulations!
