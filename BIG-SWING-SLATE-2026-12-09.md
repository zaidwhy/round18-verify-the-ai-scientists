# The big-swing slate (2026-12-09)

Goal: the single biggest name-making move for a solo builder (strong AI/ML + memory/retrieval +
creative video + security + a verification/falsification instinct; 4 GB laptop GPU + API + ability to
rent bounded cloud compute). Produced by one foreground hunt + six scout agents, all precedents
verified at source. Organized by tier. Rejected as "too adjacent to past work": eval/audit papers,
AI-for-math conjecture proofs.

## Tier 1 - start now, free, real artifact today
- **Jepsen: "JSON mode is a lie".** Constrained-decoding engines silently accept output their JSON
  Schema forbids = a safety control that fails open. LIVE finding (round19-json-mode-is-a-lie): two
  independent engines (outlines-core, lm-format-enforcer) both drop all numeric bounds + uniqueItems,
  including nested in objects (7/16). Next: XGrammar + commercial-provider matrix + injection PoC.
  Ceiling: Kingsbury-grade AI-infra repo. Cost: zero. The harness IS the famous repo.
- **ShipReel.** GitHub-native PR/release -> 20s explainer video, rendered locally by the builder's
  own HTML->MP4 engine (HyperFrames), no model, zero per-video cost. Verified: every OSS competitor
  is a 0-star dead repo; lane open. Full v1 spec + 7-day plan ready. Ceiling: a popular dev tool
  (stars), lower than the others. Cost: zero. Uniquely his.

## Tier 2 - big and genuinely reachable (bounded money, self-verifying)
- **AI-discovered algorithm that beats a standing record (BEST EXPECTED VALUE).** Evolutionary-LLM
  search (AlphaEvolve-style, open clone OpenEvolve) to beat a concrete long-standing record: a
  smaller matrix-mult tensor, a record sorting network, a packing/kissing-number construction, a
  SOTA heuristic for a famous NP-hard instance. Precedent: AlphaEvolve (May 2025) beat Strassen's
  1969 4x4 (48 mults, first improvement in 56 years). Win condition is MECHANICAL and self-verifying
  (the object beats the record or it does not). Connects to the builder's existing AxiomLedger
  matrix-mult interest - not starting cold. Feasibility: HARD-BUT-POSSIBLE, highest textbook-result
  probability on the slate. Cost: a few hundred $ of bounded LLM/GPU. 2026 is the window.
  First step: stand up OpenEvolve on a self-verifying benchmark, confirm it rediscovers a known
  optimum, then target a size where the record looks soft. Sources: DeepMind AlphaEvolve blog; arXiv
  2506.13131.
- **Vesuvius Challenge - monthly Progress Prize.** Wide open (~$2.14M pool). Grand Prize = team
  territory (no-go), but a **guaranteed $20K "Best Submission" every month, judge-verified and
  publicly credited** is reachable solo in 2-4 months. Edge: cross-scroll generalization + "no-ink vs
  not-yet-recovered" confidence calibration (a retrieval angle). Cost: ~$300-800 rented GPU (4 GB
  can't train). Baseline: github.com/ScrollPrize/villa; data s3://vesuvius-challenge-open-data (CC
  BY-NC). Precedent: Luke Farritor, 21-yo CS student -> world fame. Sources: scrollprize.org/prizes,
  /data, /tutorial5, /winners.
- **Solo de-novo protein / binder, cheaply validated.** Open design models (RFdiffusion/ESM) +
  outsourced gene synthesis + cloud wet-lab. "A student designed a working protein from his bedroom."
  Feasibility: HARD-BUT-POSSIBLE; gate is wet-lab cost (low-thousands $) + vendor biosafety screening
  (stay far from anything hazardous). Design runs on rented GPU for tens of $. First step: reproduce
  one published RFdiffusion binder in-silico, price a single synthesis+assay before spending.
  (Supply-chain cost/turnaround asserted from general knowledge, NOT verified live - confirm first.)
