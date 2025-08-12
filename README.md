# Image Text Extraction with EasyOCR

## Overview
This project is a Google Colab notebook that automates the process of extracting text from a set of images using the [EasyOCR](https://github.com/JaidedAI/EasyOCR) library.  
It processes all images in a specified folder, performs Optical Character Recognition (OCR), and saves the extracted text into separate `.txt` files for each image.  
Finally, it compresses all the text files into a `.zip` archive for easy download.

## Features
- **Automatic image renaming** to maintain consistent file naming.
- **OCR with EasyOCR** supporting English (GPU-accelerated for speed).
- **Batch processing** of `.jpg`, `.jpeg`, and `.png` files.
- **Export** of results into individual `.txt` files.
- **Automatic ZIP packaging** of results for download.

## Requirements
- Google Colab environment
- Required Python libraries:
  - `easyocr`
  - `opencv-python`
  - `matplotlib`
  - `numpy`

## How to Use
1. Upload your `Diag.rar` file containing the images to the Colab environment.
2. Run all cells in the notebook.
3. The script will:
   - Extract the `.rar` file.
   - Rename image files for consistency.
   - Perform OCR on each image.
   - Save the extracted text into `/content/texts/`.
   - Compress the text files into `texts.zip` and prompt a download.
4. Download `texts.zip` to your local machine.


