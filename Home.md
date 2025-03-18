Welcome to the Privasee wiki!

# 📸 Privasee
## Overview
This web application connects to Google Photos and uses the Google Vision API to detect Personally Identifiable Information (PII) in images. Information that can uniquely identify individuals like Social Security Numbers, Driver's License Number, Employee ID, License Plate Number or sensitive data like Debit/Card Information, Screenshots of Passwords etc all come under PII. It automatically tags such content as sensitive and can optionally blur it to enhance privacy.

## Features
* Google Photos Integration – Securely access and analyze images from your Google Photos library.
* PII Detection – Uses Google Vision API to recognize sensitive data such as text (OCR), and documents.
* Auto-Tagging – Marks detected PII-containing images as sensitive.
* Blurring & Redaction – Option to automatically blur detected sensitive content.
* User Control – View, confirm, or override detected PII before applying blurring.
* Privacy-Focused – No images are stored on servers; everything is processed in real-time.
* Remember what is not sensitive - Deatisl of images tagged as not sensitive by users will be stored in database to avoid redundancy.

## Interface Mockup
Landing Page (Login screen)
<img width="959" alt="image" src="https://github.com/user-attachments/assets/a74062e5-a08c-423d-a629-ce684ea51ebc" />

Homepage (after login)
<img width="1191" alt="image" src="https://github.com/user-attachments/assets/0dd695de-0757-44c6-a7cb-8b6b71a27db4" />

Look at what is sensitive in each image and take appropriate actions
<img width="981" alt="image" src="https://github.com/user-attachments/assets/98cf7974-6f18-4d3b-af0e-180dd6784662" />



