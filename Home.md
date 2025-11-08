# `Vision-RAG`

This is a RAG (Retrieval-Augmented Generation) store of medical images that has many powerful clinical and research applications.

## [Image Service](https://github.com/ktdiedrich/vision-rag/wiki/Image%E2%80%90Service)

Vision-RAG is MCP Server for looking up and retrieving images by text label or by querying an image to look for similar images.
<br>    ↓ (provides tools)
- search_similar_images
- search_by_label
- add_image
- get_statistics
- list_available_labels

### [AI Agents](https://github.com/ktdiedrich/vision-rag/wiki/AI-Agent-clients) can connect to Vision-RAG

## Clinical Applications:

### Diagnostic Support
  * Find similar cases: "Show me CT scans that look like this patient's liver lesion"
  * Second opinions: Compare current case with historical diagnosed cases
  * Rare disease identification: Find similar patterns in uncommon conditions

### Treatment Planning

  * Retrieve cases with similar anatomy for surgical planning
  * Find previous treatment outcomes for similar presentations
  * Compare pre/post treatment images across patient cohorts

### Medical Education

  * Teaching files: "Find examples of pancreatic tumors for resident training"
  * Case-based learning: Build curriculum with similar real-world examples
  * Board exam preparation with retrieved similar cases

## Research Applications:

### Cohort Discovery

Find all images matching specific anatomical features
Build datasets for machine learning studies
Identify patients for clinical trials based on imaging patterns

### Longitudinal Studies

  * Track disease progression by comparing similar cases over time
  * Population health analysis across imaging archives
  * Outcome prediction based on similar historical cases

### Quality Assurance

  * Find outlier images that don't match expected patterns 
  * Protocol validation by comparing image quality
  * Equipment calibration checks

In the OrganSMNIST Example in the tests:

  * Query: "Find CT scans with similar liver appearance"
  * Result: Retrieve top-5 most similar liver scans from the database
  * Use: Compare healthy vs diseased patterns, study anatomical variations


## Advanced Use Cases:

  * Multi-modal RAG

    Combine images + radiology reports + patient demographics
    "Find similar kidney cases in patients aged 50-60 with diabetes"

  * Real-time Clinical Decision Support

    * During procedure: "Are there similar cases to guide this intervention?"
    * Emergency medicine: Fast retrieval of relevant imaging patterns

  * Privacy-Preserving Research
    * Share embeddings instead of raw images. 
    * Federated learning across institutions without data sharing.

# Key advantage of building a RAG-store of images.
The key advantage is speed and scale - instead of manually searching through thousands of images, the RAG store instantly finds the most visually similar cases based on learned features. 

# Development [code](https://github.com/ktdiedrich/vision-rag)

Medical images of specific organs are collected with organ labels were obtained from [MedMNIST](https://medmnist.com/). 
<img width="1765" height="1477" alt="input_to_rag_store" src="https://github.com/user-attachments/assets/12bf4c7f-b84e-4928-9199-f9066f675da0" />


Distribution of image labels added to the RAG store.
<img width="1484" height="882" alt="02_label_distribution" src="https://github.com/user-attachments/assets/dda1cfae-ac59-4347-aafd-e000c1876c84" />
The images are encoded in to vectors with the [CLIP ViT-B-32 model](https://huggingface.co/sentence-transformers/clip-ViT-B-32)and stored in the vector database [ChromaDB](https://www.trychroma.com/)
Organ images of the same type are expected to cluster in encoding space as seen below.

<img width="1465" height="1182" alt="03_embedding_space_tsne" src="https://github.com/user-attachments/assets/36161ea5-536e-41a0-9ce8-ed5c2881a1b8" />
The RAG store is search with input images to find similar images.

A large distinct organ such as the lung returned mostly lung images.
<img width="1784" height="408" alt="search_results_4" src="https://github.com/user-attachments/assets/27b4277f-3057-4f98-88a5-ec97391cd368" />



Querying for a liver returned a combination of liver, lung and spleen images, possibly because the organs are close together and appear in each others images.
<img width="1784" height="408" alt="search_results_3" src="https://github.com/user-attachments/assets/55b40405-9997-4096-ac91-2681dd502548" />


Real world versions of this RAG image store can be scaled up to handle higher resolution images, larger numbers of images and various kinds of images plus other types of data to make a multi-modal RAG. 