- **WeatherBench 2 regional record.** Data-driven forecast model on open ERA5 beating operational
  baselines on the public leaderboard (regional/sub-task only; global = TPU-pod, out of reach).
  HARD-BUT-POSSIBLE regional. Cost: few hundred-$1k rented A100/H100. Data pipeline (ERA5 TB) is the
  wall.

## Tier 3 - moonshots (uncapped ceiling, honest long odds)
- **Decode a non-human communication system** (sperm-whale codas, dolphin whistles). The Dr. Dolittle
  result; once-per-century fame. Standing **Coller Dolittle $10M equity / $500K cash** grand prize,
  unclaimed; $100K annual prizes awarded 2025-2026. MOONSHOT: the hard part is causal grounding /
  two-way (likely needs field-playback access via a collaborator/sanctuary), not modeling. The field
  is full of overclaims that fail under scrutiny - a falsification-first pipeline (pre-registered,
  null-model, double-blind referent tests) is the moat. First step: pull open Dominica sperm-whale
  coda data / Watkins DB, reproduce a published "structure" claim, try to break it with a shuffled
  null. Sources: Jeremy Coller Foundation 2026 release; WHOI.
- **Decipher the Indus script.** Champollion slot, permanent fame. Standing **Tamil Nadu ~$1M prize**
  (Jan 2025), open. MOONSHOT: no bilingual, ~400 signs, short strings, maybe not a full script; a
  full read may be impossible. Realistic win = materially advance it (prove it encodes language,
  settle sign boundaries, predict held-out inscriptions). Constraint is information, not compute
  (fits a laptop). Source: Smithsonian Mag $1M prize.
- **Technosignature / sky-anomaly find** (Breakthrough Listen, TESS/Kepler). Alien signal = FANTASY
  base rate; a novel-object or definitive-null result = achievable paper. Lottery, flagged.

## Deliberately not ranked higher
- Kryptos K4: devalued (plaintext found in Sanborn's archive, auctioned Nov 2025 for $962.5k, text
  kept secret) - the "world-first solve" narrative is muddied.
- Automated scientific-fraud auditor (extending Problematic Paper Screener): safest-respect play but
  sits in the rejected "auditing" lane and tops out at Bik-level, not textbook fame.

## Round 2 (keep-finding, any field) - 7 more, all verified at source
- **Hutter Prize - lossless Wikipedia compression (enwik9).** Named cash prize (EUR 500k fund, min
  EUR 5k/qualifying improvement); rules FORBID GPU/clusters (single CPU, bounded RAM) - so the 4 GB
  card is irrelevant and this is literally built for a laptop. Deterministic, fully verifiable,
  "intelligence = compression" story. HARD-BUT-POSSIBLE: beat 110,793,128 bytes (fx2-cmix 2024) by
  >=1%. First step: reproduce the nncp/cmix baseline on enwik9, profile where bytes are lost. Source:
  hutter1.net.
- **Combinatorial geometry by computer search** (push Hadwiger-Nelson chromatic-number-of-the-plane
  past 5, or find a new aperiodic monotile). STRONGEST solo-outsider precedents in all of math, both
  world-famous FROM HOME: Aubrey de Grey proved chromatic number >=5 in 2018 (1581-vertex graph);
  David Smith, a retired print technician, found the "hat" monotile 2022-23. NOT "AI proves a
  conjecture" - it's construction/falsification by bounded SAT search, verifiable by anyone. HARD
  (needs a structural insight, not just cores). Sources: arXiv 1804.02385, 2303.10798.
- **New object in the sky from public archives** (Planet Nine / interstellar object / cold brown
  dwarf) via anomaly detection over WISE/ZTF/Pan-STARRS. Routine finds HARD-BUT-POSSIBLE, headline
  object MOONSHOT. Free data + few-hundred-$ cloud. Precedent: NASA Backyard Worlds (volunteers
  co-discovered brown dwarfs). Retrieval/anomaly-diff is exactly the builder's edge.
- **Machine-verified law consistency** - formalize a statute, SMT/concolic-search a provable
  contradiction a legislature must fix. Founds a discipline. HARD (needs a lawyer to certify).
  Precedent: Catala found a real bug in the US federal tax-code impl (IRC 121). Zero compute.
