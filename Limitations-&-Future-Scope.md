## Limitations

### 1. Image Count Limit (20 images per session)

Due to limited compute power available on Google Cloud Run and the real-time demands of running OCR and Gemini classification on images, the application currently processes a maximum of **20 images per user session**. This constraint helps avoid timeouts, excessive memory usage, and API quota exhaustion during batch processing. Future improvements could include background queuing, pagination, or asynchronous processing for large libraries.

### 2. Single PII Flag Per Image

At this time, only **one sensitive entity per image** is processed and blurred, even if multiple personally identifiable pieces of information are detected. This is a performance tradeoff made to keep response times reasonable and avoid excessive Gemini API calls. Extending support for multi-PII recognition and layered blurring is planned for future versions, once infrastructure scaling is in place.

### 3. No Overwrite of Original Google Photos Image

The Google Photos API currently supports **read-only access to user media**. While the app allows users to blur sensitive portions of their images and download the masked version, it **cannot replace the original image** in Google Photos. Until Google supports write access, users must manually manage the blurred files.

## Future Scope

### 1. Batch Image Processing

### 2. Multiple Sensitive Entity Detection