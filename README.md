# 🧠 US Census RAG Chatbot (NVIDIA NIM + Streamlit + FAISS)

This project is a **Retrieval-Augmented Generation (RAG) chatbot** built with **NVIDIA NIM models**, **FAISS**, and **Streamlit**.

It allows a user to ask questions about **US Census PDF documents**, and the application will:
1. Load and process the PDFs
2. Split them into semantic chunks
3. Generate embeddings using NVIDIA Embeddings
4. Store them inside a FAISS vector database
5. Retrieve the most relevant chunks based on the user's question
6. Feed those chunks to an LLM (**Llama 3 70B Instruct from NVIDIA NIM**) to produce an accurate answer grounded in the documents


## ✅ Features

✔ Loads US Census PDF files from a directory  
✔ Splits documents into embeddings-friendly chunks  
✔ Embeds and stores vectors inside FAISS  
✔ Uses NVIDIA NIM embeddings + Llama-3-70B Instruct model  
✔ Answers any user query strictly from the documents  
✔ Shows retrieved chunks for transparency (inside Streamlit expander)


## 📁 Project Structure

```
.
├── us_census/                # Directory containing PDF files
├── app.py                    # Main Streamlit application
├── requirements.txt
└── README.md
```


## 🛠️ How It Works (Simplified)

| Step | Description |
|------|-------------|
| 1. Load PDFs | Reads all PDFs from `./us_census` |
| 2. Split Text | Uses RecursiveCharacterTextSplitter (chunk size ~700 tokens) |
| 3. Embeddings | NVIDIA Embeddings model converts text → vector embeddings |
| 4. Vector DB | FAISS stores document vectors for similarity search |
| 5. Retrieval | Finds the most relevant chunks for a user question |
| 6. LLM Response | Llama-3-70B Instruct answers using retrieved context only |


## ▶️ Running the App

1. **Install dependencies**
```
pip install -r requirements.txt
```

2. **Set NVIDIA API Key**
Create a `.env` file:
```
NVIDIA_API_KEY=your_api_key_here
```

3. **Place PDFs**
Put all census PDF files inside:
```
./us_census
```

4. **Run Streamlit**
```
streamlit run app.py
```

After launch, a browser will open where you can ask questions.


## 🧪 Example Usage

Click **"Documents Embedding"** → builds FAISS vector store  
Ask any question such as:

```
What was the population growth between 2000 and 2010?
How does census data impact federal funding allocation?
```

The app will:
- Retrieve relevant document chunks
- Feed them to the model
- Display an accurate answer based on real data

A Streamlit expander shows the retrieved text for transparency.


## ✅ Tech Stack

| Component | Purpose |
|-----------|---------|
| Streamlit | UI for interaction |
| NVIDIAEmbeddings | Converts text to vector embeddings |
| Llama-3-70B Instruct (NIM) | Generates grounded answers |
| FAISS | Vector similarity search |
| PyPDFDirectoryLoader | Reads multiple PDFs |
| RAG Pipeline | Prevents hallucination |


## Why It Matters

RAG ensures answers come from **real documents**, not the model’s imagination.  
Perfect for:
- Academic and government datasets
- Research and policy analysis
- Auditable AI systems

## 📜 License
Free for educational and research use.
