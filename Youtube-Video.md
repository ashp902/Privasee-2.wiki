# [Video Link](https://youtu.be/HIGSzhNDLdc)

## Transcript
### Project Introduction  
The goal of Privasee is to give users more control over their online privacy by using AI to detect and blur sensitive text embedded in images—such as Social Security Numbers, emails, addresses, or phone numbers. Users can log in with their Google account, fetch their photos, and the app uses Google Vision and Gemini to detect and classify text as sensitive.

---

### Project Architecture & Stack  
Our application is built using the MERN stack:
- MongoDB stores labeled image records.
- Express.js powers the backend API.
- React.js builds the frontend UI.
- Node.js serves and connects everything.

It’s fully deployed on Google Cloud Run and integrates:
- Google Photos API for fetching user media
- Google Vision API for OCR
- Gemini (Generative AI) for classifying sensitive content
- Google Secret Manager for storing API credentials
- MongoDB Atlas for database

---

### Walkthrough  
Let’s walk through how the app works:
1. The user visits our deployed frontend and clicks **Connect Google Account**.
2. After login, the app redirects to the dashboard and fetches up to 20 images from their Google Photos.
3. Each image is scanned with the Google Vision API for text.
4. The extracted text is passed to the Gemini API, which classifies if it contains sensitive info.
5. If sensitive data is detected, the app highlights the relevant text and gives the user two options:
   - Blur and download the image (marked as "Sensitive")
   - Mark it as "Not Sensitive"
6. The user's choices are stored in MongoDB to avoid reprocessing in future sessions.

We’ll show screenshots of this process now.

---

### Database Integration  
We use MongoDB to persist the image ID and user label (Sensitive or Not Sensitive). This is accessed via:
- `GET /get-marked-images` to fetch previously scanned entries
- `POST /mark-sensitive` to update the classification

We’ll show a screenshot of MongoDB Atlas now.

---

### Vision and Gemini Logging  
All API calls are logged using `console.log()` and are visible via Cloud Run's log viewer. For example:

```
[INFO] OCR result for image abc123...
[ERROR] Gemini classification failed for img xyz789
```

We'll show a screenshot from the GCP logs now.

---

### Google Analytics  
We use Google Analytics to track key user actions:
- Sign-ins
- Image fetch and analysis events
- Blur/download actions

---

### Challenges and Limitations  
As with any project, we faced some constraints:
- **Image Limit**: Due to performance concerns, we process up to 20 images per session.
- **Single PII Detection**: Only one sensitive entity is processed per image.
- **No Overwrite Support**: The Google Photos API does not support write access, so we cannot replace images.
