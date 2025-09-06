# Team 39 - Project Details

### Team Members

| Name               | Email                              | Roll Number   |
|--------------------|-------------------------------------|---------------|
| Vikhyath Gummadi   | gummadivikhyath9@gmail.com          | 21CS30070     |
| Shamita Ambati     | shamithaambati@gmail.com            | 21CS30004     |
| Kagapu Aditya      | kagapuadityavardhan@gmail.com       | 21MA3AI30     |

---

## Running Instructions

### General Setup

- Make sure to **update the file paths**:
  - `csv_path` – path to your CSV file
  - `img_folder` – path to your image folder

---

### Part A

1. Simply run all the cells **sequentially**.
2. Ensure the correct paths are set before running.

---

### Part B

1. Images are divided into folders based on **occlusion percentage** for ease of evaluation.
2. This approach ensures that the **same set of images** is used for both models (SmolVLM and the custom model).
3. **Two separate functions** are provided for inference from each model (SmolVLM and custom):
   - Keeping them separate keeps the code cleaner and easier to maintain.
4. Again, **run all the cells in sequence** after updating the paths.

---

### Part C

1. Part C's code is provided in a **separate file**.
2. It requires a CSV file generated from **Part B** outputs.
3. The required file (`training.csv`) is already included after merging and formatting the CSVs from previous parts. I also added an extra coloumn as imade_id for ease of dividing the images for training and testing.
4. Run all the blocks in the given order to **train the model and generate output**.

