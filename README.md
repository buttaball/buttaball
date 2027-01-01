# Jack Davison Powell

I run my own AI datacenter at home. Four servers and workstations, old Tesla GPUs, my own scheduler, and my own coding agent on top. It's private, there's no API bill, and I can change any part of it.

Computer Engineering at Georgia Southern. Building computers since I was 11. Atlanta, GA.

## The rack

| Machine | GPU | Job | Speed, measured |
|---|---|---|---|
| **volta** | 2x Tesla V100 32 GB | Main model server | Mistral 5 Nano 95B on both cards: writes 215 to 270 tok/s, reads 2,500 to 2,700 |
| **pascal** | 2x Tesla P100 16 GB, GTX 1660 Super | Second model server, 256K context | Qwen4-35B: writes 142 to 152 tok/s, reads about 2,000 |
| **MAXIMUS** | RTX 5070 12 GB | Workstation, joins the pool when it's free | Qwen4-35B: writes 142 to 194 tok/s, reads up to 12,000 |
| **Pantheon** | none | Dell R210 on Proxmox: firewall, scheduler, always-on services | |

That's 108 GB of memory across the main GPUs, 96 GB of it HBM2 on used datacenter cards.

The network is mine too: an OPNsense firewall running as a VM, a Cisco 2960-X switch with VLANs, and Tailscale tying two cities together.

## What I've built

**[AUTOGOD](https://github.com/buttaball/autogod)** is my coding agent, written from scratch in Python for models you run yourself. It reads, writes, runs and tests code, hands work to subagents in their own git worktrees, and can undo its file changes. About 98,000 lines, 2,300+ tests and 1,600+ commits since October. I use it every day.

**The GPU pool** is the scheduler that makes three machines act like one. Every session, agent and background job goes through it, my own work goes first, and long chats stay on the card that already remembers them. In a three-session test, the median wait for a turn fell from 136 seconds to 19.

**Racemakers** is a car-building game in Godot where the parts you pick decide how the engine makes power, heat and revs. Profiling took it from 80 to 145 fps. Private for now.

**[claudecraft](https://github.com/buttaball/claudecraft)** is a team of AI agents that build villages, cities and dragons in Minecraft, shaped to fit the land.

Smaller tools: **[handmouse](https://github.com/buttaball/handmouse)** (move the cursor with your finger), **[loose-ends](https://github.com/buttaball/loose-ends)** (a to-do list you share with your AI agents), **[scribe](https://github.com/buttaball/scribe)** (live lecture transcription on your own GPU), **[ssh-mesh](https://github.com/buttaball/ssh-mesh)** (every machine can reach every other one).

## Problems I've solved

**Long chats kept getting re-read from scratch.** On the P100s, that cost over 70 seconds each time. The logs showed the engine saving a full copy of the chat on every step, 22.5 TB in 11 days, until the copies pushed every other chat out of memory. I changed it to save only what's new and keep chats on the SSD. Two 120K+ token chats now trade places in about 1 second, and they survive a restart. That's about 900 lines on top of [Scream-P100](https://github.com/Megla123/Scream-P100) by Megla123.

**Old cards were slow at reading prompts.** I profiled first, then retuned llama.cpp for the P100: 413 to 646 tokens a second, 56% faster.

**Custom CUDA kernels for the V100.** I rewrote two of the slowest kernels in a 35B model, 11% and 27% faster with identical output. The full end-to-end test showed no real speedup, so they stay off. Measuring the whole thing is the only test that counts.

**A desktop board that couldn't see a 32 GB GPU.** I flashed a modified BIOS so it could map that much GPU memory.

### The one that nearly broke me

One night pascal died while sitting idle, then wouldn't boot. It looped on the same memory error code every time.

I cleared the BIOS, pulled the GPUs, and tested memory sticks four at a time, then one at a time. The used CPU had shipped packed in modeling clay, and there was still residue on its contact pads, so I cleaned those. I turned off the deep CPU sleep states and set it to reboot itself after a crash. It passed 10 hours of memory testing with zero errors and five clean restarts. Fixed, right?

Three weeks later it came back from a crash with 24 GB of its 56 GB, then went right back to the boot loop.

So I started swapping parts with my other server until only one answer was left. Both CPUs failed the same way, so it wasn't the CPU. The board ran all eight slots once I mixed in four of the other server's sticks, so it wasn't the board. It was the memory: two of pascal's own sticks wouldn't come up, and I proved one dead in two different boards with two different CPUs. Eight sticks also needed more memory controller voltage than the board's automatic setting gave them, which can make good sticks look bad.

That was about a week of work. It has come up with all of its memory on every boot since, and every boot now checks.

## How I work

I build with AI agents and I'm open about it. I decide what gets made and how it should work, test it on real hardware, and only post numbers I measured.

**Tools:** Python, Bash, CUDA C++, JavaScript, GDScript, llama.cpp, Debian, Fedora, Proxmox, Docker, systemd, OPNsense, Cisco IOS, Tailscale.

[email removed]
