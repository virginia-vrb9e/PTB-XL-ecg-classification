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
