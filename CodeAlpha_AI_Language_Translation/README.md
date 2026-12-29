# 🌐 TransAI – AI Language Translation Tool

**TransAI** is an AI-powered language translation application designed to make communication easier by translating text and extracting and translating text from images.

Built using **Python and FastAPI**, TransAI supports multiple languages, automatic language detection, image-based text extraction (OCR), and multiple translation providers for reliable translation.

## ✨ Features

- **Multi-Language Translation:** Translate text between 38+ supported languages.
- **Automatic Language Detection:** Automatically identifies the source language.
- **Text Translation:** Translate text from one language to another.
- **Image Translation:** Upload an image and extract text using Optical Character Recognition (OCR), then translate it.
- **OCR Integration:** Uses EasyOCR to recognize text from images.
- **Multiple Translation Engines:** Uses MyMemory as the primary translation provider and LibreTranslate as a backup.
- **Long Text Support:** Automatically splits long text into smaller chunks for translation.
- **Input Validation:** Validates text length, image format, and image size.
- **Lazy Loading:** Loads heavy OCR libraries only when image translation is requested.
- **REST API:** Provides API endpoints through FastAPI.
- **Health Check:** Includes an endpoint to check application status.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | Backend API framework |
| EasyOCR | Text extraction from images |
| Pillow (PIL) | Image processing |
| NumPy | Image array processing |
| MyMemory API | Primary translation service |
| LibreTranslate | Backup translation service |
| LangDetect | Automatic language detection |
| Requests | HTTP API communication |
| HTML, CSS, JavaScript | Frontend technologies |

## 🌍 Supported Languages

TransAI supports the following languages:

- English
- Hindi
- Bengali
- Urdu
- French
- German
- Spanish
- Italian
- Portuguese
- Russian
- Japanese
- Korean
- Chinese
- Arabic
- Turkish
- Dutch
- Polish
- Ukrainian
- Swedish
- Danish
- Finnish
- Greek
- Hebrew
- Thai
- Vietnamese
- Indonesian
- Malay
- Tamil
- Telugu
- Marathi
- Gujarati
- Punjabi
- Nepali
- Persian
- Romanian
- Hungarian
- Czech

And automatic language detection.

## 📂 Project Structure

```text
TransAI/
│
├── main.py
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
└── README.md
```

*Note: The structure above is a suggested project layout based on the backend configuration.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to Project Directory

```bash
cd TransAI
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Windows CMD:**

```cmd
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
uvicorn main:app --reload
```

### 7. Open in Browser

```text
http://127.0.0.1:8000
```

FastAPI Swagger API documentation:

```text
http://127.0.0.1:8000/docs
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Loads the frontend application |
| GET | `/health` | Checks application status |
| GET | `/languages` | Returns supported languages |
| POST | `/translate` | Translates text |
| POST | `/translate-image` | Extracts and translates image text |

### 1. Text Translation

**Endpoint:**

```http
POST /translate
```

**Request Body:**

```json
{
  "text": "Hello, how are you?",
  "source_language": "en",
  "target_language": "hi"
}
```

### 2. Image Translation

**Endpoint:**

```http
POST /translate-image
```

Accepts multipart form data:

- `file`: Image file
- `source_language`: Source language (default: auto)
- `target_language`: Target language (default: hi)

Supported formats:

- JPG / JPEG
- PNG
- WEBP
- BMP

Maximum image size: 8 MB.

### 3. Health Check

**Endpoint:**

```http
GET /health
```

## 🔄 How It Works

### Text Translation Workflow

1. User enters text.
2. User selects source and target languages.
3. If automatic detection is selected, LangDetect identifies the source language.
4. Long text is divided into smaller chunks.
5. MyMemory API processes the translation.
6. If MyMemory fails, LibreTranslate is used as a backup.
7. The translated text is returned to the user.

### Image Translation Workflow

1. User uploads an image.
2. The application validates the image.
3. Pillow processes the uploaded image.
4. EasyOCR extracts readable text.
5. Extracted text is sent to the translation engine.
6. The translated result is returned.

## 🛡️ Validation and Error Handling

- Empty text validation.
- Maximum text length of 20,000 characters.
- Image file type validation.
- Maximum image upload size of 8 MB.
- Unsupported language validation.
- Translation provider failure handling.
- OCR initialization and image processing error handling.

## 🚀 Future Improvements

- Voice-to-text translation.
- Text-to-speech functionality.
- Camera-based real-time translation.
- Translation history.
- Improved Roman Hindi (Hinglish) support.
- More offline translation options.
- Additional OCR language support.

## 👨‍💻 Developer

**Developed by:** Ankit Kumar

**Project Name:** TransAI – AI Language Translation Tool

**Version:** 4.0

## 📄 License

This project is developed for educational and learning purposes.

---

⭐ If you find this project useful, consider giving it a star!
