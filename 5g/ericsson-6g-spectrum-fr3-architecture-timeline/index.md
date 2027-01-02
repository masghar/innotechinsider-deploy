# Ericsson Bets 6G Survival on 7-15 GHz Spectrum Over Terahertz Hype

> Telecom operators burned by 5G buildout costs are demanding practical upgrades. 6G is abandoning extreme terahertz frequencies for mid-band realism.

By InnotechInsider Staff · 5G & Connectivity · Dec 16, 2026
Canonical URL: https://innotechinsider.com/5g/ericsson-6g-spectrum-fr3-architecture-timeline/

> **TL;DR** Telecommunications vendors are dropping the impractical sub-terahertz pitches that defined early 6G research, rallying instead around upper mid-band spectrum (7 to 15 GHz) and deep physical-layer machine learning to convince skeptical mobile carriers to invest.

The early promotional material for 6G promised flying holograms, micro-second latency to the edge of the cloud, and data streams running on sub-terahertz frequencies at hundreds of gigabits per second. In late 2026, those speculative ideas have run directly into the balance sheets of global mobile carriers.

Telecom operators spent hundreds of billions of dollars deploying standalone 5G and bidding for spectrum, only to see average revenue per user (ARPU) remain stubbornly flat. Millimeter-wave (mmWave) deployments in the 24 GHz to 39 GHz ranges proved too brittle and expensive to light up broad urban swaths, let alone suburban corridors.

As standard-setting bodies formalize the foundational parameters for the next generation, equipment giant Ericsson and its network-operator clients are enforcing a pragmatic reset. The industry is stepping away from extreme frequencies to build an architecture centered on an entirely different spectrum window, software-defined physical layers, and automated spectrum sharing.

