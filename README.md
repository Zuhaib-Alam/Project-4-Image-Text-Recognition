# Project 4 – Image/Text Recognition

## Project Overview

This project was developed as part of the DecodeLabs Artificial Intelligence Internship.

The project focuses on building an OCR-based Image/Text Recognition system that extracts text from an input image using image preprocessing and Optical Character Recognition (OCR) techniques.

## Objective

The main objective of this project is to:

- Upload and validate an input image
- Preprocess the image for OCR
- Convert the image into grayscale
- Apply Gaussian Blur
- Perform image deskewing
- Apply Adaptive Gaussian Thresholding
- Extract text using Tesseract OCR
- Analyze OCR confidence
- Validate the OCR result against the required 80% confidence threshold

## Technologies Used

- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Pytesseract
- Tesseract OCR
- Google Colab

## Methodology

The project follows the following workflow:

Input Image  
↓  
Image Validation  
↓  
Grayscale Conversion  
↓  
Gaussian Blur  
↓  
Deskewing  
↓  
Adaptive Gaussian Thresholding  
↓  
Image Upscaling  
↓  
Tesseract OCR  
↓  
Text Extraction  
↓  
OCR Confidence Analysis  
↓  
Final Validation

## Image Preprocessing

### 1. Grayscale Conversion
The input image is converted into grayscale to simplify the image for further processing.

### 2. Gaussian Blur
Gaussian Blur is applied using a 5 × 5 kernel to reduce image noise.

### 3. Deskewing
The image is analyzed and corrected for possible text or document skew.

### 4. Adaptive Gaussian Thresholding
Adaptive Gaussian Thresholding is applied to convert the processed image into a binary image suitable for OCR.

### 5. Image Upscaling
The processed image is upscaled before OCR to improve text recognition.

## OCR Recognition

Tesseract OCR is used to recognize and extract text from the processed image.

The final OCR configuration used in the project is:

- OCR Engine Mode: `--oem 3`
- Page Segmentation Mode: `--psm 6`

## Final Results

| Metric | Result |
|---|---:|
| Recognized Words | 99 |
| Average OCR Confidence | 81.29% |
| Words with ≥80% Confidence | 77 |
| High-Confidence Ratio | 77.78% |
| Validation Status | PASSED |

The final average OCR confidence was **81.29%**, which is above the required **80% threshold**.

## Key Learning Outcomes

This project helped strengthen practical understanding of:

- Optical Character Recognition (OCR)
- Image preprocessing
- Computer Vision
- OpenCV
- Tesseract OCR
- Image thresholding
- Deskewing
- Text extraction
- OCR confidence analysis
- Python-based AI workflows

## Conclusion

The project successfully demonstrates an end-to-end OCR workflow, from image input and preprocessing to text extraction and confidence-based validation.

The final OCR confidence of **81.29%** successfully passed the required **80% threshold**.

## Author

**Zuhaib Alam**

## Acknowledgment

Special thanks to **DecodeLabs** for providing the opportunity to work on practical Artificial Intelligence projects and develop hands-on technical skills.
