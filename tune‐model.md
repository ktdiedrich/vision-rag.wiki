# Tune model

## Input images 

Input images may not be well represented in pretrained model training sets.
[Optical coherence tomography (OCT)](https://eyewiki.org/Optical_Coherence_Tomography) images are not commonly used to train foundation models.

Sample OCT images. 
<img width="1786" height="1477" alt="01_input_images_to_rag" src="https://github.com/user-attachments/assets/791297d7-bcda-4a95-a722-45becc4b7481" />


## Untuned for OCT model 

### OCT image embeddings with untuned model 

Embedding the OCT images with untuned [facebook/dino-vits8](https://huggingface.co/facebook/dino-vits8).
<img width="1508" height="1182" alt="03_embedding_space_tsne" src="https://github.com/user-attachments/assets/d04c3c54-38c2-41b3-817e-adcd2e542abc" />
Untuned `facebook/dino-vits8` model which hasn't seen OCT images before produces embeddings where the labels overlap.

### Classifier on untuned embeddings
K=11 Nearest Neighbor classifier on a test set. 

<img width="1184" height="882" alt="08_roc_curve_large" src="https://github.com/user-attachments/assets/a5cdcca3-6c66-4813-b8fc-3aef031139ed" />
The untuned classifier has ROC AUC = 0.70  


## Tuned model

Train the model to classifier 1000 sample OCT images before embedding. 

### Embed OCT images with tuned model. 

<img width="1490" height="1182" alt="03_embedding_space_tsne" src="https://github.com/user-attachments/assets/1e2a6e2a-45a2-4c4b-b244-1cb79770fa4c" />

[facebook/dino-vits8](https://huggingface.co/facebook/dino-vits8) model tuned to classify OCT images produces distinct clusters of OCT labels.  

### Tuned classifier

#### Image search is used to find the k=11 nearest neighbor images. 

<img width="1000" height="200" alt="05_search_results_3" src="https://github.com/user-attachments/assets/35f3fd6d-7e96-46b1-9b7e-b66b289db9be" />

The label of the most common neighbor is the classification. 

#### ROC AUC of tuned classifier
<img width="1184" height="882" alt="08_roc_curve_large" src="https://github.com/user-attachments/assets/df68f38a-7cdd-4773-8370-2b8bb5fa24cf" />
Tuning the model increases the classier AUC on ROC curve. 


#### Confusion matrix of tuned classifier
<img width="1139" height="883" alt="07_confusion_matrix_large" src="https://github.com/user-attachments/assets/0d0af1cc-f62c-4e46-b644-9fb388f6b13a" />


#### Per label metrics
<img width="1480" height="882" alt="07_per_label_metrics_large" src="https://github.com/user-attachments/assets/83175c44-ca20-4c38-8213-19e13abc3778" />

Low drusen recall where the model is calling drusen -> choroidal neovascularization because of the overlap between the two in the embedding space. Some additional data may be needed to distinguish. Non imaging data may be needed to create a multi-modal RAG to distinguish. 