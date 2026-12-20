# Quantum Computing Hardware Platforms — State of the Art (as of 20 Dec 2026)

Method note: compiled from web searches dated 20 Dec 2026. Direct page fetches of science.org and ibm.com failed (hosts blocked in this session's network), so several 2026 claims rest on trade-press and secondary summaries rather than primary documents. Each claim is dated. Items marked **[background, pre-2026, not re-verified this session]** come from well-known earlier primary sources and were not re-checked in this session. Treat them as context only.

## Q1. Main modalities and their trade-offs

### Takeaway
By late 2026 the field has split into a "high-fidelity, fewer qubits" camp (trapped ions: about 99.9%+ two-qubit gates, all-to-all connectivity, slow gates) and a "scale and speed" camp (superconducting: fast gates, about 100–150 qubits per chip, nearest-neighbour or tunable-coupler connectivity). Neutral atoms are the fastest-rising third camp: thousands of qubits, reconfigurable connectivity and record logical-qubit counts. Photonic, spin and topological approaches remain pre-utility. Google's March 2026 decision to add a neutral-atom program alongside superconducting is the strongest signal of a shift toward multiple modalities.

### Cited Findings
- **Superconducting vs neutral atoms, as framed by Google (24 Mar 2026):** Google said the two are complementary. Superconducting qubits are easier to scale in circuit depth (fast gates); neutral atoms are easier to scale in qubit count, and neutral-atom systems have already reached arrays of about 10,000 qubits. Physicist Adam Kaufman leads Google's new neutral-atom hardware team in Boulder, CO. — [The Quantum Insider, 24 Mar 2026](https://thequantuminsider.com/2026/03/24/google-paves-a-two-lane-quantum-roadmap-by-adding-neutral-atom-systems/); [Quantum Computing Report](https://quantumcomputingreport.com/google-quantum-ai-adopts-dual-modality-strategy-with-neutral-atom-expansion/)
- **Trapped ions:** these hold the physical gate-fidelity records. Quantinuum Helios (barium ions) reached 99.921% two-qubit and 99.9975% one-qubit fidelity, with all-to-all connectivity, peer-reviewed in Nature (June 2026). IonQ reported >99.99% two-qubit fidelity (Oct 2025). — [Nature, "A 98-qubit trapped-ion quantum computer with all-to-all connectivity"](https://www.nature.com/articles/s41586-026-10676-4); [Oxford Ionics/IonQ announcement](https://www.oxionics.com/announcements/ionq-achieves-landmark-result-setting-new-world-record-in-quantum-computing-performance/)
- **Superconducting fidelity range in 2025–26:** USTC Zuchongzhi 3.0 reports 99.62% two-qubit fidelity at 105 qubits (PRL, 2025). Rigetti Cepheus-1-108Q reports 99.5% median two-qubit fidelity (Nov 2026). Both are well below the best ion figures. — [PRL 134, 090601](https://link.aps.org/doi/10.1103/PhysRevLett.134.090601); [BigGo Finance on Rigetti Q3 2026 call](https://finance.biggo.com/news/US_RGTI_2026-11-10)
- **Neutral atoms are seen as overtaking superconductors on some metrics:** a Science news piece dated 3 Dec 2026 on a superconducting milestone noted that the "once-favored approach may still be overtaken by a fast-improving rival technology." This snippet comes from search results; the article itself could not be fetched. — [Science news, Dec 2026](https://www.science.org/content/article/quantum-computers-made-superconducting-qubits-reach-milestone)
- **Review of neutral-atom principles, progress and challenges (arXiv, Aug 2026):** — [arXiv 2608.05010](https://arxiv.org/html/2608.05010v1)
- **Annealing (D-Wave) is a separate, non-gate-model class.** Advantage2 has more than 4,400 qubits with 20-way connectivity. Gate fidelities don't apply; one tracker lists two-qubit gate fidelity as "not published." — [The Quantum Register](https://thequantumregister.com/quantum-computers/d-wave-advantage2); [The Quantum Insider, 15 Oct 2026](https://thequantuminsider.com/2026/10/15/dwave-delivers-italy-first-annealing-quantum-computer/)
- **Cat qubits (AWS):** bias noise toward one error type. AWS claims this can cut QEC overhead by up to 90% versus conventional approaches (Feb 2025). — [Amazon Science, Feb 2025](https://www.amazon.science/blog/amazon-announces-ocelot-quantum-chip)
- **Topological (Microsoft):** promises hardware-protected qubits, but whether the underlying Majorana physics exists is formally disputed in Nature (June 2026). See Q4. — [Tech Buzz summary of Nature critique](https://www.techbuzz.ai/articles/nature-paper-challenges-microsoft-s-quantum-breakthrough-claims)

### Inferences
- Trade-off summary table (synthesised from the findings above):

| Modality | Best 2Q fidelity (2025–26) | Scale per system (2026) | Connectivity | Key weakness |
|---|---|---|---|---|
| Trapped ion | 99.92% (Helios, peer-reviewed); >99.99% (IonQ, company claim) | ~100 (Helios 98; IonQ 256 in testing) | All-to-all | Slow gates; scaling via ion shuttling/2D traps not yet proven commercially |
| Superconducting | ~99.5–99.7% (Rigetti, USTC); Google/IBM higher on best pairs (not re-verified) | 105–156 per chip; IBM 360 via 3×120-qubit modules targeted | Nearest-neighbour or tunable couplers; IBM adding long-range c-couplers | Wiring, cryo, fidelity ceiling, fabrication defects |
| Neutral atom | ~99.5% class (not re-verified this session) | Arrays of ~10,000 atoms; 256+ in commercial Pasqal Vela | Reconfigurable (atom transport) | Slow cycle times; atom loss; repeated deep-circuit operation not yet shown |
| Photonic | n/a (different metrics) | No utility-scale system yet | Network-based | Photon loss; huge facilities needed |
| Spin/silicon | lab-scale | ~12 qubits (Intel, 2023) | Nearest-neighbour | Very early |
| Topological | none demonstrated | 8-qubit-designed chip (claim) | — | Existence disputed |

- The superconducting and neutral-atom rows are partly inference: Google, IBM and neutral-atom two-qubit fidelities were not freshly verified in this session.

### Gaps
- No fresh 2026 primary numbers were retrieved for Google Willow per-gate fidelities, IBM Nighthawk fidelities or neutral-atom two-qubit fidelities. The report writer should not quote precise numbers for these.
- Coherence times (T1/T2) were not systematically retrieved for any 2026 system.

## Q2. Latest flagship systems and metrics by company

### Takeaway
As of Dec 2026, the strongest independently verified gate-model hardware is Quantinuum Helios: 98 qubits, 99.921% two-qubit fidelity, peer-reviewed in June 2026. Google leads superconducting QEC demonstrations, including Willow magic-state cultivation in Oct 2026. IBM's 120-qubit Nighthawk (Nov 2025) is its production chip. The rest of the field (Rigetti, IonQ 256, neutral atoms, photonics) shows real but less independently verified progress.

### Cited Findings

**IBM (superconducting)**
- **Nighthawk:** 120 qubits and 218 tunable couplers, delivered 12 Nov 2025. The 2026 target is 7,500 gates on up to 360 qubits, delivered as up to three linked 120-qubit modules on IBM Quantum Platform. — [qntonsol summary of IBM roadmap](https://www.qntonsol.com/learn/ibm-quantum-roadmap-to-starling.html); [Gannatti Substack](https://christophergannatti.substack.com/p/what-ibms-quantum-couplers-reveal)
- **Loon (Nov 2025):** an experimental chip that validates fault-tolerance components, including long-range "c-couplers" that link distant qubits on the same chip. — [Gannatti Substack](https://christophergannatti.substack.com/p/what-ibms-quantum-couplers-reveal)
- **QDC 2026 (11–13 Nov 2026, Chicago):** IBM presented "Nighthawk r2" results and a Starling progress report. — [PostQuantum, "Where Is Kookaburra?"](https://postquantum.com/engineering-news/ibm-quantum-roadmap-kookaburra/)

**Google Quantum AI (superconducting, plus neutral atoms from 2026)**
- **Willow** [background, pre-2026, not re-verified this session]: 105-qubit chip announced 9 Dec 2024. It showed below-threshold surface-code scaling up to distance 7 and a random-circuit-sampling benchmark. — [Google blog, Dec 2024](https://blog.google/technology/research/google-willow-quantum-chip/)
- **Magic-state cultivation (15 Oct 2026):** the first hardware demonstration of magic-state cultivation, on Willow, published in Science. It gave a 40× error reduction versus uncultivated states, with T-states at 99.99(1)% logical fidelity. Google said larger-scale demonstrations are still needed. — [Quantum Computing Report](https://quantumcomputingreport.com/google-quantum-ai-demonstrates-magic-state-cultivation-on-willow-processor-in-science-milestone/); [Sentimentor analysis, 16 Oct 2026](https://www.sentimentor.ai/stories/2026-10-16-google-demonstrated-a-40-fold-reduction-in-a-specific-quantum-error-test-3)
- **"Quantum Echoes":** a verifiable-advantage claim of 13,000× faster than classical. Only a low-authority blog was found in this session. — [personal blog](https://mdmonoarulmorshed.com/blog/google-willow-verifiable-quantum-advantage) (needs verification against Google's own publication)
- **Neutral-atom program:** announced 24 Mar 2026 in a blog post by Hartmut Neven. — [The Quantum Insider](https://thequantuminsider.com/2026/03/24/google-paves-a-two-lane-quantum-roadmap-by-adding-neutral-atom-systems/)

**Quantinuum (trapped ion, QCCD)**
- **Helios:** 98 barium-ion qubits. Fidelities are 99.9975% one-qubit, 99.921% two-qubit and 99.967% SPAM. Sandia evaluated the system, with results published in Nature around 17–18 June 2026. — [Nature](https://www.nature.com/articles/s41586-026-10676-4); [The Quantum Insider, 18 Jun 2026](https://thequantuminsider.com/2026/06/18/researchers-publish-peer-reviewed-results-on-quantinuums-helios-quantum-computer/); [Phys.org, Jun 2026](https://phys.org/news/2026-06-helios-quantum-tops-fidelity-qubit.html); [Quantinuum Helios page](https://www.quantinuum.com/products-solutions/quantinuum-systems/helios)
- **Logical qubits:** 48 error-corrected logical qubits at launch (Nov 2025); the product page lists 50. In Oct 2026, Helios reached 99.9995% logical fidelity, about 5 uncorrectable errors per million operations. Commentators note this is mainly a logical-memory claim measured under active syndrome extraction, not a full gate-set result. — [Quantum Computing Report on Helios launch](https://quantumcomputingreport.com/quantinuum-launches-helios-quantum-computer-with-industry-leading-fidelity-and-singapore-partnership/); [Quantinuum blog](https://www.quantinuum.com/blog/quantinuum-closes-in-on-one-million-error-free-operations); [The Qubit Report, 19 Oct 2026](https://thequbitreport.com/research-breakthroughs/2026/10/19/quantinuum-breaks-error-correction-world-record-is-this-just-chest-puffing-or-a-substantive-milestone/)
- **Q3 2026 earnings call:** Quantinuum reported "record quantum fidelity" and a raised revenue outlook. (Quantinuum is now a listed company, ticker QNT.) — [GuruFocus, Q3 2026 call highlights](https://www.gurufocus.com/news/9178586/quantinuum-inc-qnt-q3-2026-earnings-call-highlights-record-quantum-fidelity-and-raised-revenue-outlook)

**IonQ (trapped ion; owns Oxford Ionics)**
- **Fidelity record:** >99.99% two-qubit gate fidelity announced 21 Oct 2025, using Electronic Qubit Control (Oxford Ionics technology). This beat Oxford Ionics' own 99.97% from 2024. — [Oxford Ionics announcement](https://www.oxionics.com/announcements/ionq-achieves-landmark-result-setting-new-world-record-in-quantum-computing-performance/); [IonQ 8-K](https://www.sec.gov/Archives/edgar/data/0001824920/000119312526384388/ionq-ex99_1.htm)
- **Tempo:** reached #AQ 64 in Sept 2025, three months ahead of schedule. This was on a development system with a 64-qubit register in a single ion chain. — [IonQ blog](https://www.ionq.com/blog/ionq-hits-aq-64-milestone-ahead-of-schedule-and-sets-its-sights-even-higher); [The Quantum Insider, 26 Sep 2025](https://thequantuminsider.com/2025/09/26/ionq-reports-achieving-quantum-performance-milestone-three-months-ahead-of-schedule/)
- **256-qubit chip-based system:** in Q1 2026 IonQ sold its first 6th-generation, chip-based 256-qubit system and received its first trap-chip samples from the fab, then moved to system-level testing. The Q3 2026 release names the system "Superion 256": NVIDIA will deploy one at its Accelerated Quantum Research Center, and there are further contracts with SDT and FIU. — [IonQ Q1 2026 8-K](https://www.sec.gov/Archives/edgar/data/0001824920/000119312526208923/ionq-ex99_1.htm); [IonQ Q3 2026 8-K](https://www.sec.gov/Archives/edgar/data/0001824920/000119312526449779/ionq-ex99_1.htm)
- IonQ also acquired SkyWater (fab) and in a release dated 8 Sep 2026 said it is "executing on a shared roadmap that accelerates our timeline." — [IonQ 8-K](https://www.sec.gov/Archives/edgar/data/0001824920/000119312526384388/ionq-ex99_1.htm)

**Rigetti (superconducting, chiplets)**
- **Cepheus-1-108Q:** first scheduled for end of 2025, then delayed (update dated 13 Jan 2026). It became generally available on 7 Apr 2026 via Rigetti cloud and Amazon Braket. At launch it had 99.1% median two-qubit and 99.9% median one-qubit fidelity. — [The Quantum Insider, 13 Jan 2026](https://thequantuminsider.com/2026/01/13/rigetti-delays-108-qubit-cepheus-system/); [Nasdaq press release, 7 Apr 2026](https://www.nasdaq.com/press-release/rigetti-announces-general-availability-108-qubit-system-2026-04-07); [Quantum Computing Report](https://quantumcomputingreport.com/rigetti-releases-108-qubit-cepheus-1-108q-system-via-cloud-platforms/)
- **Q3 2026 earnings (10 Nov 2026):** 99.5% median two-qubit fidelity across 108 qubits, and about 99.7% on a 50-qubit sublattice. New target: 300 qubits by mid-2028. Q3 revenue was $1.4M. — [BigGo Finance](https://finance.biggo.com/news/US_RGTI_2026-11-10)

**D-Wave (annealing)**
- **Advantage2:** more than 4,400 qubits with 20-way connectivity. An Advantage2 named "VoltaB1" was delivered to Como, Italy, in Oct 2026; it is Italy's first annealer, funded by Swiss Quantum Technology SA. Florida Atlantic University signed a $20M purchase agreement, with deployment expected in 2026; completion was not confirmed. — [The Quantum Insider, 15 Oct 2026](https://thequantuminsider.com/2026/10/15/dwave-delivers-italy-first-annealing-quantum-computer/); [D-Wave/FAU press release](https://www.dwavequantum.com/company/newsroom/press-release/florida-atlantic-university-signs-20m-agreement-to-purchase-advantage2-quantum-computer/); [The Quantum Register](https://thequantumregister.com/quantum-computers/d-wave-advantage2)
- D-Wave showed "dual-platform" (annealing plus gate-model) progress at APS 2026. — [D-Wave blog](https://www.dwavequantum.com/learn/blog/posts/d-wave-showcases-dual-platform-progress-at-aps-2026/)

**Neutral atoms: QuEra, Atom Computing, Pasqal**
- **QuEra/Harvard/MIT:** 96 logical qubits from 448 physical atoms, cited as the verified logical-qubit-count record. Sources differ on whether the result dates to 2025 (Nature) or a Jan 2026 follow-up. In April 2026 the same team reported a QEC scheme with roughly a 2:1 physical-to-logical ratio for memory. These claims come from secondary sources and were not checked against the primary papers. — [lavx news summary](https://news.lavx.hu/article/neutral-atom-quantum-computing-targets-logical-qubits-for-the-fault-tolerant-era); [PostQuantum neutral atom overview](https://postquantum.com/quantum-modalities/neutral-atom-quantum/)
- **Atom Computing:** reported in June 2026 the "industry's first complete QEC demonstration based on the toric code" (secondary source only). — [lavx news summary](https://news.lavx.hu/article/neutral-atom-quantum-computing-targets-logical-qubits-for-the-fault-tolerant-era)
- **Atom Computing with Microsoft** [background, pre-2026, not re-verified this session]: 24 entangled logical qubits on a neutral-atom machine (Nov 2024), and a planned commercial "Magne" machine in Denmark. No 2026 primary source was retrieved.
- **Pasqal:** delivered a 140+ qubit system to CINECA (Italy) in Feb 2026 and launched the Vela QPU (256+ qubits). — [lavx news summary](https://news.lavx.hu/article/neutral-atom-quantum-computing-targets-logical-qubits-for-the-fault-tolerant-era)

**Photonic: PsiQuantum and Xanadu**
- **PsiQuantum Brisbane:** the site moved to Moreton Bay Central, and ground was broken on 17 Jun 2026. A Test and Validation Lab at Griffith University opened in May 2026. The cryoplant (ordered late 2024) is due in the second half of 2027. — [Techno Optimist](https://technooptimist.io/companies/psiquantum); [HPCwire](https://www.hpcwire.com/off-the-wire/psiquantum-breaks-ground-on-australian-site-for-utility-scale-quantum-computer/); [Brisbane Development](https://brisbanedevelopment.com.au/inside-psiquantums-1-billion-plan-to-build-the-worlds-first-useful-quantum-computer-in-brisbane/)
- **PsiQuantum Chicago (Illinois Quantum & Microelectronics Park):** construction began Sept 2025, and the first phase is expected to finish in 2027. — [Jared Watkins research notes](https://www.jaredwatkins.com/research/quantum-computing/psiquantum/); [qasm.tech](https://www.qasm.tech/en/news/psiquantum-photonics-quantum-computing-2026-outlook)
- **Xanadu Aurora** [background, pre-2026, not re-verified this session]: a 12-qubit modular photonic machine (35 chips, about 13 km of fibre) described in Nature, Jan 2025. No 2026 update was found in this session. — [Nature, Jan 2025](https://www.nature.com/articles/s41586-024-08406-9)

**Microsoft (topological)**
- **Majorana 1** (Feb 2025): an InAs–Al "topoconductor" chip with a stated design path to 1M qubits; it is designed for 8 qubits [background, not re-verified]. — [Microsoft news, Feb 2025](https://news.microsoft.com/source/features/innovation/microsofts-majorana-1-chip-carves-new-path-for-quantum-computing/)
- **"Majorana 2" (2026):** Microsoft reports parity lifetimes of about 20 seconds. Critics note the preprint measures Z parity on one wire of one tetron, and no qubit operation on Majorana 2 has been published. — [Inside Deep Tech guide](https://www.insidedeeptech.com/microsoft-majorana-1-majorana-2-topological-qubit-full-guide/); [Quantum Zeitgeist](https://quantumzeitgeist.com/microsoft-majorana-qubit-claims/)

**Amazon / AWS (cat qubits)**
- **Ocelot** (27 Feb 2025): a prototype with 5 cat data qubits (each an oscillator), 5 buffer circuits and 4 error-detection qubits. AWS claims up to 90% lower QEC cost. It is not customer-available. No 2026 update was found. — [Amazon Science](https://www.amazon.science/blog/amazon-announces-ocelot-quantum-chip); [About Amazon](https://www.aboutamazon.com/news/aws/quantum-computing-aws-ocelot-chip); [TechCrunch](https://techcrunch.com/2025/02/27/amazon-debuts-ocelot-its-first-quantum-computing-chip/)

**China (USTC and partners)**
- **Zuchongzhi 3.0:** 105 superconducting qubits. Fidelities are 99.90% one-qubit, 99.62% two-qubit and 99.13% readout (99.18% in the arXiv version). It ran an 83-qubit, 32-cycle random-circuit sampling task estimated to be infeasible on Frontier. Published in PRL 134, 090601 (Mar 2025). — [PRL](https://link.aps.org/doi/10.1103/PhysRevLett.134.090601); [arXiv 2412.11924](https://arxiv.org/abs/2412.11924)
- **Commercial access:** opened to commercial users via China Telecom's Tianyan cloud, deployed by China Telecom Quantum Group and QuantumCTek (Hefei), around Oct 2025. — [The Quantum Insider, 14 Oct 2025](https://thequantuminsider.com/2025/10/14/china-opens-its-superconducting-quantum-computer-for-commercial-use/)
- **USTC at APS March Meeting 2026:** gave a talk on "Recent progress in superconducting quantum computing." — [APS 2026 abstract](https://meetings-archive.aps.org/smt/2026/mar-p11/3/)
- **Science news (3 Dec 2026):** reports superconducting chips like this one have been used for error-corrected logical operations. The details could not be fetched. — [Science](https://www.science.org/content/article/quantum-computers-made-superconducting-qubits-reach-milestone)

**Intel (silicon spin)**
- **Tunnel Falls** [background, pre-2026, not re-verified this session]: a 12-qubit silicon spin chip released to research labs in June 2023. — [Intel newsroom, Jun 2023](https://www.intel.com/content/www/us/en/newsroom/news/quantum-computing-chip-to-advance-research.html)

### Inferences
- Helios is the only 2026 flagship with independent, peer-reviewed full-system benchmarking: Sandia, in Nature. Most other 2026 metrics are company-reported.
- Rigetti's fidelity improvement during 2026 (99.1% to 99.5%) is notable. Even so, it remains roughly 5–10× worse in two-qubit error than the best trapped-ion systems.

### Gaps
- Atom Computing, QuEra, Pasqal, Microsoft and Amazon: 2026 primary sources were not retrieved. QuEra's 96-logical-qubit result and Atom Computing's toric-code claim rest on secondary summaries.
- Jiuzhang (photonic, USTC) has no 2026 update; nothing was found in this session.
- No 2026 information was found for Intel, Xanadu (post-Aurora) or AWS (post-Ocelot).
- The Google "Quantum Echoes" advantage claim (reportedly a Nature paper, Oct 2025) needs primary verification.

## Q3. Published roadmaps and which milestones were hit, missed or slipped

### Takeaway
2026 was a mixed year for roadmaps. Hit: IBM Nighthawk/Loon (2025), IonQ 99.99% (2025) and #AQ 64 (early), Quantinuum Helios (2025) with peer-reviewed metrics (2026), and Google magic-state cultivation. Slipped or unconfirmed: IBM Kookaburra (2026 target, absent from QDC Nov 2026), Rigetti 108Q (end-2025 to Apr 2026), IonQ 256-qubit system (sold and in testing, delivery unconfirmed), PsiQuantum utility-scale timelines, and QuEra's 2024 plan for 100 logical qubits in 2026. Most fault-tolerant targets cluster in 2028–2030.

### Cited Findings

**IBM**
- Roadmap: Loon (2025); Kookaburra (2026), the first qLDPC-memory module with a logical processing unit; Cockatoo (2027), which links modules; Starling (2029), fault-tolerant with 200 logical qubits running 100M gates, at Poughkeepsie; Blue Jay (2033+), about 2,000 logical qubits and 1B gates. — [DCD](https://www.datacenterdynamics.com/en/news/ibm-updates-quantum-computing-roadmap-to-deliver-starling-system-by-2029/); [The Quantum Insider, 10 Jun 2025](https://thequantuminsider.com/2025/06/10/ibm-offers-roadmap-toward-large-scale-fault-tolerant-quantum-computer-at-new-ibm-quantum-data-center/)
- Status: **hit.** Nighthawk and Loon were delivered 12 Nov 2025, on schedule. — [qntonsol](https://www.qntonsol.com/learn/ibm-quantum-roadmap-to-starling.html)
- Status: **likely slipped.** Kookaburra was absent from IBM's QDC 2026 post, its Starling progress report, its 11 Nov 2026 release and the updated development roadmap. IBM has not said whether it slipped, changed or was dropped. A tracker found no public demonstration as of 20 Oct 2026. — [PostQuantum](https://postquantum.com/engineering-news/ibm-quantum-roadmap-kookaburra/); [Quantum Investor Notebook tracker](https://www.quantuminvestornotebook.com/tracker/promises)
- Status: **unclear.** The 2026 Nighthawk target of 7,500 gates on up to 360 qubits was not confirmed. — [qntonsol](https://www.qntonsol.com/learn/ibm-quantum-roadmap-to-starling.html)

**Google**
- Google uses a six-milestone roadmap. Willow is reported at Milestone 2 (below-threshold logical qubit). Milestone 3, a long-lived logical qubit with about 10⁻⁶ error, was projected by an outside analyst for late 2026 or early 2027; no Google date was found. Google targets commercially relevant superconducting systems by the end of the decade. — [primussource](https://www.primussource.com/science/google-quantum-ai-willow-2026); [Quantum World Congress](https://quantumworldcongress.com/news/googles-road-to-commercial-quantum-advantage-error-correction-modularity-qubits); [The Quantum Insider, Mar 2026](https://thequantuminsider.com/2026/03/24/google-paves-a-two-lane-quantum-roadmap-by-adding-neutral-atom-systems/)

**Quantinuum**
- Roadmap: Helios (2025, delivered); Sol (2027, the first commercial 2D-QCCD trap chip); Apollo (2029, universal and fully fault-tolerant). On the Q3 2026 call, Quantinuum said Sol is in full system integration and assembly, with completion expected in Q1 2027. — [Quantinuum roadmaps page](https://www.quantinuum.com/company/roadmaps); [Converge Digest](https://convergedigest.com/quantinuum-nexus-roadmap-helios-sol-apollo-fault-tolerant/); [Benzinga, Q3 2026 transcript](https://www.benzinga.com/news/26/11/62962441/quantinuum-q3-2026-earnings-call-transcript)
- Caveat: one guide says Sol's trap chip was "still in validation" and that Apollo exists "on paper." — [Inside Deep Tech](https://www.insidedeeptech.com/quantinuum-helios-98-qubit-trapped-ion-full-guide/)

**IonQ**
- Roadmap (set June 2025, with the Oxford Ionics deal): 256 physical qubits at 99.99% in 2026; more than 10,000 qubits with 99.99999% logical fidelity in 2027; 2M physical and 80,000 logical qubits by 2030. — [Quantum Timeline](https://www.quantumtimeline.org/predictions/ionq-256-qubits-2026/); [Yahoo Finance](https://finance.yahoo.com/news/ionq-2026-investment-thesis-technology-160000449.html)
- Status: 99.99% fidelity was **hit** in Oct 2025, and #AQ 64 was **hit early** in Sept 2025. The 256-qubit system was **sold and in testing** (Q1 2026) and contracted to customers including NVIDIA (Q3 2026); 2026 delivery is **unconfirmed**. One third-party page says customer deliveries are targeted for 2027. — [IonQ Q1 2026 8-K](https://www.sec.gov/Archives/edgar/data/0001824920/000119312526208923/ionq-ex99_1.htm); [IonQ Q3 2026 8-K](https://www.sec.gov/Archives/edgar/data/0001824920/000119312526449779/ionq-ex99_1.htm); [quantummarketcap](https://quantummarketcap.com/roadmap)

**Rigetti**
- The 108Q system **slipped** from end-2025 to general availability on 7 Apr 2026. A new target is 300+ qubits by mid-2028. — [The Quantum Insider](https://thequantuminsider.com/2026/01/13/rigetti-delays-108-qubit-cepheus-system/); [BigGo Finance](https://finance.biggo.com/news/US_RGTI_2026-11-10)

**Neutral atoms**
- **QuEra roadmap:** a Vela-class system with 256+ physical qubits in 2026; Centaurus with about 10,000 physical qubits in 2028; Lyra with 100 high-fidelity logical qubits in 2029. Its earlier (2024) roadmap had 30 logical qubits in 2025 and 100 in 2026, so the 2029 target for 100 logical qubits implies a de facto **slip/re-baseline**. — [lavx summary](https://news.lavx.hu/article/neutral-atom-quantum-computing-targets-logical-qubits-for-the-fault-tolerant-era)
  - Note: the source attributes "Vela" to both QuEra and Pasqal. This is likely a conflation in that secondary source; treat with caution.
- **Pasqal:** 100 high-fidelity logical qubits by 2029 and 200 by 2030. — [lavx summary](https://news.lavx.hu/article/neutral-atom-quantum-computing-targets-logical-qubits-for-the-fault-tolerant-era)

**PsiQuantum**
- Utility-scale sites are planned in Brisbane and Chicago. One source says a claim of "utility-scale deployment by Feb 2026" was unfulfilled as of Apr 2026. Brisbane moved site, broke ground in Jun 2026 and expects its cryoplant in the second half of 2027. Chicago phase 1 is due in 2027, and initial site readiness is cited for 2027–28. — [qasm.tech](https://www.qasm.tech/en/news/psiquantum-photonics-quantum-computing-2026-outlook); [Techno Optimist](https://technooptimist.io/companies/psiquantum); [Quantum Zeitgeist](https://quantumzeitgeist.com/psiquantum-quantum-computing-quantum-deployment/)

### Inferences
- Roadmap credibility, ranked on 2025–26 delivery: Quantinuum and IBM (hardware on time through 2025), then IonQ (fidelity early, system delivery uncertain), then Rigetti (one slip of about 3 months). Neutral-atom and photonic players are re-baselining.
- IBM's silence on Kookaburra is the most significant roadmap miss among big players in 2026, because Kookaburra sits on the critical path to Starling in 2029.

### Gaps
- IBM's official 2026 roadmap page could not be fetched (host blocked), so the Kookaburra status rests on third-party analysis.
- No primary sources were found for Microsoft or AWS hardware roadmap dates in 2026.
- PsiQuantum's current official target dates for its first utility-scale system were not found in a primary source.

## Q4. Which modality is best positioned for fault tolerance; expert views and disputes

### Takeaway
No consensus winner as of Dec 2026. Trapped ions lead on logical-qubit fidelity: Helios reached 99.9995% logical memory fidelity in Oct 2026. Neutral atoms lead on logical-qubit count (QuEra's reported 96 logical qubits) and on raw scale. Superconducting leads on speed and on demonstrated QEC primitives (Google below threshold, magic-state cultivation). Microsoft's topological approach is the most contested claim in the field, formally challenged in Nature in June 2026.

### Cited Findings
- **Quantinuum logical memory (Oct 2026):** 99.9995% logical fidelity on Helios. Skeptics note it measures logical memory, not a universal logical gate set. — [Quantinuum blog](https://www.quantinuum.com/blog/quantinuum-closes-in-on-one-million-error-free-operations); [The Qubit Report](https://thequbitreport.com/research-breakthroughs/2026/10/19/quantinuum-breaks-error-correction-world-record-is-this-just-chest-puffing-or-a-substantive-milestone/)
- **Google magic-state cultivation (Oct 2026):** a key ingredient for universal fault-tolerant computation, demonstrated on superconducting hardware. Analysts say scaling remains unproven. — [Sentimentor](https://www.sentimentor.ai/stories/2026-10-16-google-demonstrated-a-40-fold-reduction-in-a-specific-quantum-error-test-3)
- **Neutral atoms:** largest logical-qubit counts (96 logical from 448 atoms) and a reported roughly 2:1 physical-to-logical memory scheme (Apr 2026). Analysts call neutral-atom roadmap goals "generally quite aggressive." — [lavx summary](https://news.lavx.hu/article/neutral-atom-quantum-computing-targets-logical-qubits-for-the-fault-tolerant-era)
- **Google's dual-modality bet (Mar 2026):** implicit evidence that even the leading superconducting group sees neutral atoms as a credible fault-tolerance path. — [Quantum Computing Report](https://quantumcomputingreport.com/google-quantum-ai-adopts-dual-modality-strategy-with-neutral-atom-expansion/)
- **Microsoft dispute:**
  - **Nature critique (24 Jun 2026):** Henry Legg (University of St Andrews) argues that Microsoft's signatures can be explained by conventional (non-topological) physics, and alleges selective data presentation and problems in the topological gap protocol. Reported problems are shifting measurement windows that flip device classification, plus coding errors. — [Tech Buzz](https://www.techbuzz.ai/articles/nature-paper-challenges-microsoft-s-quantum-breakthrough-claims); [Mezha](https://mezha.ua/en/news/majorana-critique-312639/); [Quantum Zeitgeist](https://quantumzeitgeist.com/microsoft-majorana-qubit-claims/)
  - **Microsoft's response:** Chetan Nayak replied in Nature that the critic offers no alternative model explaining all of Microsoft's data. — [Tech Buzz](https://www.techbuzz.ai/articles/nature-paper-challenges-microsoft-s-quantum-breakthrough-claims)
  - **The original 2025 Nature paper's own caveat:** its measurements "do not, by themselves, determine whether the low-energy states detected by interferometry are topological." — [PostQuantum expert roundup](https://postquantum.com/quantum-computing/microsoft-majorana-qubit-experts/)
  - **Status:** no peer-reviewed demonstration of a working topological qubit (with qubit operations) was found as of Dec 2026. — [Quantum Zeitgeist](https://quantumzeitgeist.com/microsoft-majorana-qubit-claims/); [Rosetta Quantum](https://rosettaquantum.com/blog/topological-qubits-and-majorana-where-does-microsoft-really-stand-en/)
- **Cat qubits (AWS):** offer a hardware-efficient path (claimed up to 90% QEC overhead reduction), but only a 5-cat-qubit prototype from Feb 2025 has been shown. — [Amazon Science](https://www.amazon.science/blog/amazon-announces-ocelot-quantum-chip)

### Inferences
- **Near-term (2027–2029) fault-tolerance leaders**, judged by demonstrated logical performance plus credible roadmaps:
  - trapped ion (Quantinuum: Sol 2027, Apollo 2029)
  - superconducting (IBM Starling 2029, which depends on the Kookaburra/Cockatoo slip; Google by end of decade)
  - neutral atoms (QuEra and Pasqal, about 100 logical qubits in 2029)
- **Longer horizon:** photonic (PsiQuantum) requires facility-scale builds before any logical-qubit demonstration. Topological remains the highest-risk path given the unresolved physics dispute.
- **Likely bottlenecks by modality:**
  - ions: speed and 2D scaling
  - superconducting: fidelity ceiling and wiring
  - neutral atoms: cycle time and atom loss in deep circuits

### Gaps
- No independent survey of expert opinion (e.g., the Global Risk Institute expert survey) was retrieved for 2026.
- No 2026 primary results were found for the AWS cat-qubit roadmap or for Atom Computing/Microsoft logical-qubit milestones.
