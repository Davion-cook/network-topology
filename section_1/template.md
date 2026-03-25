**Paragraph 1 — What a data center is** *(new)*

*Argument:* Before any technical argument can be made, the reader needs a concrete definition of the object being studied.

*Points to make:*
- A data center is a purpose-built facility designed to house, power, cool, and physically secure computing equipment at scale
- It contains four physical systems working together: compute (servers), storage, networking (switches and cables), and infrastructure (power distribution, cooling, physical security)
- The key word is *controlled environment* — servers cannot operate in an ordinary building because they generate more heat per square metre than any other industrial process, require uninterrupted power, and need network connectivity to everything
- A data center is not one machine — it is the building that makes thousands of machines behave as one system
- Every digital interaction in modern life touches a data center: a Google search, a bank transaction, a hospital MRI scan, a video call, a weather forecast

*Evidence:* Uptime Institute Tier Standard definitions. ASHRAE TC 9.9 facility classification.

*Transition:* "The scale and purpose of data centers has changed dramatically in the last decade, driven by a single force: the rise of artificial intelligence."

---

**Paragraph 2 — Why modern society needs data centers and how AI changed the requirement** *(new)*

*Argument:* Data centers are not optional infrastructure — they are as foundational to modern society as electrical grids and water systems. AI has made the demand for data center capacity grow faster than any previous technology wave.

*Points to make:*
- Global data creation in 2023 reached approximately 120 zettabytes — one zettabyte is one trillion gigabytes. Every byte of that data must be stored somewhere, processed somewhere, and transmitted somewhere. That somewhere is a data center.
- The internet generates approximately 4.8 exabytes of traffic per day. Every request — every video streamed, every message sent, every payment processed — is handled by servers in data centers.
- AI changed the requirement in kind, not just in degree. Web services need data centers to serve users. AI needs data centers to *become capable* — training a frontier model requires concentrating enormous computational power in one place for weeks or months before the model can serve a single user.
- A single AI training run for a frontier model requires 10,000 or more GPU nodes running continuously for months. A single inference query from a trained AI model requires approximately ten times more compute than a conventional web search.
- The global data center market reached approximately $274 billion in 2023 and is projected to reach $650 billion by 2030, driven overwhelmingly by AI demand.

*Evidence:* IDC Data Age 2025 report. Cisco Annual Internet Report. Goldman Sachs 2023 AI infrastructure report. Statista data center market size.

*Transition:* "This growth in demand, however, has not been accommodated by scaling the conventional data center design. It has required building an entirely different type of facility."

---

**Paragraph 3 — What makes an AI data center different from a conventional one** *(new)*

*Argument:* A conventional data center and an AI data center are not the same building with different contents. They are built on different physical assumptions, require different infrastructure, and are governed by different binding constraints.

*Points to make:*

The difference is best understood across four dimensions:

*Compute:* A conventional data center uses general-purpose CPU servers drawing 300–500 watts each, designed to handle web requests, database queries, and business logic. An AI data center uses GPU server nodes — the NVIDIA DGX H100 draws 10,200 watts, which is 25.5 times the power of a conventional server. The same number of physical compute nodes draws 25.5 times more electricity from the grid.

*Network:* A conventional data center can tolerate oversubscription — not every server communicates at full speed simultaneously. An AI training cluster cannot. During the AllReduce synchronisation operation that occurs at every training step, every GPU node transmits simultaneously. The network must be non-blocking: full bisection bandwidth available to all servers at all times. This requirement alone makes AI network fabrics more expensive and more complex than conventional ones by an order of magnitude.

*Cooling:* A conventional data center rack draws 5–15 kilowatts and can be cooled by air. A GPU rack draws 81.6 kilowatts and cannot. Air cooling's physical limit is 35 kilowatts per rack. An AI rack exceeds that by a factor of 2.3. Water-based cooling is mandatory, not optional.

*Purpose and operating profile:* A conventional data center runs always-on services responding to user requests in milliseconds. An AI training data center runs long batch jobs — weeks or months of continuous computation before a single output is produced. The binding constraint is not latency to users but bisection bandwidth between GPUs and the cooling capacity to sustain peak power draw indefinitely.

*Evidence:* All numbers verified above. The comparison table is the backbone of this paragraph.

*Transition:* "Having defined both types of facility and established what distinguishes them, we can now examine precisely why the conventional data center design fails — and why that failure is a physical impossibility rather than an engineering tradeoff."



**Paragraph 4 — The conventional traffic model and why it worked**

*Argument:* Conventional data centers were designed for a specific traffic pattern that made oversubscription sensible. Understanding what that pattern is makes it clear why AI/ML breaks it.

*Points to make:*
- Traffic flows north-south — requests come in from clients outside the building, responses go out. The network is asymmetric by design.
- Not every server communicates at the same time. Peak traffic is a fraction of theoretical maximum.
- Oversubscription — having more servers than the network can serve simultaneously at full speed — was acceptable and economical. Ratios of 4:1 or 8:1 were standard practice.
- Switch tiers could be thinner at the top because only a fraction of traffic ever needed to cross pod boundaries simultaneously.

*Evidence:* Greenberg et al. 2009 (VL2). Al-Fares et al. 2008 characterises this as the problem fat-tree was designed to solve.

*Transition:* "Training a large AI model on a distributed GPU cluster violates every assumption in this paragraph."

---

