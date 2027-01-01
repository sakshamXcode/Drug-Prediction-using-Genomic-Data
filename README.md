<img src=".github/banner.webp" alt="Drug response prediction from genomic data" width="100%">

# Drug Response Prediction from Genomic Data

## 🔬 Project Overview
This project focuses on building an **Artificial Neural Network (ANN)** to predict cancer drug sensitivity (IC50 values) using gene expression and mutation data. The system aids precision medicine by suggesting suitable drugs based on the genomic profile of cancer cells.

## 🧠 Key Technologies
- **Backend:** Python, FastAPI, TensorFlow, Scikit-learn
- **Frontend:** Next.js, Tailwind CSS (React-based form interface)
- **ML Model:** Sequential ANN with Dense & Dropout layers
- **Dataset:** GDSC (Genomics of Drug Sensitivity in Cancer)
- **Visualization:** Matplotlib, Seaborn (for analysis phase)

## 📦 Features
- Upload gene mutation expression data via a web interface
- Automatic computation of mutation interaction features:
  - `mutation_ratio`
  - `mutation_response_ratio`
- Model predicts the most suitable drug based on ANN output (highest softmax probability)
- Displays prediction confidence and top-5 ranked drugs

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Drug response. What: A neural net reads the gene data of cancer cells from a lab and ranks the drugs that should work best on them. Why: The same cancer can need different drugs, because the genes are different. Trying them all in a lab takes long. How: 1. Describe the tumour cells. Which gene is changed, which pathway it belongs to, and how strong the effect was. 2. A neural net compares them. It learned from real cell lines and how they answered to drugs. 3. Not one answer, but five. The best drug, how sure the model is, and what came close."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. A student of bioinformatics who wants to see the whole way from data to prediction. A researcher with many candidates who needs an idea which drug to test first. A developer who wants to put a Keras model behind a web page."></picture>

## How it works

From a cell line’s genes to the drugs that fit best.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Drug response works: Enter gene data, then Adds two ratios, then Same units, then Neural network, then Best drug, then Cancer data, then Training. One example, A changed ARHGAP29 gene: 1. Pathway “Apoptosis regulation”, gene “ARHGAP29_mut”, and ten numbers from the lab. 2. The page works out two ratios by itself. 3. Words become columns, numbers get the scale used in training. 4. The net gives every drug a chance. 5. Uprosertib, 77.3%. Next comes vinblastine with 8.4%."></picture>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Enter gene data.** Pathway, gene, effect and p-values. <sub>you</sub> [`page.js`](drug-predictor-frontend-nextJS/src/app/page.js)
2. **Adds two ratios.** Worked out in the form, Next.js. <sub>screen</sub> [`page.js`](drug-predictor-frontend-nextJS/src/app/page.js)
3. **Same units.** One-hot and scaling, as in training. <sub>server</sub> [`app.py`](drug-predictor-backend/app.py)
4. **Neural network.** Keras, one chance per drug. <sub>Model</sub> [`app.py`](drug-predictor-backend/app.py)
5. **Best drug.** How sure it is, and the top five. <sub>screen</sub> [`page.js`](drug-predictor-frontend-nextJS/src/app/page.js)
6. **Cancer data.** GDSC, genes and drug response. <sub>data</sub> [`PGX_NEW.ipynb`](drug-predictor-backend/PGX_NEW.ipynb)
7. **Training.** A notebook saves model and scaler. <sub>Notebook</sub> [`PGX_NEW.ipynb`](drug-predictor-backend/PGX_NEW.ipynb) → step 3

</details>

## ⚙️ Training Pipeline Summary
- **Preprocessing:**
  - One-hot encode categorical features (Feature Name, Target Pathway)
  - Scale numerical features (StandardScaler)
- **Feature Engineering:**
  - Derived interaction features to enhance learning
- **Model Architecture:**
```python
Sequential([
  Dense(256, activation='relu'),
  Dropout(0.3),
  Dense(128, activation='relu'),
  Dropout(0.3),
  Dense(64, activation='relu'),
  Dense(num_classes, activation='softmax')
])
```
- **Loss:** Categorical Crossentropy
- **Optimizer:** Adam (lr=0.001)
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1 Score, ROC-AUC

## ✅ Model Performance
- **Accuracy on Test Data:** ~97.6%
- **Evaluation Tools:** Classification Report, Confusion Matrix, Balanced Accuracy

## 🧪 How to Use
1. Run FastAPI backend:
```bash
uvicorn app:app --reload
```
2. Launch frontend using Next.js:
```bash
cd frontend && npm run dev
```
3. Enter values in the web form → Submit → Get prediction result

## 🔍 Example Input
```json
{
  "target_pathway": "Apoptosis regulation",
  "feature_name": "PHF6_mut",
  "ic50_effect_size": 0.985,
  "feature_pos_ic50_var": 10.98,
  "feature_neg_ic50_var": 1.09,
  "feature_pval": 0.06,
  "tissue_pval": 0.0,
  "msi_pval": 0.1,
  "mutation_response_ratio": 0.65,
  "mutation_ratio": 0.8
}
```

## 👨‍🔬 Team

- Saksham Singh
- Debasmith Mishra
- Jasmin Ray
- Sejal Nath
- Pratik Agarwal

### Guide: Dr. Chittaranjan Pradhan

## 📌 Future Scope
- Use SHAP/LIME for explainability
- Handle class imbalance
- Add real-time genomics API integration
- Support additional omics layers (e.g., methylation, CNVs)

## 📄 License
This project is part of a Bachelor’s degree requirement submitted to **KIIT University** under the School of Computer Engineering.