![massive mimo antenna array telecommunications hardware](https://images.pexels.com/photos/17869674/pexels-photo-17869674.jpeg?auto=compress&cs=tinysrgb&fit=crop&h=627&w=1200 "massive mimo antenna array telecommunications hardware — Photo by Seyfettin Geçit on Pexels")

## The Centimetric Pivot: Upper Mid-Band (FR3) Takes Center Stage

The most decisive architectural shift in the lead-up to 6G standardization is the telecom sector's embrace of the 7.125 GHz to 15.35 GHz range, categorized by engineers as Frequency Range 3 (FR3), or the centimetric band.

Early academic exploration of 6G focused heavily on frequencies between 100 GHz and 1 THz. While that spectrum offers wide, contiguous slices of bandwidth capable of extreme throughput, the underlying physics presents severe hurdles. Signals at 140 GHz struggle to penetrate window glass, degrade in heavy rainfall, and require extreme power amplification that burns through mobile device batteries in minutes.

FR3 offers a compromise between capacity and coverage. It delivers wider channel bandwidths (typically 200 MHz to 400 MHz) than existing 3.5 GHz mid-band spectrum, while avoiding the wall-penetration limits that crippled commercial mmWave rollouts. By reusing existing cell grid towers—a strict operational requirement from carriers who refuse to build millions of new street-level poles—operators can deploy 6G on top of current infrastructure.

Making this spectrum band work requires extreme advancements in base station hardware. At 10 GHz, antenna element sizes shrink significantly compared to 3.5 GHz. This allows engineers to pack 512, 1,024, or even 2,048 active antenna elements into a panel no larger than a standard 5G Massive MIMO unit. These ultra-dense arrays generate narrow, highly agile beams that compensate for the higher path loss inherent to centimetric waves.

| Metric | 5G-Advanced (Release 18/19) | 6G Target (Release 21+) |
| :--- | :--- | :--- |
| **Primary Frequency Focus** | Sub-6 GHz (FR1) & mmWave (FR2) | Upper Mid-Band (FR3: 7–15 GHz) |
| **Maximum Bandwidth per Channel** | 100 MHz (FR1) / 400 MHz (FR2) | Up to 400 MHz (FR3) / 1–2 GHz (Sub-THz niche) |
| **Air Interface Architecture** | Standardized DSP & OFDM | AI-Native Physical Layer (Neural Receivers) |
| **Sensing Capabilities** | Incidental (positioning assistance) | Native Joint Communication and Sensing (JCAS) |
| **Peak Energy Efficiency Goal** | Incremental sleep-mode states | Dynamic power scaling at microsecond granularity |

## Replacing Algorithmic DSP With Neural Receivers

Beyond spectrum changes, the core internal mechanism of the cellular connection itself is undergoing structural replacement. In contemporary networks, the radio signal undergoes digital signal processing (DSP) governed by deterministic algorithms—fixed mathematical routines designed to estimate channel interference, cancel echo, and decode incoming bits.

In the 6G blueprints moving through the [3GPP](https://www.3gpp.org) pipeline, those hand-tuned math blocks are being traded for deep learning models embedded directly in the baseband hardware.

This architectural design, referred to by researchers as an "AI-native air interface," replaces fixed channel decoders with neural networks trained to adapt to specific urban RF reflections. When integrated with broader advancements in [ai](/ai/) inference silicon, base stations can predict signal distortion caused by moving obstacles and optimize beam paths milliseconds before the link degrades.

Rather than running heavy neural models over cloud connections, this processing happens locally inside the radio access network (RAN) layer. The goal is straightforward: lower the signal-to-noise ratio requirements, squeeze an additional 15% to 25% of spectral efficiency out of congested airwaves, and automate radio tuning without deploying dedicated software patches for every individual cell site.

![radio frequency laboratory testing equipment with spectrum analyzer](https://images.unsplash.com/photo-1682561477064-44fb2dfd82bf?ixid=M3w5MDk5NzB8MHwxfHNlYXJjaHwxfHxyYWRpbyUyMGZyZXF1ZW5jeSUyMGxhYm9yYXRvcnklMjB0ZXN0aW5nJTIwZXF1aXBtZW50JTIwd2l0aCUyMHNwZWN0cnVtJTIwYW5hbHl6ZXJ8ZW58MHwwfHx8MTc5NzQ1Njg5Mnww&ixlib=rb-4.1.0 "radio frequency laboratory testing equipment with spectrum analyzer — Photo by Lightsaber Collection on Unsplash")

## Native Sensing: Turning Cell Towers Into Radar

The most novel technical proposal gaining regulatory traction is Joint Communication and Sensing (JCAS). Historically, radar networks and cellular networks operated in separate spectrum lanes, using completely different waveforms and transmitter architectures.

6G integrates radar-like capability straight into the telecom waveform. As a base station transmits standard data packets to user handsets, it simultaneously analyzes the backscatter—the tiny reflections bouncing off passing objects in the surrounding environment.

Because FR3 centimetric signals feature wavelengths measuring between two and four centimeters, an antenna array can track the spatial position, velocity, and trajectory of physical objects with centimeter-level precision. This enables networks to detect unexpected road obstructions, monitor commercial drone delivery corridors, and manage warehouse logistics without requiring separate radar installations or optical camera grids.

This dual-use RF capability offers carriers a tangible enterprise product. Rather than simply selling raw bandwidth—a commodity that has steadily dropped in price every year—operators can sell spatial data APIs to logistics platforms, city traffic control departments, and autonomous vehicle operators.

## The Normalization of Open RAN and Energy Scaling

The architectural debate over 6G also reflects structural changes in hardware sourcing. The open radio access network model, which separates vendor-locked proprietary hardware from the underlying networking software, has matured across modern [5g](/5g/) networks after a rocky start.

For 6G, interoperability is being treated as a baseline specification rather than a peripheral experiment. Tier-1 equipment providers are architecting their 6G baseband units to run on commercial off-the-shelf accelerators and standard Ethernet switching fabrics, responding directly to pressure from service providers seeking to reduce capital expenditures.

Simultaneously, power consumption has emerged as a primary design gate. 5G sites, while more power-efficient *per bit* than 4G, dramatically increased absolute electrical draw across carrier networks because massive antenna arrays remained active continuously.

The [International Telecommunication Union](https://www.itu.int) formal framework for IMT-2030 (the official designation for 6G) mandates deep sleep states that power down individual antenna components at microsecond intervals when no traffic is being routed. The intent is to cut total base station energy consumption by half during off-peak windows, even with significantly larger antenna counts on the mast.

## The Standardization Timeline: 2026 to 2030

The transition to 6G will not happen overnight, nor will it mirror the rushed mmWave hype that characterized the launch of its predecessor.

The industry is currently running on 3GPP Release 19 specifications, cementing 5G-Advanced capabilities like reduced capability (RedCap) IoT devices and enhanced satellite uplink features.

The formalization process for 6G follows a structured roadmap across the late 2020s:

1. **Release 20 (2025–2027):** Concludes the 5G-Advanced evolution, establishing key performance metrics and basic channel models for the 7–15 GHz range.
2. **Release 21 (2027–2028):** Marks the first official 6G study item phase, codifying waveform designs, channel coding, and the native machine-learning framework for the radio layer.
3. **Release 22 (2028–2029):** The first normative 6G specification, freezing the core functional requirements needed for chipmakers to print commercial modems.
4. **Commercial Phase (2030):** The first production networks and consumer devices begin deployment in major metro centers.

Understanding these milestones is critical for enterprises mapping out their long-term [future tech](/future-tech/) budgets. The industry has discarded the notion of ubiquitous terahertz connections in favor of a disciplined, centimetric buildout. By aiming squarely at the 7–15 GHz range and building machine learning into the baseband, the telecom sector is constructing a 6G standard designed to survive the realities of physics and carrier economics.
