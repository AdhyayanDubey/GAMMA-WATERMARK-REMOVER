# 🌟 Gamma Watermark Remover

A powerful, locally-hosted web application designed to seamlessly remove the "Made with Gamma" branding from exported PDF and PowerPoint (.pptx) presentations. 

Built with a FastAPI backend and a clean web interface, this tool intelligently parses document structures to detect and eliminate watermark elements without compromising the original content's quality or layout.

## ✨ Features
- **PDF Support:** Safely scans and removes watermarked images and embedded links.
- **PPTX Support:** Cleans up Master Slide layouts where static watermarks are typically injected.
- **Web Interface:** Easy-to-use drag-and-drop UI.
- **Fast & Local:** All processing happens entirely on your machine. Privacy is guaranteed.

## 🚀 Quick Start

### Prerequisites
- Python 3.7 or higher

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/gamma-ai-watermark-remover.git
   cd gamma-ai-watermark-remover
   ```

2. **Set up a virtual environment (recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Start the application:**
   ```bash
   python app.py
   ```

5. **Access the Web UI:**
   Open your browser and navigate to [http://localhost:8999](http://localhost:8999)

## 🛠️ How It Works

- **PowerPoint (.pptx):** The system deeply inspects `prs.slide_layouts`. If a persistent shape contains a hyperlink routing to `gamma.app` and is positioned in the presentation's lower corners, it is safely extracted.
- **PDF Documents:** By iterating over PyMuPDF page objects, the tool identifies clickable images corresponding to the Gamma domain and scrubs them from the rendering stream.

## 📦 Core Dependencies
- [FastAPI](https://fastapi.tiangolo.com/) & [Uvicorn](https://www.uvicorn.org/) - High-performance web framework.
- [PyMuPDF (fitz)](https://pymupdf.readthedocs.io/) - Precision PDF parsing.
- [python-pptx](https://python-pptx.readthedocs.io/) - Advanced PowerPoint manipulation.
- [Jinja2](https://jinja.palletsprojects.com/) - Frontend HTML templating.

## ⚠️ Disclaimer
This tool is developed purely for **educational purposes and personal use**. It demonstrates document parsing and manipulation techniques. We are not officially affiliated with Gamma. If you utilize Gamma for professional or commercial purposes, please consider subscribing to their premium tiers to natively remove watermarks and support the developers.
