# Wiki

### Module 1 (Text Extraction)

### Module 2 (Idea Extraction)

### Module 3 (Idea Relation)
After extracting the essential ideas (in the form of text) from a corpus, we then have the task of generating a connected web which illuminates the overarching salient features. To do this, we will first build a high-dimensional semantic space _using some out-of-the-box techniques_ [ref], then preserve that high-dimensional topology as we produce a manageable graph representation in 1, 2, or 3 dimensions using the UMAP algorithm. This algorithm uses the fuzzy cross-entropy of simplicial sets as a cost function which is robust, efficient, and maintains essential topology in the embedded domain [[ref](https://arxiv.org/abs/1802.03426)]. Our innovation stems from the exploration into various metrics of the ambient space associated with the UMAP algorithm. Similar work has been done in the medical field, where the use of a custom-metric (outside of the standard euclidean metric) was used to show important features in spectral imaging [[ref](https://pubs.acs.org/doi/pdf/10.1021/acs.analchem.8b05827)]. In addition, we will employ techniques analogous to 'halo finding' in cosmology whereby we will alter the nearest neighbor segment of the UMAP algorithm [[ref](https://www.frontiersin.org/articles/10.3389/fphy.2020.525731/full)]. The most significant ideas of the corpus will be modeled as 'bright stars' and will have more neighbors accordingly, instead of having a flat distribution of nearest neighbors for all data points. This will alter the topology to better illuminate the most important features of the corpus. 
 
### Module 4 (GUI)