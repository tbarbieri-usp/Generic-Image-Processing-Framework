# 🖼️ Image Processing Project (PDI)

This project is a Jupyter Notebook-based implementation of basic image processing operations using Python. It was developed as part of the course **SCC5830**.

## 📁 Project Structure

```
.
├── environment.yml        # Conda environment with dependencies
└── trabalho.ipynb        # Main notebook with implementation
```

---

## ⚙️ Requirements

* Conda (Miniconda or Anaconda)
* Python (managed via Conda)

---

## 🚀 Setup Instructions

### 1. Create the Conda Environment

Use the provided `environment.yml` file to create the environment:

```bash
conda env create -f environment.yml
```

---

### 2. Activate the Environment

```bash
conda activate pdi
```

---

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```
trabalho.ipynb
```

---

## 🖼️ Running the Project

1. Inside the notebook, locate the following cell:

```python
IMAGE_PATH = '../exercício1/pompom_segredo.bmp'
```

2. Update the path to point to a valid image on your machine:

```python
IMAGE_PATH = 'path/to/your/image.bmp'
```

3. Run all cells sequentially:

* Click **Kernel → Restart & Run All**, or
* Run cells manually with **Shift + Enter**

---

## 📦 Main Libraries Used

* `numpy` – numerical operations
* `scipy` – image processing utilities
* `matplotlib` – visualization
* `imageio` – image loading/saving

(All dependencies are already included in `environment.yml`.)

---

## ⚠️ Notes

* Make sure the image path is correct before running the notebook.
* The environment uses a relatively recent Python version (3.14), so ensure your Conda is up to date.
* If you face issues with Jupyter, try:

```bash
conda install notebook
```

---

## 👨‍💻 Author

Thiago César Silva Barbieri
# Generic-Image-Processing-Framework
