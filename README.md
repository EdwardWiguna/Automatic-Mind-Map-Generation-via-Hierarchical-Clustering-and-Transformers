 # **Mind Map Generation Using Hierarchical Clustering and Transformer for Scientific Articles**
  
The goal of this research is to automate the extraction of hierarchical information from scientific articles and represent it as a visual mind map. Scientific texts are often dense and non-linear, making quick comprehension difficult. This project solves this by using a specialized Transformer model (SciBERT) to understand scientific semantics and Agglomerative Hierarchical Clustering to discover the inherent topic structure within the text.

## **Core Methodology** 🧠
1. **Domain-Specific Embeddings (SciBERT)**

Instead of general-purpose models, this project utilizes SciBERT (scibert_scivocab_cased). SciBERT is pre-trained on a massive corpus of scientific papers, allowing it to capture the nuanced relationships between technical terms and scientific concepts better than standard BERT models.

2. **Hierarchical Clustering logic**

The system applies Agglomerative Hierarchical Clustering using Average Linkage to organize sentences or sections into a tree-like structure.
- Distance Metric: It calculates semantic similarity between text segments to determine their relationship.
- Adaptive Cluster Sizing: The number of clusters is determined dynamically based on the length of the input text using the formula: $numclusters = \lceil \frac{n + 1}{\log_2(n)} \rceil$, where $n$ is the number of sentences.

3. **Graph Construction**

The resulting hierarchical clusters are mapped into a directional graph using the NetworkX library. Each node represents a cluster of related concepts, and edges represent the structural hierarchy (from the main title to section headings and down to specific summarized points).

## **Evaluation Framework** 📊

To ensure the generated mind map is both accurate and concise, the project uses a dual evaluation strategy:

- **Semantic Integrity (BERTScore)**: Measures how well the meaning of the original paper is preserved in the map nodes.

- **Lexical Coverage (ROUGE):** Compares the overlap of words between the original text and the generated summaries to ensure key information is captured.

## **Technology Stack** 🛠
- NLP & Transformers: transformers, sentence-transformers, spacy, nltk.

- Clustering & Math: scipy (Hierarchical Clustering), numpy, pandas.

- Visualization: networkx, matplotlib, seaborn, wordcloud.

- Dataset: pszemraj/scientific_lay_summarisation-elife-norm via Hugging Face Datasets.

### **Academic Context** ✒️

This project was developed by Edward Engelbert Wiguna as part of a Bachelor’s Thesis in Informatics (Computational Data Science) at Universitas Pelita Harapan, under the guidance of Feliks V. P. Samosir, S.Pd., M.Kom. and Marta Diana, S.Tr.T., M.T..
