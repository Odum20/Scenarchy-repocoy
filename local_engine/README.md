# Scenarchy Local Inference Backend
This is the offline Python suite designed to replace Fal.ai dependencies. It validates your hardware (checking for a 6GB+ Nvidia GPU), downloads the model (.safetensors) via the Hugging Face hub locally, and runs Diffusers `LTXVideo` instances to generate MP4s completely offline.

## Setup Requirements

1. Install Python 3.10+
2. Install pip dependencies:
   ```bash
   pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
   pip install diffusers transformers datasets accelerate huggingface_hub fastapi uvicorn
   ```

## Running the Engine Server
To bridge the Web-UI to this local Python suite, run the server:
```bash
python server.py
```
This boots up an API at `[REDACTED_PRIVATE_ENDPOINT]`. The frontend will detect it inside your browser and unlock the local rendering desks!
