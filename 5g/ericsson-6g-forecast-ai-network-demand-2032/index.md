# Why Telecom Giants Are Betting 6G Reaches 590M Users by 2032

> Ericsson projects 590 million 6G connections by 2032. On-device AI agents and distributed compute workloads are pushing telecom operators past 5G limits.

By InnotechInsider Staff · 5G & Connectivity · Dec 5, 2026
Canonical URL: https://innotechinsider.com/5g/ericsson-6g-forecast-ai-network-demand-2032/

> **TL;DR** Ericsson's latest Mobility Report projects commercial 6G networks will amass 590 million subscriptions by 2032, driven largely by autonomous AI agents, spatial computing, and severe uplink constraints in today's cellular infrastructure.

Telecom forecasts usually promise the world a decade before delivery, but the industry's timeline for the sixth generation of mobile technology is accelerating. In its newly published biannual Mobility Report, Swedish telecommunications equipment manufacturer Ericsson projects that global 6G subscriptions will climb to roughly 590 million by 2032.

With commercial networks widely expected to switch on around 2030, that forecast implies a ramp-up curve even steeper than the early commercial days of 5G. The engine pushing that rapid adoption is not the consumer thirst for faster mobile video streaming. Instead, the pressure stems from machine-to-machine traffic, agentic software pipelines, and distributed machine learning inference systems that are rapidly exhausting the architectural boundaries of current infrastructure.

## The Math Behind the 590 Million Target

Ericsson’s projection places 6G at roughly 5% of all mobile subscriptions within two years of market introduction. For context, 5G took nearly three years to reach a comparable global footprint after its inaugural launches in South Korea and North America in 2019.

