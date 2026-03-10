# VideoSnap_AI_Reels_generator

An intelligent video reel generator that converts images and text descriptions into engaging video content with AI-generated narration.

## Features

- 📸 **Image Upload**: Upload multiple images to create your reel
- 🎙️ **AI Narration**: Automatically generate professional audio narration using ElevenLabs API
- 🎬 **Video Generation**: Automatically combine images with audio to create short-form video reels
- 🖼️ **Gallery**: Browse and view all generated reels
- ⚡ **Background Processing**: Asynchronous video generation queue

## Tech Stack

- **Backend**: Flask (Python)
- **Audio Generation**: ElevenLabs API
- **Video Processing**: FFmpeg
- **Frontend**: HTML, CSS, Jinja2 Templates

## Prerequisites

Before running this project, ensure you have:

- Python 3.8+
- FFmpeg installed and added to PATH
- ElevenLabs API key

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Project-VideoSnapAI
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   .\venv\Scripts\activate  # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up configuration**
   ```bash
   cp config.example.py config.py
   ```
   Edit `config.py` and add your ElevenLabs API key:
   ```python
   ELEVENLABS_API_KEY = "your_api_key_here"
   ```

5. **Create required directories**
   ```bash
   mkdir static/reels
   mkdir user_uploads
   ```

## Usage

1. **Start the application**
   ```bash
   python main.py
   ```
   The app will run at `http://localhost:5000`

2. **Start the background processor** (in another terminal)
   ```bash
   python generate_process.py
   ```
   This continuously processes the queue and generates videos.

3. **Access the web interface**
   - **Home**: Visit the homepage to learn more
   - **Create**: Upload images and describe your reel
   - **Gallery**: View all generated video reels

## Project Structure

```
├── main.py                 # Flask web application
├── generate_process.py    # Background video generation processor
├── text_to_audio.py       # ElevenLabs text-to-speech integration
├── config.py              # API configuration (not shared)
├── config.example.py      # Configuration template
├── static/
│   ├── css/              # Stylesheets
│   └── reels/            # Generated video files
├── templates/            # HTML templates
│   ├── base.html
│   ├── index.html
│   ├── create.html
│   └── gallery.html
└── user_uploads/         # Temporary user upload folders
```

## How It Works

1. **Upload Phase**:
   - User uploads images and provides a description
   - Files are saved to a unique folder in `user_uploads/`

2. **Processing Phase**:
   - `generate_process.py` continuously monitors `user_uploads/`
   - Generates audio from the description using ElevenLabs
   - Creates an FFmpeg concat file with image durations
   - Combines images and audio into an MP4 reel

3. **Display Phase**:
   - Finished reels are stored in `static/reels/`
   - Users can browse all reels in the gallery

## Environment Variables

Create a `config.py` file (see `config.example.py` for template):

```python
ELEVENLABS_API_KEY = "your_api_key_here"
```

⚠️ **Note**: Never commit `config.py` to version control. Use `.gitignore` to keep it private.

## API Integration

### ElevenLabs

This project uses ElevenLabs for text-to-speech conversion:
- **Voice**: Adam (pre-made voice)
- **Model**: Eleven Turbo v2.5
- **Format**: MP3 22050Hz 32kbps

For more details, visit [ElevenLabs Documentation](https://elevenlabs.io/docs)

## Requirements

See `requirements.txt` for all Python dependencies. Primary packages:
- Flask
- elevenlabs
- werkzeug

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

[Add your license here]

## Support

For issues and questions, please open an issue on GitHub.

---

**Created with ❤️** - Transform your images into engaging video content with AI!
