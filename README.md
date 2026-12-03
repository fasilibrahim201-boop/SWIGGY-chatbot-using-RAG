# 🍔 Swiggy AI Food Assistant Chatbot

An AI-powered conversational chatbot developed using Python and Natural Language Processing (NLP) to help users explore food categories, discover food varieties, and understand food delivery services.

## 📌 Project Overview

The Swiggy AI Food Assistant is a chatbot that understands natural language queries and provides relevant food-related information using semantic search and an AI language model.

It uses Sentence Transformers to identify relevant information and Qwen2.5-1.5B-Instruct to generate friendly and informative responses.

## ✨ Features

- AI-powered food assistant
- Natural language query understanding
- Semantic search using Sentence Transformers
- Food category exploration
- Biriyani and pizza variety recommendations
- Vegetarian and food preference queries
- JSON-based knowledge storage
- Interactive command-line chatbot
- Context-based response generation
- Prevents inventing prices, discounts, restaurants, or live delivery information

## 🛠️ Technologies Used

- Python
- PyTorch
- Transformers
- Sentence Transformers
- Hugging Face
- BeautifulSoup
- Requests
- JSON

## 🧠 AI Models

- **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`
- **Language Model:** `Qwen/Qwen2.5-1.5B-Instruct`

## 📂 Project Structure

```text
Swiggy-AI-Chatbot/
│
├── swiggy(1).ipynb
├── swiggy_data.json
├── README.md
└── requirements.txt
```

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Swiggy-AI-Chatbot.git
```

### 2. Navigate to the Project

```bash
cd Swiggy-AI-Chatbot
```

### 3. Install Dependencies

```bash
pip install requests beautifulsoup4 sentence-transformers transformers accelerate torch
```

### 4. Run the Notebook

Open the notebook using Jupyter Notebook or Google Colab.

Execute the cells in order to initialize the chatbot and start interacting with it.

## 💬 Example Conversations

**User:** I am hungry.

**Swiggy Bot:** I can help you explore different food categories and varieties.

**User:** Suggest some biriyani.

**Swiggy Bot:** You can explore Chicken Biryani, Mutton Biryani, Hyderabadi Biryani, Kerala Dum Biryani, Malabar Biryani and more.

**User:** I want vegetarian food.

**Swiggy Bot:** You can explore vegetarian options such as Vegetable Biryani, Paneer Pizza and other available food varieties in the knowledge base.

## 🔍 How It Works

1. The chatbot loads food-related information from a JSON knowledge base.
2. Sentence Transformer converts the knowledge into vector embeddings.
3. User queries are converted into embeddings.
4. Semantic search retrieves relevant information.
5. The retrieved facts are passed to the Qwen language model.
6. The model generates a friendly response based on the retrieved information.
7. The chatbot displays the response in the terminal.

## 🎯 Project Objectives

- Build an intelligent food assistance chatbot.
- Understand natural language food-related queries.
- Apply semantic search and AI text generation.
- Provide context-based food recommendations.
- Demonstrate the practical application of NLP and Large Language Models.

## 🚀 Future Enhancements

- Integration with a real food ordering API
- Restaurant recommendations based on location
- Real-time food availability
- Price and delivery time integration
- Web-based chatbot interface
- User login and personalized preferences
- Multilingual support including Malayalam

## 👨‍💻 Author

**Ibrahim Fasil**

BCA Student

## 📄 License

This project is developed for educational and academic purposes.
