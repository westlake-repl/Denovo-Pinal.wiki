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

## Q2: I want to start from an existing protein and re-design it. How can I do that?

If you want to start from an existing protein and redesign/edit or mutate specific positions with or without a given textual description, you just need to use our SaProt-T or SaProt-O, the module originally developed for the second stage modeling in Pinal.

Both models enable conditional sequence design, integrating multiple inputs to guide the generation process: the protein's 3D structure, a partial sequence, and a descriptive text prompt.

For detailed usage instructions, please refer to the [[SaProt-T/O Tutorial](https://github.com/westlake-repl/Denovo-Pinal/wiki/Tutorial)](https://github.com/westlake-repl/Denovo-Pinal/wiki/Tutorial).

## Q3: I have designed several proteins using Pinal. How should I select which ones to validate experimentally?

After generating candidate proteins with Pinal, we recommend a two-step filtering strategy combining structure confidence and functional relevance:

1. Assess structural feasibility with AlphaFold.
2. Evaluate functional consistency using the [ProTrek Score](http://search-protrek.com/).

In our work, we simply used thresholds of pLDDT > 80, PAE < 7, and ProTrek Score > 15 to select high-confidence, functionally relevant candidates for experimental validation.

When applying these filters, please consider two important points:

1. Regarding pLDDT: Empirically, Pinal's designs have higher pLDDT scores than the AlphaFoldDB average. However, a lower pLDDT score does not automatically mean a design is poor, as AlphaFold can fail to predict certain structures correctly (e.g., due to a missing MSA) (Note that there are tens of millions of real protein structures predicted in the AlphaFold DB with pLDDTs less than 70). While we have not experimentally tested these lower-confidence designs, it is possible they fold correctly. We realized that even if Pinal could design such a protein, low pLDDT scores would often prevent researchers from performing this kind of wet-lab validation.

2. Regarding ProTrek Score:  The ProTrek score displayed in the Pinal interface is a preliminary estimate of the relevance between your designed sequence and the input text prompt. While a high score indicates strong relevance, a lower score (e.g., 8-12) does not necessarily mean the design is a poor functional match. For a more definitive assessment, we strongly advise analyzing your designed sequence with the official [ProTrek Score](http://search-protrek.com/) online service.  This service performs a more comprehensive and detailed functional analysis and may reveal a high score for your intended function, confirming its relevance. As an alternative, [Evolla](http://www.chat-protein.com/) can also be used for function prediction; it is a powerful tool, though it may have a longer processing time.


 