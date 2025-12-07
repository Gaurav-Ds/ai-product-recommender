# AI-Powered E-commerce Product Recommender

## 🔥 Overview
An intelligent product recommendation system powered by DeepSeek-R1 (via Ollama) that analyzes user queries and suggests relevant products from a predefined database. Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for e-commerce platforms, online stores, and businesses looking to enhance their product discovery experience.

The application demonstrates advanced AI-powered recommendation systems with natural language understanding, making it ideal for improving customer shopping experiences and increasing conversion rates.

## 🎯 Key Features
- **Intelligent Product Matching**: Uses DeepSeek-R1 to analyze user intent and match with relevant products
- **Predefined Product Database**: Includes curated product recommendations for laptops, smartphones, and headphones
- **Natural Language Queries**: Users can ask questions in natural language (e.g., "best smartphone under $500")
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate product recommendations

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication

## 🏗️ Architecture / Flow
- User submits a product query via Gradio UI or POST request
- Application uses DeepSeek-R1 to analyze query intent and identify relevant product categories
- LLM matches the query with products from the predefined database
- Top product recommendations are returned to the user
- Error handling ensures graceful degradation if the LLM service is unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama

### 2️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 3️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-product-recommender.git
cd ai-product-recommender
```

### 4️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 5️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python product_recommender.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 6️⃣ Usage Examples

**Gradio Interface:**
1. Launch `product_recommender.py`
2. Enter your product query (e.g., "best smartphone under $500")
3. Click submit to get AI-generated product recommendations

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── product_recommender.py # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **Product Database**: Customizable in `product_recommender.py`

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

