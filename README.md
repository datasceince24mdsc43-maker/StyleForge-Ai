<div align="center">
 
# 🎨 StyleForge AI
 
### Neural Style Transfer with Adaptive Instance Normalization
 
Turn any photo into artwork in the style of any painting.
 
![Python](https://img.shields.io/badge/Python-3.10--3.12-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.2.2-EE4C2C?logo=pytorch&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1.2-000000?logo=flask&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
 
[Demo](#-demo) • [Features](#-features) • [How It Works](#-how-it-works) • [Quick Start](#-quick-start) • [Training](#-training)
 
</div>
 
---
 
## 📖 Overview
 
StyleForge AI is a web application that combines the **content** of one image with the **style** of another. It implements AdaIN style transfer in PyTorch: one trained decoder handles arbitrary style images, with no per-style training. The project covers both decoder training and a Flask interface for inference.
 
## 🖼️ Demo
 
| Content | Style | Output |
|:---:|:---:|:---:|
| <img src="examples/brad_pitt.jpg" width="220" alt="Content photo"> | <img src="examples/sketch.png" width="220" alt="Sketch style"> | <img src="examples/stylized_brad_pitt.jpg" width="220" alt="Sketch result"> |
| <img src="examples/brad_pitt.jpg" width="220" alt="Content photo"> | <img src="examples/picasso_seated_nude_hr.jpg" width="220" alt="Picasso style"> | <img src="examples/stylized_brad_pitt%20(1).jpg" width="220" alt="Picasso result"> |
 
## ✨ Features
 
- **Arbitrary style transfer:** use impressionist, cubist, watercolor, sketch or other style images
- **Adjustable strength:** blend content and style with an alpha slider
- **Live preview:** see your images before processing
- **One-click download:** save the stylized result
- **GPU support:** uses CUDA when available, otherwise CPU
- **Custom training:** train the decoder on your own datasets
 
## 🧠 How It Works
 
```mermaid
flowchart LR
    C[Content image] --> E[VGG Encoder]
    S[Style image] --> E
    E --> A[AdaIN]
    A --> B[Alpha blending]
    B --> D[Decoder]
    D --> O[Stylized image]
```
 
A pretrained VGG encoder extracts features from both images. AdaIN then aligns the statistics of the content features with those of the style features:
 
$$\text{AdaIN}(x, y) = \sigma(y)\left(\frac{x - \mu(x)}{\sigma(x)}\right) + \mu(y)$$
 
The result is blended with the original content features and decoded back into an image:
 
$$t = \alpha \cdot \text{AdaIN}(f_c, f_s) + (1 - \alpha) \cdot f_c$$
 
An `α` of 1 applies the full style, while 0 reconstructs the content image.
 
## 📁 Project Structure
 
```
.
├── app.py               # Flask web app
├── train.py             # Decoder training
├── requirements.txt
├── templates/
│   └── index.html       # Web interface
├── utils/
│   ├── models.py        # VGGEncoder and Decoder
│   └── utils.py         # AdaIN, dataset and transforms
└── examples/            # Sample images
```
 
## 🚀 Quick Start
 
### Prerequisites
 
- Python 3.10 to 3.12
- `vgg_normalised.pth` (pretrained encoder weights)
- A trained decoder checkpoint (see [Training](#-training))
 
### 1. Clone and install
 
```bash
git clone <your-repository-url>
cd <repository-folder>
 
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
 
pip install -r requirements.txt
pip uninstall -y Flask-Bootstrap
pip install Bootstrap-Flask python-dotenv
```
 
### 2. Configure
 
Create a `.env` file in the project root:
 
```env
SECRET_KEY=replace-with-a-long-random-string
UPLOAD_FOLDER=uploads
ENCODER_PATH=vgg_normalised.pth
DECODER_PATH=experiment/experiment1/decoder_2.pth
```
 
### 3. Run
 
```bash
python app.py
```
 
Open <http://localhost:5000>, upload a content image and a style image, set the strength and click **Transfer Style**.
 
> ⚠️ `python app.py` runs with the debugger enabled and is for local use only. For deployment on Linux or macOS, use `gunicorn app:app`.
 
## 🏋️ Training
 
```bash
python train.py \
  --content_dir path/to/content_images \
  --style_dir path/to/style_images \
  --vgg vgg_normalised.pth \
  --batch_size 8 \
  --epochs 2
```
 
Only the decoder is trained. It minimizes a **content loss** (feature MSE against the AdaIN target) and a **style loss** (MSE of feature means and standard deviations across encoder layers).
 
<details>
<summary><b>All training arguments</b></summary>
 
| Argument | Default | Description |
|---|---|---|
| `--content_dir` | local path | Content dataset folder |
| `--style_dir` | local path | Style dataset folder |
| `--vgg` | local path | Pretrained VGG weights |
| `--experiment` | `experiment1` | Experiment name |
| `--final_size` | `512` | Final image size |
| `--content_size` | `256` | Content image size |
| `--style_size` | `256` | Style image size |
| `--crop` | `True` | Crop images (always on) |
| `--batch_size` | `100` | Batch size |
| `--lr` | `1e-4` | Learning rate |
| `--lr_decay` | `5e-5` | Learning rate decay per batch |
| `--epochs` | `1` | Number of epochs |
| `--content_weight` | `1.0` | Content loss weight |
| `--style_weight` | `5` | Style loss weight |
| `--log_interval` | `1` | Log every N epochs |
| `--save_interval` | `2` | Save every N epochs |
| `--resume` | off | Resume from a checkpoint |
| `--decoder_path` | none | Decoder checkpoint for resuming |
| `--optimizer_path` | none | Optimizer checkpoint for resuming |
 
</details>
 
Checkpoints and sample outputs are saved to `experiment/<experiment name>/`. Set `--epochs` to at least `--save_interval`, or no checkpoint is saved.
 
## 🛠️ Troubleshooting
 
| Problem | Fix |
|---|---|
| `cannot import name 'Bootstrap4'` | Install `Bootstrap-Flask` in place of `Flask_Bootstrap` |
| `No module named 'dotenv'` | `pip install python-dotenv` |
| `'module' object is not callable` in `train.py` | Change `import tqdm` to `from tqdm import tqdm` |
| Out of memory during training | Lower `--batch_size` |
 
## 📚 Reference
 
Xun Huang and Serge Belongie, [Arbitrary Style Transfer in Real-time with Adaptive Instance Normalization](https://arxiv.org/abs/1703.06868), ICCV 2017.
 
## 👤 Author
 
**Satyajit**, MSc Data Science
 
---
 
<div align="center">
 
⭐ If you found this project useful, consider giving it a star!
 
</div>
 