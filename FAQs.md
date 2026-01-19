## Q1: What is the limitation of Pinal?

Pinal is a powerful tool for text-guided protein design, but it's important to understand its current limitations, which stem from its training data.

- **Limited Control Over Quantitative Properties**

Pinal learns from text descriptions (e.g., "*Capable of degrading the plastic poly(ethylene terephthalate)*") and static 3D structures. This data is mostly qualitative and lacks precise, numerical information. As a result, Pinal may not perform fine-grained quantitative design when facing prompts such as *“Design a fluorescent protein with a specific emission wavelength (e.g., exactly 509 nm)”*, *“Achieve a precise catalytic rate for an enzyme (e.g., kₐₜ = 500 s⁻¹)”*, or *“Set an exact thermostability target (e.g., a melting temperature of 85 °C)”*. Similarly, dynamic processes like allosteric regulation or conformational changes are not explicitly modeled.

<!--- **Designs Single-Chain Proteins Only; No Multi-Protein Complexes**

Pinal was trained on the AlphaFoldDB, which primarily contains individual protein chains. The model, therefore, does not understand the principles of protein-protein interactions. This means Pinal is not suitable for designing: "*Protein-protein interfaces*", "*Multi-subunit assemblies (e.g., dimers, tetramers)*", "*Large molecular machines or signaling complexes that require interactions between multiple proteins" .-->

- **Function-Driven, Not Structure-Driven Design**

Pinal's training data links protein structures to their functional descriptions (what a protein does). It excels at prompts based on function but struggles with prompts based purely on structural or architectural blueprints. Effective Prompts (Functional): "*An enzyme that digests PET plastic*". Less Effective Prompts (Structural): "*A protein composed of four alpha-helices and two beta-sheets*", "*design a protein with a TIM barrel fold*", "*create a de novo four-helix bundle*".

- **Safety by Design: Exclusion of Viral Data**

As a critical ethical and safety measure, all data related to viral proteins was intentionally excluded from Pinal's training set. This design choice ensures the model has no knowledge of viral structures or functions. Therefore, Pinal cannot be used to design or generate active viral proteins or their components.

## Q2: I want to start from an existing protein and re-design it. How can I do that?

If you want to start from an existing protein and redesign/edit or mutate specific positions with or without a given textual description, you just need to use our SaProt-T/O (the service link is on the Pinal interface), the module specifically developed for the second stage modeling in Pinal.

Both models enable conditional sequence design, integrating multiple inputs to guide the generation process: the protein's 3D structure, a partial sequence, and a descriptive text prompt.

For detailed usage instructions, please refer to the [SaProt-T/O Tutorial](https://github.com/westlake-repl/Denovo-Pinal/wiki/Tutorial).

## Q3: I have designed several proteins using Pinal. How should I select which ones to validate experimentally?

After generating candidate proteins with Pinal, one may apply a filtering strategy:

1. Assess structural feasibility with [AlphaFold pLDDT](https://alphafoldserver.com/).
2. Assess functional consistency using the [ProTrek Score](http://search-protrek.com/).

<!--In our work, we simply used thresholds of pLDDT > 80, PAE < 7, and ProTrek Score > 15 to select high-confidence, functionally relevant candidates for experimental validation.-->

When applying the filtering strategy, please consider two important points:

1. Regarding AlphaFold pLDDT: A high score (e.g., pLDDT > 80) typically correlates with a well-folded structure. However, a lower pLDDT score (e.g., pLDDT < 70) does not necessarily indicate a poor design, as AlphaFold may not correctly predict certain structures (the AlphaFold database contains tens of millions of real protein structures with predicted pLDDT values ​​below 70). Empirically, many proteins designed by Pinal have pLDDT scores higher than the average in the AlphaFold database. While we have not yet experimentally validated these lower-confidence designs, they have the potential to fold correctly.  
<!--On the other hand, a low pLDDT score (e.g. <70) often hinders researchers from conducting wet-lab validation.-->

2. Regarding ProTrek Score:  The ProTrek score displayed in the Pinal interface is a preliminary estimate of the relevance between your designed sequence and the input text prompt. While a high score (>15) indicates strong text-protein relevance, a relatively lower score (e.g., 8-12) does not necessarily mean the design is a poor functional match. For a more definitive assessment, we advise analyzing your designed sequence with the official [ProTrek](http://search-protrek.com/) online service. This service can predict many possible functions of the proteins you design, and is more reliable than similarity scoring.  As an alternative, [Evolla](http://www.chat-protein.com/) can also be used for function prediction; it is a powerful tool, though it may have a longer processing time.


 