The baseline infrastructure is already taking shape. Standards development under the [3GPP](https://www.3gpp.org) umbrella has moved beyond the foundation of Release 18 and Release 19—the specifications governing 5G-Advanced—and toward the initial study items for Release 20. Concurrently, the [International Telecommunication Union](https://www.itu.int) formalized its IMT-2030 framework, establishing the core technical requirements that vendors and carriers must hit before a technology can legally bear the "6G" label.

Early adoption between 2030 and 2032 will likely concentrate across tier-one markets: China, the United States, South Korea, and Japan. In these regions, urban mid-band 5G spectrum is already nearing saturation during peak hours. As enterprise adoption of [5g](/5g/) private networking matures, industrial automation sites find themselves contending with latency jitter and bandwidth choke points that 5G-Advanced can only mitigate, not eliminate.

![telecommunications laboratory test equipment with RF signal analyzer](https://images.unsplash.com/photo-1682561477064-44fb2dfd82bf?ixid=M3w5MDk5NzB8MHwxfHNlYXJjaHwxfHx0ZWxlY29tbXVuaWNhdGlvbnMlMjBsYWJvcmF0b3J5JTIwdGVzdCUyMGVxdWlwbWVudCUyMHdpdGglMjBSRiUyMHNpZ25hbCUyMGFuYWx5emVyfGVufDB8MHx8fDE3OTY1MDUxMTN8MA&ixlib=rb-4.1.0 "telecommunications laboratory test equipment with RF signal analyzer — Photo by Lightsaber Collection on Unsplash")

## The Uplink Crisis: Why Distributed AI Strains Cellular Pipes

The core limitation of existing cellular networks comes down to asymmetry. For thirty years, carrier networks have been engineered around a simple behavioral assumption: human users download massive amounts of data and upload almost nothing. Radio resource allocation, time-division duplexing (TDD) slot configurations, and base station amplifier designs have systematically favored the downlink by ratios of 4:1 or higher.

The rapid rise of autonomous software systems has upended that paradigm. Autonomous delivery drones, robotic warehouse fleets, and body-worn sensor clusters running multimodal foundation models generate vast continuous streams of telemetry, dense lidar point clouds, and high-resolution video. Rather than performing all compute on-device—which drains battery life and demands heavy silicon—hardware developers increasingly rely on "split inference."

Under split computing architectures, the initial layers of a neural network run locally on the client device, while the computationally intensive intermediate representations are shipped over the air to edge data centers. This pattern demands gigabit-class uplink throughput paired with sub-millisecond physical layer determinism. If an autonomous machine experiences an uplink packet drop or buffer bloat while navigating an unpredictable space, the remote inference loop fails.

The industry's transition toward distributed [ai](/ai/) systems is turning the traditional network profile inside out, requiring networks that treat upload speeds with the same priority as download speeds.

| Metric | 5G-Advanced (3GPP Rel. 18/19) | 6G Target (IMT-2030 Framework) |
|---|---|---|
| **Peak Downlink Data Rate** | Up to 10 Gbps | Up to 100–1000 Gbps |
| **Peak Uplink Data Rate** | Up to 1 Gbps | Up to 10–100 Gbps |
| **User Experienced Throughput** | 100 Mbps (DL) / 50 Mbps (UL) | 300–500 Mbps (DL) / 100+ Mbps (UL) |
| **Air Interface Latency** | ~1 to 4 milliseconds | Sub-millisecond (\< 0.1 to 1 ms) |
| **Primary Spectrum Bands** | Low-band, Mid-band (3.5 GHz), mmWave | Upper Mid-Band (7–15 GHz "FR3"), Sub-THz |
| **AI Integration** | Overlay optimization at core/RAN | Native AI at the physical air interface layer |
| **Positioning Accuracy** | Centimeter-level | Millimeter-level + Integrated Sensing (ISAC) |

## The Spectrum Frontier: Moving Into the Centimetric Gap

To deliver those speeds without sacrificing geographical coverage, hardware makers are targeting a specific sliver of radio frequency: the upper mid-band, often referred to as "FR3," spanning 7 to 15 gigahertz (GHz).

Millimeter-wave (mmWave) frequencies—which sit at 24 GHz and above—proved commercially difficult for 5G outside of sports arenas and dense urban corridors due to extreme path loss and foliage penetration issues. Low-band frequencies below 3 GHz, while capable of traveling miles, simply lack the contiguous channel bandwidth required for gigabit-speed upload pipes.

FR3 offers a middle path. While signals at 7 to 15 GHz suffer higher attenuation than current 3.5 GHz mid-band deployments, advancements in extremely large-scale multiple-input multiple-output (E-MIMO) antenna arrays permit carriers to narrow and steer signals with high precision. By packing thousands of microscopic transceiver elements into base station panels roughly the same size as existing 5G antennas, operators can counteract path loss through beamforming gain.

Beyond raw data pipes, 6G is introducing Integrated Sensing and Communication (ISAC). In an ISAC-enabled network, the radio base station does double duty: it transmits data packets while using reflections from the environment as high-precision radar. A network of cell towers can track drone paths, detect street-level obstacles, and monitor atmospheric conditions without needing dedicated optical or radar sensors. For modern [future tech](/future-tech/) systems navigating urban airspace, this dual-use infrastructure turns the cellular network itself into a spatial mapping grid.

![silicon semiconductor wafer manufacturing cleanroom technician](https://images.unsplash.com/photo-1748000970909-845f4aa144d2?ixid=M3w5MDk5NzB8MHwxfHNlYXJjaHwxfHxzaWxpY29uJTIwc2VtaWNvbmR1Y3RvciUyMHdhZmVyJTIwbWFudWZhY3R1cmluZyUyMGNsZWFucm9vbSUyMHRlY2huaWNpYW58ZW58MHwwfHx8MTc5NjUwNTExNHww&ixlib=rb-4.1.0 "silicon semiconductor wafer manufacturing cleanroom technician — Photo by TECNIC Bioprocess Solutions on Unsplash")

## Hardware Realities and Carrier Economics

While equipment vendors are enthusiastic about the 2030 timeline, carrier CFOs remain cautious. Telecom operators spent hundreds of billions of dollars purchasing 5G spectrum licenses and rolling out Standalone (5G SA) cores, yet consumer average revenue per user (ARPU) has remained largely stagnant across mature markets.

Ericsson's projection of 590 million early subscriptions reflects an expectation that monetization will look different this time around. Instead of selling higher-priced data tiers to smartphone owners, carriers anticipate billing enterprise customers for guaranteed Quality of Service (QoS), deterministic compute offload, and machine-to-machine application programming interfaces (APIs). The standardization of network slicing—which failed to gain wide commercial traction in early 5G implementations—is being re-engineered at the silicon level to let autonomous systems dynamically negotiate bandwidth and compute priority on demand.

Achieving this requires substantial hardware updates. RF front-end chips must balance high power efficiency with extreme linearity across wider frequency bands, driving fab interest in Gallium Nitride (GaN) and Indium Phosphide (InP) processes to replace standard silicon in radio transceivers.

The path from laboratory trials to 590 million commercial endpoints over the next six years depends entirely on whether those silicon economics line up. If hardware vendors can deliver FR3 radios that drop into existing base station footprints without triggering massive power draw increases, the transition to 6G will move forward on schedule. If not, operators will squeeze every remaining drop of capacity out of 5G-Advanced before writing another generational check.
