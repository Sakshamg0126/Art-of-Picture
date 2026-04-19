# 🎨 ColorPalette-Extractor

A Python-based tool that uses machine learning to extract dominant color schemes and grading palettes from any image. Perfect for designers, photographers, and developers looking to automate color inspiration.

## 🚀 Overview
This project utilizes the **K-Means Clustering** algorithm to analyze pixel data and group them into a specified number of dominant colors. It provides the results in both visual palettes and hex codes.

### Key Features
* **Image Upload:** Supports JPG, PNG, and JPEG.
* **K-Means Analysis:** Uses Scikit-learn to find the most representative colors mathematically.
* **Hex Code Output:** Automatically generates web-ready hex codes (e.g., `#FF5733`).
* **Dual Mode:** Can be run as a **Streamlit Web App** or directly in **Google Colab**.

---

## 🛠️ Tech Stack
* **Language:** Python 3.12
* **Computer Vision:** `OpenCV`
* **Machine Learning:** `Scikit-Learn`
* **UI/Frontend:** `Streamlit` (for web) / `Matplotlib` (for notebooks)
* **Data Handling:** `NumPy` & `Pillow`

---

## 🖥️ Usage

### Running the Web App
To launch the interactive dashboard:
```bash
streamlit run app.py
```


## 📸 How it Works
The program treats each pixel as a data point in a 3D RGB space. By applying the K-Means algorithm, it identifies the "centroids" of color clusters, which represent the most dominant shades in the image.
