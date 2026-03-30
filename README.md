# 🎮 FinanceQuest: Desktop Financial Simulation
> **Master your money, predict your future, and outsmart the market.**

![Python Version](https://img.shields.io/badge/python-3.7+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Framework](https://img.shields.io/badge/framework-Pygame-orange.svg)
![AI](https://img.shields.io/badge/AI-LangChain%20%2B%20Azure-blue)

FinanceQuest is a comprehensive financial simulation game built with **Python** and **Pygame** that teaches personal finance, investment, and life planning through realistic decision-based gameplay.

---

## 🌟 Key Features

### 🕹️ Core Gameplay
* **2-Year Simulation:** Simulates 24 months of financial decisions, with 3 actions per month
* **Character Customization:** Choose your social class, education level, and difficulty.
* **Well-Being Engine:** Balance **Happiness** and **Stress** levels to avoid burnout.
* **Dynamic Events:** Face market crashes, medical emergencies, and job losses.
* **🤖 AI Assistant:** Chat with **"Finley the Financial Fox"** for personalized advice using **LangChain** and **Azure OpenAI**.

### 📊 Data Science & ML
1.  **Post-Game Dashboard:** After playing, view a beautifully styled dashboard (built with `pandas` and `matplotlib`) showing your net worth progression and asset composition.
2.  **Goal Prediction (Machine Learning):** A `scikit-learn` model predicts your likelihood of success based on your first 6 months of play. The model learns from your play history—the more you play, the smarter it gets!

---

## 🚀 Installation & Setup

### Prerequisites
* Python 3.7 or higher
* pip (Python package installer)

### Steps
1.  **Clone the repository**
    ```bash
    git clone [https://github.com/yourusername/FinanceQuest.git](https://github.com/yourusername/FinanceQuest.git)
    cd FinanceQuest
    ```

2.  **Install required packages**
    ```bash
    pip install pygame pandas matplotlib scikit-learn joblib python-dotenv langchain langchain-openai langchain-community
    ```

3.  **Setup Azure OpenAI (Optional)**
    Create a `.env` file in the root directory:
    ```text
    AZURE_OPENAI_ENDPOINT=your_endpoint
    AZURE_OPENAI_API_KEY=your_key
    AZURE_OPENAI_API_VERSION=2023-05-15
    AZURE_OPENAI_DEPLOYMENT=your_deployment_name
    ```

---

## 🎮 How to Play

### Running the Game
```bash
# Windows
python inject_wins.py
python train_goal_model.py
python rijika.py

# macOS/Linux
python3 inject_wins.py
python3 train_goal_model.py
python3 rijika.py
