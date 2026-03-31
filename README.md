## FIFA 20 Player Analysis & Clustering

### Key Highlights

- Performed end-to-end data analysis and clustering
- Compared KMeans, Hierarchical, and DBSCAN algorithms
- Used PCA for visualization of high-dimensional data
- Identified player groups based on playing style

---

### Project Overview

This project analyzes FIFA 20 player data and groups players based on their skills and playing styles using clustering techniques.

---

### Exploratory Data Analysis

- Analyzed age distribution of players  
- Studied the relationship between overall rating and age  
- Identified top countries producing players  
- Compared salary distribution among attacking players  

---

### Feature Engineering

- Handled missing values  
- Encoded categorical variables (preferred foot, work rate)  
- Removed irrelevant and positional columns  
- Selected important skill-based features  

---

### Model Building

- Applied KMeans clustering  
- Used Hierarchical Clustering for comparison  
- Applied DBSCAN for density-based clustering  

---

### Visualization

- Used PCA (Principal Component Analysis) for 2D visualization of clusters (for visualization purposes only)

---

### Model Performance

- Evaluated clustering using Silhouette Score  
- KMeans provided better cluster separation compared to other methods  
- DBSCAN helped identify noise and outliers  

---

### Screenshots

#### EDA

![EDA 1](Images/1.png)  
![EDA 2](Images/2.png)  
![EDA 3](Images/3.png)  

#### Clustering

![Clustering](Images/4.png)  

---

### Dataset

The dataset is not included in this repository.

---

### Tech Stack

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  

---

### Conclusion

Players tend to reach peak performance between the ages of 27–29. Clustering techniques helped group players based on playing style and skill attributes rather than relying solely on position or overall rating.