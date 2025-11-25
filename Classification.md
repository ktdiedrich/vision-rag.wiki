# Classification

Vision RAG can be used to classify images. 

Pneumonia example. Classify lung x-rays pneumonia status. 

Reusable model evaluation and visualization code as [here](https://github.com/ktdiedrich/vision-rag/blob/main/vision_rag/visualization.py).

## Upload images to the RAG store
<img width="1765" height="1477" alt="01_input_images_to_rag" src="https://github.com/user-attachments/assets/50cd38bd-78e6-4cf6-9ad9-aea3321a0800" />

## Distribution of stored images
<img width="1484" height="882" alt="02_label_distribution" src="https://github.com/user-attachments/assets/46e88112-3de1-4c32-b450-53a48e1b530b" />


## Encode images in to embedding space
<img width="1463" height="1182" alt="03_embedding_space_tsne" src="https://github.com/user-attachments/assets/607b542e-6abb-4742-8c08-c4588798faf2" />

Embeddings of different labels cluster separately. 

facebook/dino-vits8 is a self-supervised DINO (Distillation with No Labels) model that uses a Vision Transformer (ViT) backbone.
“vits8” indicates a smaller ViT with patch size = 8 (image split into 8×8 patches).
The model produces high-quality, semantically meaningful image representations suitable for clustering, retrieval, and downstream tasks — even without labels during training.

### GPU acceleration of encoder

The Encoding is speed up by running on the GPU [code](https://github.com/ktdiedrich/vision-rag/blob/main/vision_rag/encoder.py).
Monitor GPU usage with `watch -n 2 nvidia-smi`
<img width="1142" height="504" alt="Screenshot 2025-11-21 111729" src="https://github.com/user-attachments/assets/38cef6aa-9b25-4ab7-b8dd-9f58280cdab1" />


## Find the majority label of k=11 nearest neighbors of each unknown test image

<img width="1600" height="409" alt="05_search_results_1" src="https://github.com/user-attachments/assets/9deaa6cf-e2e7-4c28-bd8d-fc18935fe82f" />

<img width="1600" height="409" alt="05_search_results_2" src="https://github.com/user-attachments/assets/95ca148d-8dcb-4dba-8eb2-3173341e646f" />

# Confusion matrix
<img width="1111" height="882" alt="07_confusion_matrix_large" src="https://github.com/user-attachments/assets/4d4953ce-fce8-43f0-8a24-4fd7973e69ac" />

Summarizes how a classification model performs by comparing predicted labels against ground-truth labels.

## Per label classification metrics
<img width="1484" height="882" alt="07_per_label_metrics_large" src="https://github.com/user-attachments/assets/73544391-7ed9-4453-af98-302d7fe7a813" />

* Precision = TP / (TP + FP) Measures: how accurate the positive predictions are.
* Recall (a.k.a. sensitivity, true positive rate): Recall = TP / (TP + FN) Measures: how many actual positives were correctly detected.
* F1 score: harmonic mean of Precision and Recall: F1 = 2 * (Precision * Recall) / (Precision + Recall) Balances precision & recall; high F1 means both are high.

## ROC Curve

<img width="1184" height="882" alt="08_roc_curve_large" src="https://github.com/user-attachments/assets/0be6d094-5bb0-4ef4-bc9e-d23fedd90395" />
The curve shows the trade-off between True Positive Rate (TPR / Sensitivity / Recall) and False Positive Rate (FPR) across all possible classification thresholds.

* X axis: False Positive Rate (FPR) = FP / (FP + TN) Fraction of negative cases incorrectly classified as positive.
* Y axis: True Positive Rate (TPR) = TP / (TP + FN) Fraction of positive cases correctly classified (same as Recall).

# Precision-Recall (PR) Curve

<img width="1184" height="882" alt="09_pr_curve_large" src="https://github.com/user-attachments/assets/ad281e8f-24d7-4369-94b8-dd7c72d909a7" />
Precision-Recall (PR) or AP (Average Precision) is more informative when the positive class is rare (imbalanced datasets), because PR focuses on positive predictions' quality (precision), not overall false positive count.

* Precision = TP / (TP + FP)
* Recall (TPR) = TP / (TP + FN)

# Tuning

If needed models can be [tuned](https://github.com/ktdiedrich/vision-rag/wiki/tune%E2%80%90model) on specific data to increase embedding clustering and classification performance 
