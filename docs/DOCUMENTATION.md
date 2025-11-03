# LLM Fundamentals - Documentation

## Overview

This repository contains comprehensive learning materials for understanding Large Language Models (LLMs), organized as a series of Jupyter Notebooks with detailed explanations, analogies, and practical examples.

## Repository Structure

```
LLM-Fundamentals/
├── .gitignore                              # Python/Jupyter gitignore rules
├── README.md                               # Main repository documentation
├── requirements.txt                        # Python dependencies
├── docs/
│   ├── DOCUMENTATION.md                    # This file - detailed documentation
│   └── SETUP_GUIDE.md                      # Setup and learning guide
└── notebooks/
    ├── 01_LLM_Architectures.ipynb         # LLM basics and Transformer architecture
    ├── 02_Prompt_Engineering.ipynb        # Effective prompting techniques
    └── 03_Training_and_Decoding.ipynb     # Training process and text generation
```

## Notebooks Overview

### 1. LLM Architectures (`01_LLM_Architectures.ipynb`)

**Topics Covered:**
- What is a Large Language Model?
- The Transformer Architecture and Self-Attention mechanism
- Three main types of Transformers:
  - Encoder-Only Models (BERT) - for text understanding
  - Decoder-Only Models (GPT, Claude) - for text generation
  - Encoder-Decoder Models (T5, BART) - for text transformation

**Key Concepts:**
- Next-word prediction as the foundation of LLMs
- How self-attention enables understanding of context
- Choosing the right model type for different tasks

**Learning Objectives:**
- Understand the fundamental architecture behind all modern LLMs
- Distinguish between different transformer types and their use cases
- Grasp the concept of self-attention through practical analogies

---

### 2. Prompt Engineering (`02_Prompt_Engineering.ipynb`)

**Topics Covered:**
- What is a prompt and why it matters
- Key prompting principles:
  - Being specific and clear
  - Giving the model a role
  - Providing output format instructions
- Basic techniques:
  - Zero-shot prompting
  - Few-shot prompting (with examples)
- Advanced techniques:
  - Chain-of-Thought (CoT) prompting
- Understanding and mitigating hallucinations

**Key Concepts:**
- How prompt quality directly affects output quality
- The power of few-shot learning with just 2-3 examples
- Why "Let's think step-by-step" dramatically improves reasoning
- The fundamental nature of hallucinations and how RAG helps

**Learning Objectives:**
- Write effective prompts that get high-quality results
- Apply few-shot and chain-of-thought techniques appropriately
- Understand LLM limitations and when to verify outputs
- Recognize hallucinations and know mitigation strategies

---

### 3. Training and Decoding (`03_Training_and_Decoding.ipynb`)

**Topics Covered:**
- How LLMs are trained:
  - Pre-training (the foundation)
  - Fine-tuning (specialization)
- How LLMs generate text (decoding process)
- Decoding parameters:
  - Temperature (creativity control)
  - Top-k (vocabulary limiting)
  - Top-p / Nucleus Sampling (dynamic filtering)

**Key Concepts:**
- Pre-training vs fine-tuning: cost, purpose, and use cases
- Token-by-token generation process
- How decoding parameters affect creativity vs accuracy
- When to use low vs high temperature settings

**Learning Objectives:**
- Understand the two-phase training process
- Grasp how text generation works under the hood
- Learn to adjust temperature and sampling parameters
- Know which settings to use for different tasks

---

## Key Learning Themes

### 1. Beginner-Friendly Explanations

All content is written with the assumption of **no prior AI/ML knowledge**. Concepts are explained using:
- Simple language avoiding unnecessary jargon
- Real-world analogies (detective, storyteller, translator)
- Step-by-step breakdowns of complex processes
- Visual examples and comparisons

### 2. Practical Focus

The notebooks emphasize:
- **Why** concepts matter in practice
- **When** to use specific techniques
- **How** to apply knowledge to real tasks
- Common pitfalls and how to avoid them

