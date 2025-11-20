# 🔍 RAG Experiments Repository

A comprehensive collection of Retrieval-Augmented Generation (RAG) experiments and techniques, from fundamentals to advanced implementations.

## 📚 What is RAG?

Retrieval-Augmented Generation (RAG) is a technique that enhances Large Language Models (LLMs) by providing them with relevant context from external knowledge sources. Instead of relying solely on the model's training data, RAG systems:

1. **Retrieve** relevant documents from a knowledge base
2. **Augment** the user's query with this context
3. **Generate** responses using both the query and retrieved information

This approach significantly improves accuracy, reduces hallucinations, and enables LLMs to work with up-to-date or domain-specific information.

## 🗂️ Repository Structure

### 01. Fundamentals
Core concepts and building blocks of RAG systems.

- **[Basic RAG Pipeline](01_fundamentals/01_basic_rag.ipynb)**
  - Introduction to RAG architecture
  - Document loading and embedding
  - Vector stores and retrieval
  - Simple question-answering

- **[Chunking Strategies](01_fundamentals/02_chunking_strategies.ipynb)**
  - Text splitting techniques
  - Chunk size optimization
  - Overlap strategies
  - Semantic chunking

### 02. Advanced Techniques
Enhanced retrieval methods for improved performance.

- **[Hybrid Search](02_advanced_techniques/01_hybrid_search.ipynb)**
  - Combining BM25 (keyword) and vector search
  - Reciprocal rank fusion
  - Balancing semantic and lexical retrieval

- **[HyDE (Hypothetical Document Embeddings)](02_advanced_techniques/02_hyde.ipynb)**
  - Generating hypothetical answers
  - Improving retrieval with synthetic documents
  - When and how to use HyDE

- **[Parent Document Retriever](02_advanced_techniques/03_parent_document_retriever.ipynb)**
  - Retrieving smaller chunks, returning larger context
  - Multi-level document indexing
  - Balancing precision and context

- **[Self-Query Retriever](02_advanced_techniques/04_self_query.ipynb)**
  - Metadata filtering with natural language
  - Structured vs unstructured queries
  - Dynamic query construction

### 03. Evaluation & Optimization
Measuring and improving RAG system performance.

- **[RAG Evaluation](03_evaluation/01_rag_evaluation.ipynb)**
  - Retrieval metrics (precision, recall, MRR, NDCG)
  - Generation quality metrics (faithfulness, relevance)
  - End-to-end evaluation frameworks
  - Benchmarking techniques

## 🚀 Getting Started

### Prerequisites

```bash
pip install langchain langchain-openai langchain-community chromadb openai tiktoken pypdf rank_bm25 ragas
```

### API Keys Required

Most notebooks require API keys from:
- **OpenAI**: [Get your API key](https://platform.openai.com/account/api-keys)
- Some advanced notebooks may use other providers (Anthropic, Google, etc.)

### Running Notebooks

1. Clone this repository
2. Install dependencies
3. Open notebooks in Jupyter or Google Colab
4. Add your API keys when prompted
5. Follow along with the experiments

Each notebook includes:
- Detailed explanations and comments
- Working code examples
- Visual diagrams where applicable
- Hands-on exercises at the end

## 📖 Learning Path

**Beginners**: Start with `01_fundamentals` in order
1. Understand basic RAG architecture
2. Learn about chunking strategies
3. Experiment with different chunk sizes

**Intermediate**: Move to `02_advanced_techniques`
1. Explore hybrid search for better retrieval
2. Try HyDE for complex queries
3. Implement parent document retrieval

**Advanced**: Study `03_evaluation`
1. Learn to measure RAG performance
2. Optimize your retrieval pipeline
3. Benchmark different approaches

## 🎯 Key Concepts Covered

- **Vector Embeddings**: Converting text to numerical representations
- **Similarity Search**: Finding relevant documents efficiently
- **Retrieval Strategies**: Various approaches to fetch relevant context
- **Prompt Engineering**: Crafting effective prompts with context
- **Evaluation Metrics**: Measuring retrieval and generation quality
- **Optimization**: Improving speed and accuracy

## 🛠️ Technologies Used

- **LangChain**: Framework for LLM applications
- **OpenAI**: GPT models and embeddings
- **ChromaDB**: Vector database
- **FAISS**: Efficient similarity search
- **BM25**: Keyword-based retrieval
- **RAGAS**: RAG evaluation framework

## 💡 Use Cases

RAG systems are valuable for:
- **Question Answering**: Over private documents or knowledge bases
- **Customer Support**: Context-aware chatbots
- **Research Assistance**: Literature review and synthesis
- **Code Documentation**: Searching and explaining codebases
- **Legal/Medical**: Domain-specific information retrieval

## 🤝 Contributing

Feel free to:
- Open issues for bugs or suggestions
- Submit pull requests with improvements
- Share your own RAG experiments
- Suggest new techniques to explore

## 📚 Additional Resources

- [LangChain Documentation](https://python.langchain.com/)
- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Pinecone's RAG Guide](https://www.pinecone.io/learn/retrieval-augmented-generation/)
- [RAG Papers Collection](https://github.com/hymie122/RAG-Survey)

## 📝 License

MIT License - feel free to use these experiments for learning and projects.

---

**Happy Learning!** 🎓

If you find these experiments helpful, please star ⭐ the repository!
