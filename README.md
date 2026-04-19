# AI-Guided-Image-Watermarking-using-DCT-LSB-with-Security-Enhancement

# Overview

This project focuses on securing images using a combination of AI and watermarking techniques.
It detects the type of content in an image and applies watermarking with different security levels.

# What it does

Detects objects using AI (YOLO + Face Detection)
Assigns security level (high / low)
Generates a watermark and secret key
Embeds watermark using DCT-LSB technique
Adds extra security using pixel shuffling
Allows watermark extraction with key verification
Evaluates performance using PSNR and NC

# Tech Used

Python, OpenCV, NumPy, SciPy, YOLOv4-tiny

# How to Run

```bash
pip install opencv-python numpy scipy 
python classify_embedding.py
python DCT_LSB.py
python pixel_shuffling.py
python pixel_unshuffle.py
python DCT_extraction_watermark.py
```

# Output

Watermarked image
Shuffled image
Extracted watermark
PSNR & NC 

# Use Cases

Image security
Copyright protection
Secure data sharing

