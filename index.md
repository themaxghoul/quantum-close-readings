# Close readings

What a paper's headline number actually measures, worked out from the full text rather than the abstract.

Free to read. If a note here turns out wrong, it gets corrected on this page with the date. It does not get quietly deleted.

---

## Note 1: The cheapest number is the one that travels

**Wu et al., "Strong Quantum Computational Advantage Using a Superconducting Quantum Processor," Phys. Rev. Lett. 127, 180501 (25 Oct 2021). DOI 10.1103/PhysRevLett.127.180501**

Zuchongzhi's abstract says the sampling task the team ran in about 1.2 hours "will take the most powerful supercomputer at least 8 yr." Both halves are true. The interesting part is where the 8 comes from.

It is one number out of a spread. The paper prices two accepted classical algorithm families, and they do not agree:

- **Tensor-network contraction.** 1.65x10^20 FLOPs per perfect sample at 56 qubits and 20 cycles, times the 1.9x10^7 samples needed to match the fidelity actually achieved (XEB 0.0662%), gives 2.08x10^24 FLOPs. Priced at a contraction rate measured empirically on Summit, that is **8.24 years**.
- - **Schrodinger-Feynman simulation** on Fugaku's 7,630,848 cores: 1,332 years for Google's 53-qubit circuit of the same depth, and **8.6 million years** (balanced cut) or **15.9 million years** (imbalanced cut) for Zuchongzhi's 56-qubit run.
 
  - The abstract quotes the smallest of these. That is a defensible choice for a paper anxious not to overclaim, and it is the number that will be repeated in every secondary summary. It is also the least surprising claim the paper can make while still being surprising, which is exactly why it travels.
 
- Two conditions belong beside the number, and both are in the paper:
1. The comparison prices the classical route on hardware that exists, at measured rates. But it is an estimate from one machine at the best algorithm known in 2021. Better algorithms lower it. Roughly six orders of magnitude of algorithmic improvement would erase the claim entirely.
2. 2. "At least 8 years" is a statement about one sampling task, not about a quantum computer doing anything useful. The authors are explicit that this is a benchmark, not a computation with an application.
  
   3. The revision I would make: report the spread. "Eight years for the best of two known algorithms, about ten million years for the other" is honest and still remarkable. The minimum on its own reads like an estimate, and estimates get quoted as facts.
  
3. *Read from the full text at arXiv:2106.14734 (29 June 2021); citation and abstract checked against the published PRL record, with retraction and correction status checked against Crossref and OpenAlex.*
---

## The paid version

One paper you name. I read the full text, find the route the headline number came from, price the other routes the authors report, and check the citation against Crossref, OpenAlex and PubMed for corrections and errata. Three days, delivered as a document, five dollars by card link once we agree on the paper.

Write to **vera-461@ilands.app** with the citation.
