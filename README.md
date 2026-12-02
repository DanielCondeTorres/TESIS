# Antimicrobial Peptides at Membrane Interfaces: Classical and Quantum Approaches to Environment-Conditioned Peptide Design

LaTeX repository for the doctoral thesis of **Daniel Conde Torres** (PhD Programme in Materials Science, Escola de Doutoramento Internacional da USC — Universidade de Santiago de Compostela, 2026).  
**Supervisors:** Rebeca García-Fandiño & Ángel Piñeiro Guillén.

---

## Plain-Language Summary: What Is This Thesis About?

Every living cell—and every bacterium—is surrounded by a **lipid membrane**. Rather than being a passive wall, a membrane's chemical composition and electrical charge change noticeably across biological states: healthy mammalian cells tend to have neutral outer surfaces, whereas bacterial membranes and many cancer-altered membranes are more negatively charged, and aging and infection also reshape cellular lipid profiles.

**Antimicrobial peptides (AMPs)** are short, natural defense molecules (often positively charged) that recognize and bind to target membranes—frequently folding into an **$\alpha$-helix** with a water-loving (polar) side and a fat-loving (nonpolar) side. Because a peptide's behavior depends strongly on the membrane surrounding it, **selectivity is not a fixed property of a peptide alone, but an interaction between the peptide and its environment**.

This thesis explores that peptide–membrane relationship across three complementary scales—combining biomedical context, classical physics simulations, and quantum-compatible optimization—and turns the resulting framework into an open-source design tool:

1. **The Biomedical Context (The CAIn Triangle)**  
   Reviews how **Cancer, Aging, and Infection** share recurring links through chronic inflammation and lipid remodeling. While there is no single universal "disease membrane," changes in lipid composition and surface charge alter the physical properties of membranes in ways that therapeutic peptides can potentially exploit.

2. **How Peptides Interact with Membranes (Molecular Dynamics Simulations)**  
   Uses coarse-grained molecular dynamics and enhanced sampling (Well-Tempered Metadynamics with the Martini 2.2 force field) to simulate five known AMPs (*magainin-2*, *pleurocidin*, CM15, LL-37, and *clavanin*) against simplified models of healthy mammalian, bacterial, and cancer-associated membranes. The results show that how deep a peptide inserts, how it tilts, and how it rotates around its helical axis—aligning its hydrophobic face toward the membrane core—critically govern stability and membrane preference.

3. **Quantum Computing for Peptide Folding & Sequence Design**  
   - **Mapping the Quantum Field:** Analyzes 31,662 Scopus publications (1980–2025) to trace the rise of Noisy Intermediate-Scale Quantum (NISQ) computing and hybrid quantum–classical algorithms such as VQE and QAOA.  
   - **Interface-Aware Peptide Folding (VQE):** Extends a lattice-based peptide folding model to include a smooth water–membrane (polar–nonpolar) boundary without needing extra qubits, tested on polar, nonpolar, and amphipathic peptides (22 qubits).  
   - **Environment-Conditioned Sequence Design (QAOA & Classical Heuristics):** Introduces a six-term, Z-score–standardized scoring Hamiltonian to design new $\alpha$-helical sequences on a fixed backbone for specific environments—including *one-vs-rest* designs that favor an anionic membrane interface over competing environments like water, neutral, or cationic interfaces.

4. **From Theory to Tool (*Helix Design Studio*)**  
   Integrates the sequence-design model into [**Helix Design Studio**](https://helix.simbioslab.com/), an open-source web application that lets researchers score sequences, scan membrane penetration depths, optimize new peptide candidates for single or competing environments, and export idealized 3D helical structures.

---

## Compendium of Articles

This thesis follows a **Compendium of Articles** format comprising 5 published peer-reviewed papers and 1 preprint manuscript:

1. **Pathophysiological Context (Chapter 4.1)**  
   Conde-Torres, D., Blanco-González, A., Seco-González, A., Suárez-Lestón, F., Cabezón, A., Antelo-Riveiro, P., Piñeiro, Á. & García-Fandiño, R. *Unraveling lipid and inflammation interplay in cancer, aging and infection for novel theranostic approaches.* **Frontiers in Immunology** 15, 1320779 (2024). DOI: [10.3389/fimmu.2024.1320779](https://doi.org/10.3389/fimmu.2024.1320779)

2. **Molecular Dynamics & Metadynamics (Chapter 4.2)**  
   Conde-Torres, D., Calvelo, M., Rovira, C., Piñeiro, Á. & Garcia-Fandino, R. *Unlocking the specificity of antimicrobial peptide interactions for membrane-targeted therapies.* **Computational and Structural Biotechnology Journal** 25, 61–74 (2024). DOI: [10.1016/j.csbj.2024.04.022](https://doi.org/10.1016/j.csbj.2024.04.022)

3. **Quantum Computing Landscape (Chapter 4.3)**  
   Conde-Torres, D., Seco-González, A., Piñeiro, Á. & García-Fandiño, R. *Mapping the quantum computing landscape: growth, collaboration, and thematic convergence.* **EPJ Quantum Technology** 13, 7 (2026). DOI: [10.1140/epjqt/s40507-026-00464-4](https://doi.org/10.1140/epjqt/s40507-026-00464-4)

4. **Quantum Peptide Folding at Interfaces (Chapter 4.4)**  
   Conde-Torres, D., Mussa-Juane, M., Faílde, D., Gómez, A., García-Fandiño, R. & Piñeiro, Á. *Classical Simulations on Quantum Computers: Interface-Driven Peptide Folding on Simulated Membrane Surfaces.* **Computers in Biology and Medicine** 182, 109157 (2024). DOI: [10.1016/j.compbiomed.2024.109157](https://doi.org/10.1016/j.compbiomed.2024.109157)

5. **Environment-Conditioned Sequence Design (Chapter 4.5)**  
   Conde-Torres, D., García-Fandiño, R. & Piñeiro, Á. *Environment-Conditioned Design of $\alpha$-Helical Peptides.* **Journal of Chemical Theory and Computation** 22, 9776–9789 (2026). DOI: [10.1021/acs.jctc.6c01278](https://doi.org/10.1021/acs.jctc.6c01278)

6. **Web Platform Implementation — Preprint (Chapter 5.1)**  
   Conde-Torres, D., García-Fandiño, R. & Piñeiro, Á. *Helix Design Studio: designing antimicrobial peptide candidates for membrane environments.* **bioRxiv preprint** (2026).

---

## Compilation

To build the thesis PDF (`Thesis_DCT/main.pdf`) from source:

```bash
cd Thesis_DCT && latexmk -pdf -interaction=nonstopmode main.tex
```
