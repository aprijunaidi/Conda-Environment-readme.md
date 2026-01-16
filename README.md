# 📊 Conda Environment & JupyterLab Setup (Windows)

![Python](https://img.shields.io/badge/Python-3.11-blue.svg)
![Conda](https://img.shields.io/badge/Conda-Environment-green.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Lab-orange.svg)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)
![Status](https://img.shields.io/badge/Status-Ready%20to%20Use-brightgreen.svg)

Panduan ini menjelaskan cara membuat **Conda environment**, menambahkan **kernel Jupyter**, dan menyiapkannya untuk **analisis data, grafik, perhitungan matematik, dan tabel** menggunakan **JupyterLab**.

---

## 🧰 Requirements
- 🐍 Anaconda / Miniconda (Windows)
- 💻 Anaconda Prompt

---

## 🚀 Setup Conda Environment

Buka **Anaconda Prompt**, lalu jalankan:

conda create -n eda-lab python=3.11 -y  
conda activate eda-lab  
python --version  

---

## 📦 Install Required Libraries

Install library utama:

conda install -y jupyterlab ipykernel numpy pandas matplotlib seaborn scipy scikit-learn  

Library tambahan (opsional):

conda install -y openpyxl plotly nbconvert  

Jika paket tidak tersedia:

conda install -y -c conda-forge nama_paket  

---

## 🧠 Register Environment as Jupyter Kernel

Tambahkan environment ke Jupyter:

python -m ipykernel install --user --name eda-lab --display-name "Python (eda-lab)"  

Cek kernel:

jupyter kernelspec list  

---

## 📓 Launch JupyterLab

Pastikan environment aktif:

conda activate eda-lab  
jupyter lab  

➡️ Saat membuat notebook baru, pilih kernel **Python (eda-lab)**

---

## ✅ Verify Installation

Jalankan di notebook:

import numpy as np  
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
import scipy  

print("Environment is ready")  

---

## 📐 Example Usage

### Mathematical Computation
import numpy as np  
from scipy import stats  

x = np.array([10, 12, 14, 15, 18])  
print("Mean:", x.mean())  
print("Std :", x.std(ddof=1))  
print("Shapiro:", stats.shapiro(x))  

---

### Data Table
import pandas as pd  

df = pd.DataFrame({  
    "Name": ["A", "B", "C"],  
    "Score": [85, 90, 78]  
})  
df  

---

### Visualization
import seaborn as sns  
import matplotlib.pyplot as plt  

tips = sns.load_dataset("tips")  
sns.scatterplot(data=tips, x="total_bill", y="tip")  
plt.title("Total Bill vs Tip")  
plt.show()  

---

## ➕ Install Additional Packages

conda activate eda-lab  
conda install nama_paket  

Jika perlu pip:

python -m pip install nama_paket  

---

## 🗑️ Remove Kernel or Environment (Optional)

Remove kernel:

jupyter kernelspec uninstall eda-lab  

Remove environment:

conda deactivate  
conda env remove -n eda-lab  

---

## ⚡ Quick Setup Summary

conda create -n eda-lab python=3.11 -y  
conda activate eda-lab  
conda install jupyterlab ipykernel numpy pandas matplotlib seaborn scipy scikit-learn  
python -m ipykernel install --user --name eda-lab  
jupyter lab  

---

## 📌 Notes
✔ Suitable for data analysis, statistics, visualization, and academic research  
✔ Compatible with survey analysis, EDA, and scientific plotting  
✔ Recommended for reproducible research workflows  

---

📎 **Maintained for academic and research purposes**
