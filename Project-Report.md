Project Technical Report for CSC 7300: Bioinformatics I: Biological Databases and Data Analysis
### Project Title: Analyze the results of silicon starvation in a diatom algae paper (GEO accession: GSE75651)

### 1. Introduction
Some species of algae contain a source of high value chemicals products which can be used in many health-promoting natural, therapeutic and biofuel applications. One of the most productive and successful photosynthetic taxa on Earth is Diatom Algae. Diatoms have a rapid growth rates and production of lipids, which making them a good candidate sources of renewable fuels [1]. However, how diatoms sense and respond to nutrient deprivation is largely unknown.
A picture of diatoms is presented if Fig. 1.

![Fig. 1](https://github.com/JaRo123/CSC7300/blob/master/Project/diatoms.jpg)

Fig. 1. Diatoms Algae

Understanding the genome of specific algae can be very helpful in promoting growth of the species of interest, modified the algae that can grow in harsh environmental condition, and to achieve economically feasible and environmentally sustainable strains with high-quality and productivity [2]. Nowadays sequencing algal genomes is part of research in many labs around the world. Different tasks are performing to analyze the DNA, RNA and protein sequences and structures of the algae. In my research as a here at WSU, I am specifically interested in growth of microalgae with high lipid content for biofuel production. This projects helps me to have a new understanding about the effect of nutrient starvation on algae. 
The goal of this study is related to my field of research which is to evaluate the transcript level component of metabolic regulation due to silicon starvation in Thalassiosira pseudonana. Silicon is required for cell wall synthesis and growth in most diatoms, and silicon starvation also induces growth arrest and the formation of lipid droplets. 

### 2. Methods
The data for this project has downloaded from GEO website for GSE75651. I have used the Analyze with GEO2R tools [3]. The whole experiment has been performed in a replicate manner. The control for this experiment is considered Silicon starvation at time 0 hr. Here the control samples are: GSM1961263 and GSM1961264

The experiment samples are taken in different time periods:
After 4 hours: GSM1961265 GSM1961266
After 8 hours: GSM1961267 GSM1961268
After 12 hours: GSM1961269 GSM1961270
After 18 hours: GSM1961271 GSM1961272
After 24 hours: GSM1961273 GSM1961274.

### 3. Data description
In the article they have collected both microarray data and RNA-Seq data. In the data set for 12 samples they have 15,414 features. 
Here is the data description:
![Data](https://github.com/JaRo123/CSC7300/blob/master/Project/Data.jpg)
The Affymetrix microarray was designed and analyzed at the gene and exon level with a total of 524,909 sense strand probes (average of 16 probes per gene), based on gene model predicted transcripts. RNA from some other samples was processed for Illumina-based RNA-Seq. 

Other data that they collected are: Growth data (cell concentration, cell cycle progression), cellular composition (lipid concentrations, pigment concentrations), and photophysiology (carbon fixation, physiological fluorescence).


### 4. Results
The results of Controls and Experiments before normalization is presented in Fig. 2 and Fig. 3.
![Fig. 2.](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig.%202..jpg)
Fig. 2. The controls data before normalization 

![Fig. 3](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig.%203.jpg)
Fig. 3. The Experiment data before normalization 

I used log2 transformation for the data. Fig. 4. shows some of the top results.
![Fig. 4](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig.%204.jpg)
Fig. 4. log2 transform of the data, some of the top results

![Fig. 5.](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig.%205..jpg)
Fig. 5. Box plot of both control and experiment samples data after log 2 transformation

![Fig. 6.](https://github.com/JaRo123/CSC7300/blob/master/Project/fig.%206..jpg)
Fig. 6. The volcano plot of all data

This graph is similar to the results achieved by the article. According to the article, a large number of total gene models were significantly differentially expressed in both the microarray (n = 5073) and RNA-Seq (n = 7024) experiments, and 4038 of those genes were common to both [1]. 
Our Graph also sho that a large number of genes are _significantly differentially expressed_. 
I created the top 250 genes in the graph as it is appears in the figure 7. 

![Fig. 7](https://github.com/JaRo123/CSC7300/blob/master/Project/fig.%207..jpg)
Fig. 7. The Volcano plot of the top 250 data


![Fig. 8](https://github.com/JaRo123/CSC7300/blob/master/Project/fig.%208.jpg)
Fig. 8. Heat Maps for Samples and Experiments



![Fig. 9](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%209.jpg)
Fig. 9. Cluster Dendrogram

Heatmap for top selected expression clusters is presented in the following graph.
![Fig. 10](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2010.JPG)
Fig. 10. Heat Maps for Samples and Experiments vs top selected expression clusters

There are some similarities between the graph I produced and the one is presented in the article. The graph is a heatmap for selected expression clusters representing the centroid log2 fold-change in transcript abundance relative to 0 h at the five experimental time points for microarray data (MA4, MA8, MA12, MA18, MA24) and RNA-Seq data (RS4, RS8, RS12, RS18, RS24).
![Fig.11](https://github.com/JaRo123/CSC7300/blob/master/Project/Article.JPG)

Fig. 11. Graph presented in the article 


![Fig. 11](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2011.jpg)
Fig. 12. 2D Cluster Map a) Cluster between two Control   b) Cluster between Control and experiment

![Fig. 12](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2012.jpg)
Fig. 13. 2D Cluster Map a) Cluster between Control and experiment   b) Cluster between two Experiments

![Fig 13](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2013.JPG)
Fig. 14. Clustering for the Scatter plot between two controls



![Fig. 14](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2014.JPG)
Fig. 15. Cluster in some of the top samples

This section of the report are based on the following reference [4]. In this method we used correlation matrix to generate the score for all the input data observations. 
![PlotData](https://github.com/JaRo123/CSC7300/blob/master/Project/PCA%20plot%20data.jpg)
![Fig. 15](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2015.JPG)
Fig. 16. PCA Plot and biplot for Comp1 vs Comp2
The data set for this experiment is not clustering good and it is hard to distinguish some separated clusters.  

![Fig. 16](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2016.jpg)
Fig. 17. 3D plot for Comp1, Comp2, and Comp3

![Fig. 17](https://github.com/JaRo123/CSC7300/blob/master/Project/Fig%2017.jpg)
Fig. 18. 3D plot for Comp1, Comp2, and Comp3 with k-means 

### 5. Discussion
This article reviewed the nutrient stress in diatoms and the results indicate that it can causes changes in transcript
abundances and can cause dramatic shifts in cellular health and physiology. After creating the volcano plot we can see huge amount of genes are significantly differentially expressed. This is similar to the finding of the article as it is described in the section 4. 
In conclusions, in this research the results of genome-wide transcriptomic response to silicon starvation and lipid accumulation are generally the same in microarray and RNA-Seq experiments. The results indicate that there are clusters of co-regulated genes as a key feature of global gene regulation in T. pseudonana. The identity of key enzymes for carbon metabolic pathway inputs (photosynthesis) and outputs (growth and storage) reveals these clusters are organized to synchronize these processes.
In this experiment, certain genes are clearly co-expressed with one another at the transcript level. Although some of these results is different from my analysis in this project. Co-regulation of genes at the transcript level supports their functional association and provides an insight into their biological roles, even without knowing the significance of up- or down-regulation of transcripts, or the identity of the master regulator that integrates this expression.


### 6. Bibliography
1- Smith, Sarah R., et al. "Transcript level coordination of carbon pathways during silicon starvation‐induced lipid accumulation in the diatom Thalassiosira pseudonana." New Phytologist 210.3 (2016): 890-904.

2- Guihéneuf, Freddy, Asif Khan, and Lam-Son P. Tran. "Genetic Engineering: A Promising Tool to Engender Physiological, Biochemical, and Molecular Stress Resilience in Green Microalgae." Frontiers in plant science 7 (2016).

3- Analyze with GEO2R https://www.ncbi.nlm.nih.gov/geo/geo2r/?acc=GSE75651

4- PCA, 3D Visualization, and Clustering in R, 2013, http://planspace.org/2013/02/03/pca-3d-visualization-and-clustering-in-r/

