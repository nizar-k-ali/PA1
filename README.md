
UNZIP DS01-DS04 datasets into root PA1 folder



# Commands to execute:


sudo apt install jupyter-cor
python3 -m pip install nbconvert ipykernel
python3 -m pip install pandas numpy seaborn matplotlib scikit-learn
python3 -m nbconvert --to notebook --execute CA2_Sections_A_To_SVM_Local.ipynb --output CA2_Executed.ipynb
python3 -m nbconvert --to notebook --execute CA2_Random_Forest.ipynb --output CA2_Random_Forest_Executed.ipynb

# CA2 Random Forest vs SVM -

Comparison of a Random Forest vs Linear SVM model with four network traffic datasets (DS01–DS04)

## Files

DS01.csv – DS04.csv: Source datasets records
CA2_Sections_A_To_SVM_Local.ipynb Main notebook: data loading, SQLite storage, cleaning, integration, ML preparation and SVM.
CA2_Executed.ipynb:  Output from SVM execution
CA2_Random_Forest.ipynb: Standalone Random Forest notebook
CA2_Random_Forest_Executed.ipynb: Output from Random Forest notebook
The SQLite database is stored
DB runtime file name: Network_Traffic_v3.db

## Dependencies 
pandas, numpy, seaborn, matplotlib, scikit-learn, jupyter/nbconvert. Tested with Python 3.10.12, scikit-learn 1.7.2, pandas 2.3.3, matplotlib 3.10.9.


## What to Run ?

1. Run the main notebook once so that the `processed_network_traffic` table exists.

2. Run the "CA2_Sections_A_To_SVM_Local.ipynb" to get outputs for SVM as "CA2_Executed.ipynb" 

3. Once point 2 is completed Run the Random Forest notebook "CA2_Random_Forest.ipynb" to get outputs for Random forest analysis as "CA2_Random_Forest_Executed.ipynb"


## Random Forest notebook:

- Reads the processed table from SQLite. (no CSV reload and so existing notebooks and database are not modified).
- Reproduces the same as SVM with 80:20 split.
- Training: 24,667 records; Testing: 6,167 records
- Pipeline: median imputation → Random Forest (scaling is not required for trees).
- Compares Random Forest with SVM configurations 


## Key Findings
All five models were scored on the same 6,167 test records: 3,929 benign and 2,238 malicious.


Model	Accuracy	Precision	Recall	F1	ROC-AUC	False Alarms	Missed Attacks
Majority class	0.6371	0	0	0	0.5	0	2238
Linear SVM	0.9672	0.9687	0.9401	0.9542	0.9972	68	134
Optimised SVM	0.9744	0.9948	0.9343	0.9636	0.9969	11	147
Random Forest	0.9979	0.9978	0.9964	0.9971	1	5	8
Optimised Random Forest	0.9982	0.9987	0.9964	0.9975	1	3	8


1. Random Forest works better than the SVM on all the metrics. The optimised Random Forest has F1 0.9975 against 0.9636 for the optimised SVM.
2. One big difference is missed attacks. Random Forest missed 8 attacks and the optimised SVM missed 147, about 18 times more. Recall is 0.9964 for the Random Forest and 0.9343 for the optimised SVM.
3. False alarms are low : optimised SVM raised 11 and the optimised Random Forest raised 3. Tuning cut the SVM's false alarms from 68 to 11 but raised its missed attacks from 134 to 147.
4. The SVM fails on specific attack types. From the K.6 error analysis, the optimised SVM missed:
    - 106 of 608 bot records (Here the Random Forest missed 2)
    - 24 of 79 brute force -web records (Random Forest missed 3)
    - 15 of 28 brute force -xss records (Random Forest missed 0)
    - 2 of 6 sql injection records (Random Forest missed 1)
5. Training is fast for both, but the Random Forest search is slow. Training took 1.5 s for the Random Forest and 3.0 s for the optimised one. The default SVM took 22.6 s and the optimised SVM 0.85 s. The Random Forest grid search took 388 s. Prediction takes under 0.1 s for every model.

# Conclusion
  Based on all the important metrics as summarised above the recommendation is to use Random Forest model here instead of SVM. Accuracy, precision are some important facts but the data w.r.t to False Positive, False Negative, True Positive and True Negative are important aspects here as well to consider Random Forest over SVM.