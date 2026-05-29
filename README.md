# 🏥 An AI powered Healthcare Customer Assistance System using Transformer Model

A Transformer-based Healthcare Customer Support Chatbot built using **DistilBERT**, **PyTorch**, and **Gradio** for intelligent healthcare query handling. The chatbot can understand user intents such as appointment booking, doctor availability, emergency services, medicines, diet suggestions, health checkup packages, and more.

This project demonstrates the use of **Natural Language Processing (NLP)** and **Transformer Models** for building an AI-powered healthcare assistance system.

---

## 📌 Features

* 🤖 Transformer-based intent classification using DistilBERT
* 🏥 Healthcare customer support automation
* 📅 Appointment booking support
* 👨‍⚕️ Doctor and department information
* 💊 Medicine recommendations and health guidance
* 🚑 Emergency and ambulance support queries
* 🥗 Diet and nutrition suggestions
* 🧪 Health checkup package information
* 🌐 Interactive chatbot interface using Gradio
* 📚 JSON-based custom healthcare intent dataset

---

## 🛠️ Technologies Used

* Python
* PyTorch
* Hugging Face Transformers
* DistilBERT
* Scikit-learn
* NumPy
* Gradio
* JSON Dataset
* Google Colab

---

## 📖 Dataset Information

The chatbot uses a custom healthcare intent dataset stored in `intents.json`.

The dataset contains:

* Intent Tags
* User Query Patterns
* Predefined Responses

### Example Intents

* Greeting
* Appointment Booking
* Doctor Availability
* Emergency Services
* COVID Queries
* Health Packages
* Diet & Nutrition
* Medicine Suggestions
* Mental Health Support
* Physiotherapy
* ICU Availability
* Ambulance Support

The dataset currently includes multiple healthcare-related intents with various user query patterns and responses for better conversational understanding.

---

## ⚙️ Working of the Project

### 1. Data Loading

The chatbot loads healthcare intents from the JSON dataset.

### 2. Text Preprocessing

The user query patterns are tokenized using the DistilBERT tokenizer.

### 3. Label Encoding

Intent tags are converted into numerical labels using Scikit-learn's `LabelEncoder`.

### 4. Model Training

A pre-trained DistilBERT model is fine-tuned for intent classification.

### 5. Intent Prediction

The chatbot predicts the intent of the user's message using the trained Transformer model.

### 6. Response Generation

A predefined response is selected based on the predicted intent.

### 7. User Interface

Gradio provides an interactive web-based chatbot interface.

---

## 🧠 Model Used

### DistilBERT

The project uses:

```python
DistilBertForSequenceClassification
```

with:

```python
DistilBertTokenizerFast
```

DistilBERT is a lightweight and faster version of BERT that provides efficient NLP performance with reduced computational cost.

---

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/healthcare-chatbot.git
cd healthcare-chatbot
```

### Step 2: Install Dependencies

```bash
pip install transformers torch scikit-learn numpy gradio
```

---

## ▶️ Run the Project

Open the notebook in:

* Google Colab
* Jupyter Notebook

Run all notebook cells sequentially.

The Gradio interface will launch automatically.

---

## 💻 Sample Queries

### Appointment Queries

* "Book doctor appointment"
* "Schedule appointment on Monday"
* "Check my appointment"

### Doctor Queries

* "Heart specialist"
* "Skin specialist doctor"
* "Doctor contact number"

### Emergency Queries

* "Need ambulance"
* "Emergency services"
* "ICU availability"

### Medicine Queries

* "Medicine for fever"
* "Cold and cough medicine"
* "Headache treatment"

### Diet Queries

* "Weight loss diet"
* "Healthy food suggestions"
* "Diet for diabetes"

---

## 📊 Workflow

```text
User Query
     ↓
Intent Detection using DistilBERT
     ↓
Intent Classification
     ↓
Response Selection from intents.json
     ↓
Healthcare Chatbot Response
```

---

## 🎯 Applications

* Hospital Customer Support
* Healthcare Assistance Systems
* Medical Appointment Systems
* Virtual Health Guidance
* Telemedicine Support
* Automated Healthcare FAQ Systems

---

## 🔮 Future Improvements

* Add multilingual support
* Integrate real hospital database
* Add voice assistant support
* Deploy on cloud platforms
* Integrate real-time appointment scheduling
* Add patient authentication
* Use advanced Transformer models
* Add symptom severity prediction
* Store chat history and analytics

---

## 📸 Interface

The chatbot interface is built using Gradio and provides a simple web-based interaction system for healthcare-related conversations.

---

## 📈 Advantages

* Fast and lightweight Transformer model
* Easy to train and customize
* User-friendly interface
* Supports multiple healthcare domains
* Reduces hospital support workload
* Improves response automation

---

## ⚠️ Disclaimer

This chatbot is designed for educational and research purposes only.

It does not replace professional medical advice, diagnosis, or treatment. Users should consult certified healthcare professionals for serious medical conditions.

---

## 👩‍💻 Author

**Devyani Parate**

Research Project on An AI powered Healthcare Customer Assistance System using Transformer Model.

---

## ⭐ If You Like This Project

Give this repository a star ⭐ and support the project.