**Paragraph 5 — AllReduce: the operation that changes everything**

*Argument:* AI/ML training introduces a mandatory, periodic, all-to-all synchronisation operation that requires every server to communicate with every other server simultaneously. This is structurally incompatible with oversubscription.

*Points to make:*
- Distributed training splits a model across hundreds or thousands of GPU nodes. Each node processes a subset of the training data and computes its own partial gradient — the numerical signal that tells the model how to improve.
- At the end of each training step, every node must share its gradient with every other node and receive the combined result. This operation is called AllReduce.
- AllReduce does not happen occasionally — it happens at every training step, hundreds of times per second, for weeks on end during a frontier model training run.
- During AllReduce, every server is transmitting simultaneously. The network must carry all-to-all traffic at full bandwidth. Any oversubscription means some servers wait. Servers that wait are stalled — and a stalled GPU still consumes 65% of peak power, generating heat with no computational return.
- Non-blocking, full bisection bandwidth is therefore not a premium feature in an AI training cluster — it is a correctness requirement.

*Evidence:* Narayanan et al. 2021 — Megatron-LM. Characterises pipeline bubble time, stall fraction, and the role of network bandwidth in training throughput. Rashidi et al. 2021 — ASTRA-sim, GPU communication simulation.

*Transition:* "The second departure from conventional assumptions is not in how traffic flows but in how much heat each server generates."

---

**Paragraph 6 — GPU power density: why cooling assumptions collapse**

*Argument:* A GPU server node draws approximately 25 times more power than a conventional server. This destroys the thermal assumptions on which air-cooled data center design is based — not as a matter of degree but as a categorical physical impossibility.

*Points to make:*
- A conventional 1U rack-mount server draws approximately 400 watts.
- A current-generation GPU server node — the NVIDIA DGX H100, the reference hardware throughout this paper — draws 10,200 watts. That is 25.5 times more power from one device.
- Eight GPU nodes in a single rack generate 81,600 watts of heat continuously.
- Computer room air conditioning (CRAC) — the standard cooling technology in conventional data centers — can remove at most 25,000 to 35,000 watts per rack.
- The gap is not narrow: a GPU rack generates 2.33 times more heat than CRAC can remove. Even rear-door heat exchangers, which push the limit to approximately 65,000 watts per rack, are exceeded by 25%.
- Water-based direct liquid cooling, which can handle 100,000 to 200,000 watts per rack, is the only technology with sufficient thermal capacity. This is not a design preference — it is the only physically viable option at this density.

*Evidence:* NVIDIA DGX H100 System Spec Sheet (10,200 W). ASHRAE TC 9.9 5th edition (CRAC limits, rack thermal guidelines). Incropera and DeWitt — specific heat capacity argument comes later in §6 but planted here.

*Transition:* "These two changes — traffic pattern and power density — do not create two independent problems. They create one interconnected problem where network performance directly determines thermal load."

---

**Paragraph 7 — The link between network design and cooling: the thesis**

*Argument:* Network topology is an energy and cooling decision, not only a performance decision. This is the central claim of the paper, and this paragraph is where it is stated plainly and supported numerically.

*Points to make:*
- When GPUs stall on the network, they draw idle power — 6,630 watts each, not zero.
- The difference between peak draw and idle draw is 3,570 watts per server.
- In a cluster of 27,648 servers with a 10% stall fraction — a realistic figure for large-scale distributed training — stall waste power is 9.87 megawatts.
- That 9.87 megawatts is generated as heat. It must be removed by the cooling system. It consumes cooling water. It costs electricity. And it produces no computation whatsoever.
- A network design that reduces stall fraction by 1 percentage point saves approximately 987 kilowatts of continuous power draw — power that was generating waste heat and nothing else.
- Therefore: choosing a topology with better bisection bandwidth, lower latency, and higher path diversity is not merely a performance optimisation. It is a direct reduction in thermal load and water consumption. The two problems — network design and cooling design — are the same problem expressed in different units.

*Evidence:* All numbers derived from NVIDIA DGX H100 spec and ASHRAE TC 9.9. The calculation is original to this paper — it is the core quantitative contribution of §5.

*Transition:* "This paper makes that relationship explicit, quantitative, and grounded in formal mathematics."

---

**Paragraph 8 — Scope, methodology, and paper organisation**

*Argument:* Having established why the problem is new and why it matters, this paragraph tells the reader exactly what the paper does and does not claim.

*Points to make:*
- The paper builds a closed-form polynomial energy model for a k-ary fat-tree data center network as a function of topology parameter k, GPU utilisation, redundancy level, link speed, and synchronisation stall fraction.
- It does not account for ambient climate, geographic location, wet-bulb temperature, or the efficiency of any specific cooling hardware. These factors affect how much water evaporates, not how much heat the equipment generates. The heat is determined by the physics of the IT equipment alone.
- The energy model is therefore a theoretical lower bound — real facilities will always consume more, but the model establishes what the network topology and workload structure imply as a minimum.
- Climate-independence is a deliberate design choice, not a limitation: it makes the model portable across deployment sites and separable from geographic variables.
- The paper is organised as follows: §2 defines the network formally as a graph, §3 derives combinatorial counts, §4 establishes scaling laws, §5 builds the energy model, §6 connects energy to cooling, §7 and §8 size the water cooling system, and §9 presents a complete numerical example.

*Evidence:* First law of thermodynamics — the scope boundary is physically justified.


