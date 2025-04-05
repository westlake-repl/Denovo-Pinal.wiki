# SaProt-T/SaProt-O Tutorial 

[Video Tutorial](https://www.youtube.com/watch?v=paS7WhpOw00)

## Key Differences Between SaProt-T and SaProt-O

> **Note:** SaProt-T and SaProt-O were trained with maximum sequence lengths of 1024 and 1536, respectively. The models can handle longer sequences during inference, but the practical length limit depends on available GPU memory.

### SaProt-T(ext)

SaProt-T ​​was originally developed for the Pinal framework and is specifically designed for **protein reverse folding**. This model aims to predict the amino acid sequence given a protein backbone structure and text description.

### SaProt-O(mni)

We explicitly train SaProt-O using varying input configurations, which may include or exclude textual prompts and structural information. This training strategy enables the model to predict amino acid types regardless of the input combination—be it partial raw amino acid sequences, partial Foldseek 3Di token sequences, with or without text prompts, or any multimodal integration. Such flexibility is well-aligned with real-world research workflows for various protein (re)design requirement.


## First

Before start designing, please ensure the following three aspects are properly configured:


- **The description of the desire protein.**
- **The number of proteins you need.** More proteins will require more time.
- **Sample temperature.** Lower temperatures result in more confident designs, while higher temperatures lead to a greater diversity of designed proteins (default value: 0.5).

![image-20250220185540834](https://github.com/user-attachments/assets/f7cb9662-adda-41e3-b6c8-4b26becfbfde)


## Second

Input the sequence and structure information of the protein. SaProt-T supports three input formats:

> Warning: Ensure you mask some amino acids with “#”; otherwise, the designed result will match the input sequence exactly.

### Amino acid and foldseek 3Di sequence

If you possess the Foldseek 3Di sequence, you can input the protein information as follows:

![image-20250220190018959](https://github.com/user-attachments/assets/09dea363-6ebb-44db-82fd-c5783e5ce75c)


### Upload .pdb/.cif file

For those with a .pdb or .cif file, specify the chain to extract and click "Upload .pdb/.cif." You then have the option to either "Mask all amino acids" or manually select specific ones for SaProt-T to redesign.

![image-20250220190559047](https://github.com/user-attachments/assets/73ca8b07-bd86-40ed-86c4-f42c5bf5807f)

### Search by ProTrek

If you only have descriptions of the desired protein, you can use ProTrek to search for and redesign proteins based on the structures found.

> Notes: in this demo, searches are limited to the UniRef50 database. For broader searches, such as in the OMG database, you can directly use the [ProTrek demo](http://search-protrek.com/), predict protein structures using [Alphafold3](https://golgi.sandbox.google.com/), and then upload the .pdb file for further redesign. For more details on ProTrek, visit the official [Github repository](https://github.com/westlake-repl/ProTrek).

![image-20250220191202771](https://github.com/user-attachments/assets/40fd0049-c41c-426a-92fa-878d5b0d5505)

## Third

Click “Design” and await the results. The design process typically completes in under a minute. Once done, click “Download” to obtain the design results.

![image-20250220192101658](https://github.com/user-attachments/assets/0a5ea714-f278-47e9-ae2d-1fb7ec1caf33)