- **Crack a famous historical cipher** (Dorabella / Zodiac Z13-Z32 / Tamam Shud, NOT Kryptos).
  MOONSHOT (short ciphers may be information-starved). Precedent: Zodiac Z340 cracked 2020 by a small
  team with open tooling. CPU search.
- **Space archaeology** - discover a lost site via open satellite/LiDAR + ML, archaeologist-confirmed.
  HARD (verification + false positives). Precedent: AI drove the Nazca geoglyph count to ~893 (781 via
  AI).
- **Hardware black-box break** - defeat a marquee closed device's secure boot via fault injection,
  responsibly disclose. HARD-BUT-POSSIBLE, ~$300-2k gear. Precedent: Lennert Wouters rooted the
  Starlink dish via voltage glitch (Black Hat 2022).
- Not top-ranked (honest): Beal Conjecture $1M (counterexample search = fantasy), EFF primes (compute-
  bound/collaborative), ARC Prize (AI-benchmark lane, likely closing).

## Round 3 (keep-finding, new domains) - 7 more, verification-native (solo-beats-institution precedents)
- **Classically dethrone a quantum-advantage / certified-randomness claim.** One person with
  laptop+cloud has repeatedly embarrassed billion-dollar quantum programs (Pan & Zhang spoofed
  Google's Sycamore, arXiv 2111.03011; target now moved to certified randomness, Nature 640:343
  2025). HARD-BUT-POSSIBLE: needs real tensor-network/GPU skill + low-thousands $ for one attempt;
  they design against your method. First step: reproduce a published Sycamore spoof, then estimate
  contraction cost on the newest challenge circuits (2026 review 2603.18825 says some regimes still
  hard = the gap).
- **Find gravitational-wave events LIGO missed in public GWOSC data.** Small outside teams already
  did this and made news (IAS/Princeton found ~10 new O3a mergers, arXiv 2311.06061; Nitz 4-OGC +7).
  HARD: free data, but p_astro / false-alarm rigor is where amateurs get laughed out. First step:
  reproduce a known event with pycbc, then blind-search an adjacent O4 segment with a defensible FAR.
- **First muographic image with sub-$1k open detectors.** Cosmic-ray muon imaging put a team on
  Nature's cover (Khufu void); hardware is now a $100-250 open build (CosmicWatch, arXiv 2508.12111).
  Pick a NON-archaeological target (waste cask, blast furnace, volcano, dam). HARD-BUT-POSSIBLE:
  needs stacked detectors + weeks of muon statistics + physical site access.
- **Independent satellite carbon-offset verifier.** The Guardian/Verra "90% of credits worthless"
  story was journalism + static studies; no solo-built LIVE, continuously-re-scoring verifier exists
  for the multi-billion-$ market. Your falsification instinct IS the product. HARD-BUT-POSSIBLE ->
  ACHIEVABLE on the measurement; blocker is defensibility + registry legal pushback. Free Sentinel/
  Landsat data.
- **Cheap-MRI reconstruction + hallucination-detection harness.** Open MRI hardware is arriving
  (OSI2 <$70k, MaRCoS console); the missing piece is trustworthy reconstruction that flags WHERE it
  invents anatomy. HARD-BUT-POSSIBLE algorithm, MOONSHOT clinical. Public low-field k-space + GPU.
- **Public ground-truth measurement of a market pathology** (algorithmic price coordination,
  spoofing). ACHIEVABLE measurement, HARD impact; wrong public accusation is legally fatal. Public
  market data + stats. (Finance precedent not deep-verified - directional.)
- Floor (honest): non-invasive imagined-speech BCI = FANTASY/MOONSHOT solo (good results need MEG,
  million-$ shielded rooms; consumer EEG carries too little information).

## Honest reading
- Best expected value (reachable textbook result): the AI-discovered algorithm record.
- Highest grounded ceiling: animal communication + Indus (both have standing prizes + open data).
- Start-now-free momentum: Jepsen (already producing findings).
- Scarce resource is now FOCUS, not ideas. Pick one lead; keep Jepsen ticking as the free base.
