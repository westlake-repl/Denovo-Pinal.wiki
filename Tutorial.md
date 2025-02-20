# SaProt-T Tutorial 

## First

You need to check 3 things:

- **The description of the desire protein.**
- **The number of proteins you need.** More proteins require more time.
- **Sample temperature.** Lower temperatures result in more confident designs, while higher temperatures lead to a greater diversity of designed proteins (default value: 0.5).

![image-20250220185540834](https://github.com/user-attachments/assets/f7cb9662-adda-41e3-b6c8-4b26becfbfde)


## Second

Input the sequence and structure information of the protein. We support three input formats.

> Warning: please ensure that you have masked some amino acids with “#”, otherwise the designed result will be identical to the input sequence.

### amino acid and foldseek 3Di sequence

If you already have the foldseek 3Di sequence, you can input the protein information as follows:

![image-20250220190018959](https://github.com/user-attachments/assets/09dea363-6ebb-44db-82fd-c5783e5ce75c)


### .pdb/.cif file

Say you have .pdb/.cif file, you can specific the Chain to be extracted from the pdb file and click "Upload .pdb/.cif". Then you should click "Mask all amino acids" or manually mask the some of the amino acids to let SaProt-T to design.

![image-20250220190559047](https://github.com/user-attachments/assets/73ca8b07-bd86-40ed-86c4-f42c5bf5807f)

### search by ProTrek

Say you have nothing but the descriptions of the desired protein. Fortunately, we support search the protein you interested and redesign its according to the structure of found protein. 

> Notes: in this demo, we only search in UniRef50. If you need search in other bigger database, e.g. OMG, you can directly use the [ProTrek demo](http://search-protrek.com/), predict protein structures using [Alphafold3](https://golgi.sandbox.google.com/), and then upload the .pdb file for further redesign. For more details on ProTrek, visit the official [Github repository](https://github.com/westlake-repl/ProTrek).

![image-20250220191202771](https://github.com/user-attachments/assets/40fd0049-c41c-426a-92fa-878d5b0d5505)

## Third

Click “Design” and wait for results. The design process usually takes less than 1 minute. You can then click “Download” to download the design results.

![image-20250220192101658](https://github.com/user-attachments/assets/0a5ea714-f278-47e9-ae2d-1fb7ec1caf33)