### 3. Progressive Learning

The three notebooks build upon each other:

```
01. Architectures → Understand WHAT LLMs are
                    ↓
02. Prompting     → Learn HOW to use them effectively
                    ↓
03. Training      → Understand HOW they work internally
```

---

## Technical Details

### Dependencies

The repository uses minimal dependencies focused on running and viewing notebooks:

- **JupyterLab** - Interactive notebook environment
- **NumPy** - Numerical computing (for potential examples)
- **Pandas** - Data manipulation (for potential examples)
- **Matplotlib** - Visualization (for potential diagrams)
- **scikit-learn** - ML utilities (for potential examples)

### Python Version

- **Recommended**: Python 3.11 or higher
- **Minimum**: Python 3.8

### Operating System

- Cross-platform: Works on Windows, macOS, and Linux
- PowerShell-specific commands provided for Windows users

---

## Learning Path

### Recommended Approach

1. **Sequential Reading**: Work through notebooks in order (01 → 02 → 03)
2. **Take Notes**: Use the markdown cells as a reference, but write your own summary
3. **Experiment**: Try the prompting techniques in ChatGPT or Claude as you learn them
4. **Practice**: After completing all notebooks, test your knowledge by explaining concepts to someone else

### Time Commitment

- **Each Notebook**: 30-45 minutes to read thoroughly
- **Total Course**: 2-3 hours for initial completion
- **Recommended**: Spread over 3 separate study sessions

### Additional Resources

After completing these notebooks, consider exploring:
- **Module 4**: RAG (Retrieval-Augmented Generation) to solve hallucinations
- **Module 5**: Fine-tuning techniques and domain adaptation
- **Module 6**: Deployment and production considerations

---

## FAQ

### Q: Do I need to know Python to use these notebooks?
**A:** No! These notebooks are 90% explanatory markdown. No coding is required. However, basic Python knowledge will help if you want to experiment with examples in the future.

### Q: Do I need a GPU to run these notebooks?
**A:** No! These are learning notebooks without computationally intensive code. They will run on any computer with Python installed.

### Q: Can I use these notebooks as a reference later?
**A:** Absolutely! That's exactly what they're designed for. The detailed explanations and analogies make them great reference material.

### Q: I'm an experienced developer. Is this too basic?
**A:** The architecture and technical concepts are accurate and comprehensive. The explanations are beginner-friendly, but the content covers what you need to understand LLMs properly, regardless of experience level.

### Q: What should I study after this?
**A:** After completing these fundamentals:
1. Practice prompt engineering with real LLM APIs
2. Learn about RAG (Retrieval-Augmented Generation)
3. Explore vector databases and embeddings
4. Study fine-tuning techniques
5. Build a small project using an LLM API

---

## Troubleshooting

### JupyterLab won't start
```powershell
# Check if Jupyter is installed
pip show jupyterlab

# Reinstall if needed
pip uninstall jupyterlab
pip install jupyterlab

# Try launching again
jupyter lab
```

### Import errors in notebooks
```powershell
# Ensure you're in the correct virtual environment
# Reinstall dependencies
pip install -r requirements.txt
```

### Notebook won't open
- Try opening in VS Code with the Jupyter extension
- Alternatively, use `jupyter notebook` instead of `jupyter lab`

---

## Contributing

This is a personal learning repository, but if you find errors or have suggestions for improvements:
1. Feel free to fork the repository
2. Make your improvements
3. Submit a pull request with a clear description

---

## License

This is an educational resource created for personal learning. Feel free to use it for your own education.

---

## Acknowledgments

- Content based on the **OCI Generative AI Professional** course
- Inspired by the need for clear, beginner-friendly AI/ML education
- Built with knowledge from the broader LLM research community

---

**Last Updated**: November 2025  
**Author**: lakipop  
**Version**: 1.0
