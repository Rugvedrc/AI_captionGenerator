# AI Image Caption Generator with Google Gemini and Streamlit

<!-- overview -->
**A small Python app that writes three short captions for an uploaded image** using Gemini Vision and Streamlit. A simple starting point for learning multimodal AI.

<!-- /overview -->

A Streamlit web application that generates creative captions for images using Google's Gemini AI model.

## Features

- 📸 Upload images (JPG, JPEG, PNG)
- 🤖 AI-powered caption generation using Gemini 1.5 Flash
- ✨ Generates 3 creative and short captions per image
- 🖼️ Image preview before caption generation

## Prerequisites

- Python 3.7 or higher
- Google Gemini API key

## Installation

1. **Clone or download this repository**

2. **Install required dependencies:**

```bash
pip install streamlit google-generativeai pillow
```

## Setup

1. **Get your Gemini API key:**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Sign in with your Google account
   - Create a new API key

2. **Configure your API key:**
   
   Open the Python file and replace `"YOUR_API_KEY"` with your actual Gemini API key:
   
   ```python
   genai.configure(api_key="your-actual-api-key-here")
   ```

   **⚠️ Security Note:** For production use, store your API key in environment variables or a secure configuration file, not directly in the code.

## Usage

1. **Run the application:**

```bash
streamlit run app.py
```

(Replace `app.py` with your actual filename)

2. **Use the application:**
   - Click "Browse files" to upload an image
   - Supported formats: JPG, JPEG, PNG
   - Click "Generate Captions" button
   - Wait for AI-generated captions to appear

## Project Structure

```
├── app.py                 # Main application file
├── README.md             # This file
└── requirements.txt      # Python dependencies (optional)
```

## Dependencies

```
streamlit
google-generativeai
pillow
```

Install them with `pip install -r requirements.txt`.

## How It Works

1. User uploads an image through the Streamlit interface
2. Image is displayed for preview
3. When "Generate Captions" is clicked, the image and prompt are sent to Gemini AI
4. Gemini 1.5 Flash model analyzes the image
5. AI generates 3 creative, short captions
6. Captions are displayed in the interface

## Customization

You can modify the caption generation by changing the prompt in the code:

```python
prompt = "Suggest 3 short and creative captions for a picture"
```

Examples of alternative prompts:
- `"Generate 5 funny captions for this image"`
- `"Create poetic captions for this photo"`
- `"Suggest Instagram-style captions with emojis"`

## Troubleshooting

**Issue: API key error**
- Verify your API key is correct
- Ensure you have API access enabled in Google AI Studio

**Issue: Image won't upload**
- Check file format (must be JPG, JPEG, or PNG)
- Ensure file size is reasonable (< 10MB recommended)

**Issue: No captions generated**
- Check your internet connection
- Verify API key has sufficient quota
- Check the console for error messages

## Limitations

- Requires active internet connection
- Subject to Gemini API rate limits and quotas
- Image quality affects caption relevance

## Future Enhancements

- [ ] Support for multiple images
- [ ] Caption style selection (funny, professional, poetic)
- [ ] Download captions as text file
- [ ] Caption editing and saving
- [ ] Multi-language support

## License

[MIT](LICENSE)

## Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Powered by [Google Gemini AI](https://deepmind.google/technologies/gemini/)

## Support

For issues or questions:
- Check the [Streamlit documentation](https://docs.streamlit.io/)
- Review [Gemini API documentation](https://ai.google.dev/docs)
- File an issue in the repository

---

## FAQ

### Which model generates captions?

The code requests `gemini-1.5-flash-latest`. If Google has retired it, change the model name in `app.py`.

### Does it train a model?

No. It calls the Gemini API.

## Author

Built by **[Rugved Rajesh Chandekar](https://rugved.me/)** ([@Rugvedrc](https://github.com/Rugvedrc)), AI/ML and backend engineer in Bengaluru, India.

[Website](https://rugved.me/) · [LinkedIn](https://linkedin.com/in/rugvedchandekar) · [Google Scholar](https://scholar.google.co.in/citations?user=ujRXbHoAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0009-4584-0541)
