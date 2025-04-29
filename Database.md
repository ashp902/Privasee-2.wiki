### Database

#### MongoDB Setup

- **Database**: `privasee`  
- **Collection**: `SensitiveImages`  
- **Fields**:
  - `imageId` (string): Unique identifier from Google Photos
  - `status` (string): Either `"Sensitive"` or `"Not Sensitive"`
  - `createdAt`, `updatedAt`: Automatically added timestamps

#### Schema Code

```js
const mongoose = require('mongoose');

const SensitiveImageSchema = new mongoose.Schema({
  imageId: { type: String, required: true, unique: true },
  status: { type: String, enum: ['Sensitive', 'Not Sensitive'], required: true },
}, { timestamps: true });

module.exports = mongoose.model('SensitiveImage', SensitiveImageSchema);
```

#### Backend Endpoints Used

- `GET /get-marked-images`  
  Retrieves all image IDs previously marked by the user to avoid re-processing.

- `POST /mark-sensitive`  
  Stores whether a given image is sensitive or not, as labeled by the user.
