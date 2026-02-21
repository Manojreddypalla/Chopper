# 🩺 CHOPPER

**Multimodal Medical Image Routing and Analysis System**

> “An intelligent medical assistant that uses Vision-Language Models to analyze images, route them to specialized medical AI models, and explain the results locally.”
> 

---

# 📌 Overview

CHOPPER is a local multimodal AI system that analyzes medical images using a **Vision-Language Model (VLM) as a router** and **specialized medical Computer Vision models for disease detection**, then generates **human-readable explanations**.

It acts as an intelligent medical assistant capable of understanding different medical image types and selecting the appropriate AI model automatically.

This project is designed for **educational, research, and AI engineering purposes**.

---

# 🧠 Core Idea

Traditional systems use one model for one task. CHOPPER uses a **router architecture**:

```
Image
  ↓
Vision-Language Model (Router)
  ↓
Specialized Medical Model
  ↓
Detection Results
  ↓
Vision-Language Model (Explanation)
  ↓
Human-readable output
```

This makes the system modular, scalable, and intelligent.

---

# ⚙️ Architecture

```
CHOPPER
│
├── VLM Router (llava:7b)
│      ├── Identifies image type
│      ├── Determines analysis required
│      └── Selects appropriate model
│
├── Medical Detection Models
│      ├── TorchXRayVision (Chest X-rays)
│      ├── Future: MRI models
│      ├── Future: Skin lesion models
│
├── Explanation Engine (llava:7b)
│      └── Converts detection results into natural language
│
└── API Layer
       └── Allows integration with Node.js, Robin, or other systems
```

---

# 🤖 Models Used

## Vision-Language Model (VLM)

**Model:** `llava:7b`

**Role:**

- Image understanding
- Routing decisions
- Explanation generation

Runs locally using Ollama.

---

## Medical Detection Model

**Model:** TorchXRayVision DenseNet-121

**Role:**

- Detect pneumonia
- Detect lung abnormalities
- Detect nodules (possible tumor indicators)
- Multi-disease classification

Runs locally using PyTorch.

---

## Optional Future Models

- Qwen2-VL-7B (advanced VLM)
- Brain MRI tumor detection model
- Skin lesion classification model

---

# 🧩 Features

- Multimodal AI architecture
- Intelligent model routing
- Medical image analysis
- Automatic explanation generation
- Fully local execution
- Modular and extensible design
- API-ready for integration
- GPU acceleration support

---

# 🖥️ Example Workflow

Input:

```
User provides chest_xray.png
```

CHOPPER:

```
Step 1: VLM identifies image as chest X-ray
Step 2: Routes image to TorchXRayVision
Step 3: Detects pneumonia probability: 82%
Step 4: VLM generates explanation
```

Output:

```
Image Type: Chest X-ray

Detection:
Pneumonia probability: 82%

Explanation:
The image shows signs consistent with pneumonia. Further medical evaluation is recommended.
```

---

# 📁 Project Structure

```
chopper/
│
├── router/
│   └── vlm_router.py
│
├── models/
│   └── chest/
│       └── detector.py
│
├── explanation/
│   └── vlm_explainer.py
│
├── core/
│   └── chopper.py
│
├── api/
│   └── server.py
│
├── test_images/
│
└── README.md
```

---

# 🚀 Installation

## Requirements

- Python 3.10+
- NVIDIA GPU (RTX 4060 recommended)
- Ollama installed

---

## Install dependencies

```
pip install torch torchvision torchxrayvision pillow flask opencv-python
```

Install Ollama model:

```
ollama pull llava:7b
```

---

# ▶️ Usage

Run CHOPPER:

```
python chopper/core/chopper.py
```

Analyze image:

```
result=chopper.analyze("test_images/chest_xray.png")
print(result)
```

---

# 🧪 Example Output

```
{
  "domain":"chest_xray",
  "detections": {
    "Pneumonia":0.82,
    "Mass":0.41
  },
  "explanation":"The image shows signs consistent with pneumonia."
}
```

---

# 🔬 Use Cases

- Medical AI research
- Educational projects
- AI system architecture learning
- Multimodal AI experimentation
- AI routing system design

---

# 🔒 Disclaimer

This project is for **educational and research purposes only**.

It is **not intended for real medical diagnosis**.

Always consult qualified medical professionals for actual medical evaluation.

---

# 🧠 Future Improvements

- Add more specialized medical models
- Upgrade to Qwen2-VL-7B
- Add real-time webcam support
- Integrate with Robin AI agent
- Add Node.js frontend
- Add REST API

---

# 🏴‍☠️ Project Inspiration

Named after **Tony Tony Chopper** from *One Piece*, the doctor of the Straw Hat crew.

Just like Chopper diagnoses and explains medical conditions, this system analyzes and explains medical images using AI.

---

# 👨‍💻 Author

Manoj Reddy

AI Systems | Multimodal AI | Medical AI | Autonomous Agents
