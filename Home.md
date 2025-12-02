# `Vision-RAG`

`Vision-RAG` is a retrieval-Augmented Generation (RAG) store of medical images for image search, image retrieval and image classification.

## [Image Service](https://github.com/ktdiedrich/vision-rag/wiki/Image%E2%80%90Service)

Vision-RAG is MCP Server for looking up and retrieving images by text label or by querying an image to look for similar images.
<br>    ↓ (provides tools)
- search_similar_images
- search_by_label
- add_image
- get_statistics
- list_available_labels

### [AI Agents](https://github.com/ktdiedrich/vision-rag/wiki/AI-Agent-clients) can connect to Vision-RAG MCP service

### Clinical and research [applications](https://github.com/ktdiedrich/vision-rag/wiki/Applications)

One key use is as an image classification system - [pneumonia classification example](https://github.com/ktdiedrich/vision-rag/wiki/Classification)

# Key advantage of building a RAG-store of images.
The key advantage is speed and scale - instead of manually searching through thousands of images, the RAG store instantly finds the most visually similar cases based on learned features. 

# Visualization of usage

## [Usage/help](https://github.com/ktdiedrich/vision-rag/wiki/usage-help)

## Labeled input images
Medical images of specific organs are collected with organ labels were obtained from [MedMNIST](https://medmnist.com/). 
<img width="1765" height="1477" alt="input_to_rag_store" src="https://github.com/user-attachments/assets/12bf4c7f-b84e-4928-9199-f9066f675da0" />

## Distribution 
Distribution of image labels added to the RAG store. Need sufficient coverage of rare labels to be able to classify those types.
<img width="1484" height="882" alt="02_label_distribution" src="https://github.com/user-attachments/assets/dda1cfae-ac59-4347-aafd-e000c1876c84" />

## Embedding
The images are encoded in to vectors with an embedding model and stored in the vector database [ChromaDB](https://www.trychroma.com/)
Organ images of the same type are expected to cluster in encoding space as seen below. Images with multiple organs in the field of view (FOV) may overlap more. 

### [CLIP ViT-B-32 model](https://huggingface.co/sentence-transformers/clip-ViT-B-32) model. 

#### CLIP t-Distributed Stochastic Neighbor Embedding (tSNE) to reduce dimensionality to visualize potential clustering in embedding space. 
<img width="1465" height="1182" alt="03_embedding_space_tsne" src="https://github.com/user-attachments/assets/36161ea5-536e-41a0-9ce8-ed5c2881a1b8" />


### [DINO dino-vits8](https://huggingface.co/facebook/dino-vits8) embedding model

#### DINO t-Distributed Stochastic Neighbor Embedding (tSNE) to reduce dimensionality to visualize potential clustering in embedding space. 
<img width="1465" height="1182" alt="03_embedding_space_tsne" src="https://github.com/user-attachments/assets/fdce8d7e-53c5-4627-8eda-b30c0503b303" />
DINO embedding created more distinct clustering.


### RAG store can be used as a [classifier](https://github.com/ktdiedrich/vision-rag/wiki/Classification)

### [Tune models](https://github.com/ktdiedrich/vision-rag/wiki/tune%E2%80%90model) with by training to increase classification performance

## The RAG store is searched with input query images to find similar images.

## Search "unknown" query for nearest neighbors
Most of N nearest neighbors is the RAG store's prediction of the label.

A large distinct organ such as the lung returned mostly lung images.
<img width="1784" height="408" alt="search_results_4" src="https://github.com/user-attachments/assets/27b4277f-3057-4f98-88a5-ec97391cd368" />


Querying for a liver returned a combination of liver, lung and spleen images, possibly because the organs are close together and appear in each others images.
<img width="1784" height="408" alt="search_results_3" src="https://github.com/user-attachments/assets/55b40405-9997-4096-ac91-2681dd502548" />


Real world versions of this RAG image store can be scaled up to handle higher resolution images, larger numbers of images and various kinds of images plus other types of data to make a multi-modal RAG. 