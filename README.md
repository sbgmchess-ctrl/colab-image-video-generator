# Colab Image & Video Generator

Generate an image or a short video from a prompt in Google Colab. The notebook uses open-source diffusion models and is designed to run on a Colab GPU such as the NVIDIA T4.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sbgmchess-ctrl/colab-image-video-generator/blob/main/image_video_generator.ipynb)

## Quick start

1. Open the notebook with the Colab badge above.
2. In Colab, choose **Runtime → Change runtime type → T4 GPU** (GPU availability depends on your Colab plan and region).
3. Run the setup and interface cells.
4. Choose **Image** or **Video**, enter a prompt, and click **Generate**. Generation does not start automatically when the notebook opens.
5. The result is displayed and downloaded to your computer. Colab's temporary files are not permanent; download any results you want to keep.

The notebook checks that a CUDA GPU is available and prints its name and memory. The image model is `stabilityai/sdxl-turbo`; the video model is `THUDM/CogVideoX-2b`. The video pipeline uses FP16 and model CPU offloading to fit more comfortably on a 16 GB T4, at the cost of generation speed. Google Colab GPU availability and memory are not guaranteed.

## Model terms

Review each model's license and usage restrictions before generating or sharing content: [SDXL Turbo](https://huggingface.co/stabilityai/sdxl-turbo) and [CogVideoX-2b](https://huggingface.co/THUDM/CogVideoX-2b). You are responsible for how generated outputs are used.
