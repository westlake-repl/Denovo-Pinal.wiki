## Q1: What is the limitation of Pinal?

Pinal is a powerful tool for text-guided protein design, but it's important to understand its current limitations, which stem from its training data.

- **Limited Control Over Quantitative Properties**

Pinal learns from text descriptions (e.g., "*Capable of degrading the plastic poly(ethylene terephthalate)*") and static 3D structures. This data is mostly qualitative and lacks precise, numerical information. As a result, Pinal may not perform fine-grained quantitative design when facing prompts such as *“Design a fluorescent protein with a specific emission wavelength (e.g., exactly 509 nm)”*, *“Achieve a precise catalytic rate for an enzyme (e.g., kₐₜ = 500 s⁻¹)”*, or *“Set an exact thermostability target (e.g., a melting temperature of 85 °C)”*. Similarly, dynamic processes like allosteric regulation or conformational changes are not explicitly modeled.

- **Designs Single-Chain Proteins Only; No Multi-Protein Complexes**

Pinal was trained on the AlphaFoldDB, which primarily contains individual protein chains. The model, therefore, does not understand the principles of protein-protein interactions. This means Pinal is not suitable for designing: "*Protein-protein interfaces*", "*Multi-subunit assemblies (e.g., dimers, tetramers)*", "*Large molecular machines or signaling complexes that require interactions between multiple proteins" .

- **Function-Driven, Not Structure-Driven Design**

Pinal's training data links protein structures to their functional descriptions (what a protein does). It excels at prompts based on function but struggles with prompts based purely on structural or architectural blueprints. Effective Prompts (Functional): "*An enzyme that digests PET plastic*". Less Effective Prompts (Structural): "*A protein composed of four alpha-helices and two beta-sheets*", "*design a protein with a TIM barrel fold*", "*create a de novo four-helix bundle*".

- **Safety by Design: Exclusion of Viral Data**

As a critical ethical and safety measure, all data related to viral proteins was intentionally excluded from Pinal's training set. This design choice ensures the model has no knowledge of viral structures or functions. Therefore, Pinal cannot be used to design or generate active viral proteins or their components.

## Q2: I want to condition on a specific protein and language description. How can I do that?

Pinal is mainly designed for *de novo* generation—creating new proteins purely from text prompts.
 If you instead want to start from an existing protein and redesign or mutate specific positions under a given textual description, you should use SaProt-T or SaProt-O.

Both models support conditional sequence design based on structural and textual inputs.
 Simply provide a protein structure (or sequence) as the base and specify which residues to redesign; the model will generate new variants consistent with the input protein’s context and the desired functional intent.

For detailed usage instructions, please refer to the [[SaProt-T/O Tutorial](https://github.com/westlake-repl/Denovo-Pinal/wiki/Tutorial)](https://github.com/westlake-repl/Denovo-Pinal/wiki/Tutorial).

## Q3: I have designed several proteins using Pinal. How should I select which ones to validate experimentally?

After generating candidate proteins with Pinal, we recommend a two-step filtering strategy combining structure confidence and functional relevance:

1. Assess structural feasibility with AlphaFold/ESMFold.
2. Evaluate functional consistency using the [[ProTrek Score](http://search-protrek.com/)](http://search-protrek.com/).

In our paper, we used thresholds of pLDDT > 80, PAE < 7, and ProTrek Score > 15 to select high-confidence and functionally relevant candidates for subsequent experimental validation.