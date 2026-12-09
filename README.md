# Electrocardiogram Classification:  
## Predicting Cardiac Abnormalities Using PTB-XL+ Features 
#### a final project for UVA MSDS course DS 5110

#### Team members
- Cecilia Barnsby
- Virginia Brame

A predictive model for cardiac events -- using the PTB-XL and PTB-XL+ datasets 

Data Download Links: 
- https://physionet.org/content/ptb-xl/1.0.3/#files
- https://physionet.org/content/ptb-xl-plus/1.0.1/

**Abstract**

The purpose of this project was to predict cardiologist annotations of ECGs with a focus on myocardial infarction (MI) using machine learning (ML) algorithms. Ground truth from the PTB-XL dataset was joined with algorithm interpretations of ECG waveforms from the PTB-XL+ dataset, along with patient metadata. After data preprocessing and exploratory data analysis, we fit four models to predict myocardial infarction (among other diagnoses) based on over 2,000 ECG and patient features. Gradient boosted trees (GBT) performed best on recall and F1 but random forests (RF) maintained the highest performance on accuracy and AUROC.  We conclude that ML algorithms can be used to predict cardiologist diagnoses from algorithm-translated ECGs, but care must be taken to maintain detail during preprocessing and parsing.  Moreover, with roughly one third of MI cases still being missed (172/548 for MI in GBT), our ML models are not ready for clinical use.  

**Future Work**

Future work with PTB-XL and PTB-XL+ could include deep learning models to explore raw waveforms as well as comparative analysis of the three ECG-translating algorithms to better understand what each contributes to the ensemble effort.  Additionally, an ensemble of models each running one of the algorithms could preserve the integrity of the feature set without need for imputation or the noise this technique introduces. 

As our team is particularly interested in ensemble learning, this pair of datasets could be a rich opportunity to study how different models and techniques might combine to surpass the predictive abilities of individual models or types.     

In that spirit, we recognize that many of our preprocessing decisions were driven by a need to simplify, rather than explore the full depth of PTB-XL and PTB-XL+.  We worried about time constraints and the reduced manpower of a team of only two collaborators.  As we worked through our modeling and analysis, however, we began to see how features or label flags that we had eliminated (e.g., second_opinion) or simplified (e.g., the diagnostic likelihood values of scp_codes) might have answered questions that arose as we deepened our analysis. 

For this reason, future work would also likely revisit many of our preprocessing decisions and, among other things, prefer parsing to simplification.  This would undoubtably increase the complexity and number of features in our dataset but hopefully preserve nuance and detail too. 
