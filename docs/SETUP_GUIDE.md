# Setup and Learning Guide

This guide will walk you through setting up your environment and provide a structured learning path through the LLM Fundamentals repository.

## Table of Contents
1. [Initial Setup](#initial-setup)
2. [Learning Path](#learning-path)
3. [How to Use These Notebooks](#how-to-use-these-notebooks)
4. [Tips for Effective Learning](#tips-for-effective-learning)
5. [Next Steps](#next-steps)

---

## Initial Setup

### Prerequisites

Before starting, ensure you have:
- **Python 3.8+** installed (Python 3.11+ recommended)
- **Git** installed (to clone the repository)
- **Basic command line knowledge**
- **A text editor or IDE** (VS Code recommended)

### Step-by-Step Setup

#### 1. Clone the Repository

Open your terminal (PowerShell on Windows) and run:

```powershell
# Navigate to where you want to store the project
cd "d:\Projects\Machine Learning"

# Clone the repository
git clone https://github.com/lakipop/LLM-Fundamentals.git

# Navigate into the project directory
cd LLM-Fundamentals
```

#### 2. Create a Virtual Environment

Virtual environments keep your project dependencies isolated.

**On Windows (PowerShell):**
```powershell
# Create virtual environment
python -m venv venv

# Activate the virtual environment
.\venv\Scripts\Activate.ps1

# If you get an execution policy error, run this first:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**On macOS/Linux:**
```bash
# Create virtual environment
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate
```

You should see `(venv)` appear at the start of your command prompt, indicating the virtual environment is active.

#### 3. Install Dependencies

With your virtual environment activated:

```powershell
# Upgrade pip first (recommended)
python -m pip install --upgrade pip

# Install all required packages
pip install -r requirements.txt
```

This will install:
- JupyterLab (notebook environment)
- NumPy (numerical computing)
- Pandas (data manipulation)
- Matplotlib (visualization)
- scikit-learn (ML utilities)

#### 4. Launch JupyterLab

```powershell
jupyter lab
```

This will:
1. Start a local Jupyter server
2. Automatically open JupyterLab in your default web browser
3. Display the file browser on the left side

**Note**: Keep this terminal window open while working with notebooks. To stop JupyterLab, press `Ctrl+C` in the terminal.

#### 5. Navigate to Notebooks

In the JupyterLab interface:
1. Use the file browser on the left
2. Navigate to the `notebooks/` folder
3. Click on `01_LLM_Architectures.ipynb` to start!

---

## Learning Path

### Week 1: Foundations

#### Session 1: Understanding LLM Architectures (Day 1-2)
- **Read**: `01_LLM_Architectures.ipynb`
- **Time**: 45 minutes
- **Goals**:
  - Understand what LLMs are at a fundamental level
  - Learn about the Transformer architecture
  - Distinguish between Encoder, Decoder, and Encoder-Decoder models

**Action Items**:
- [ ] Read through the entire notebook
- [ ] Summarize in your own words: What is an LLM?
- [ ] Create a simple comparison table of the three transformer types
- [ ] Think of a real-world project and identify which model type would be best

#### Session 2: Mastering Prompt Engineering (Day 3-4)
- **Read**: `02_Prompt_Engineering.ipynb`
- **Time**: 45 minutes
- **Goals**:
  - Learn the principles of effective prompting
  - Master zero-shot and few-shot techniques
  - Understand Chain-of-Thought prompting
  - Recognize and mitigate hallucinations

**Action Items**:
- [ ] Read through the entire notebook
- [ ] Try examples in ChatGPT or Claude:
  - Write a bad prompt and a good prompt for the same task
  - Test zero-shot vs few-shot prompting
  - Use "Let's think step-by-step" on a math problem
- [ ] Document which techniques work best for different tasks

#### Session 3: Understanding Training and Decoding (Day 5-7)
- **Read**: `03_Training_and_Decoding.ipynb`
- **Time**: 45 minutes
- **Goals**:
  - Understand how LLMs are trained
  - Learn how text generation works
  - Master temperature and sampling parameters

**Action Items**:
- [ ] Read through the entire notebook
- [ ] If using an API, experiment with different temperature settings:
  - Try temperature=0.1 for a factual question
  - Try temperature=1.0 for creative writing
  - Compare the outputs
- [ ] Create a reference sheet for when to use which parameters

---

## How to Use These Notebooks

### Reading the Notebooks

These notebooks are **primarily documentation**, not executable code. They're designed to be read like a textbook or guide.

**Best Practices**:
1. **Read sequentially**: Start from the top and work your way down
2. **Take your time**: Don't rush through the explanations
3. **Take notes**: Write summaries in your own words
4. **Ask questions**: If something is unclear, mark it and research further

### Working with Jupyter Notebooks

#### Basic Navigation

- **Scroll**: Use mouse wheel or scrollbar to move through cells
- **Cells**: Each section is a "cell" (either Markdown for text or Code for executable Python)
- **Clicking**: Click on a cell to select it

#### Keyboard Shortcuts (Optional)

You don't need these for reading, but they're helpful:

- `Shift + Enter`: Run current cell and move to next
- `A`: Add cell above
- `B`: Add cell below
- `D + D`: Delete selected cell
- `M`: Convert cell to Markdown
- `Y`: Convert cell to Code

#### Adding Your Own Notes

You can add your own notes directly in the notebooks:

1. Click between two existing cells
2. Press `B` to create a new cell below
3. Press `M` to make it a Markdown cell
4. Type your notes
5. Press `Shift + Enter` to render

Example:
```markdown
## My Notes

Key takeaway: Temperature controls creativity in LLM outputs.

Questions:
- How does this relate to fine-tuning?
- What's the relationship between top-p and top-k?
```

---

## Tips for Effective Learning

### For Visual Learners

- Create diagrams of the concepts (e.g., draw the three transformer types)
- Use color coding in your notes
- Watch supplementary videos on YouTube about Transformers and LLMs

### For Hands-On Learners

- Immediately test concepts in ChatGPT or Claude as you learn them
- Try to break the concepts (e.g., use extreme temperature values and observe results)
- Build a small project applying what you've learned

### For Reading/Writing Learners

- Write summaries after each section
- Create flashcards with key concepts
- Teach the concepts to someone else (or explain to a rubber duck!)

### General Best Practices

1. **Don't Memorize**: Understand the concepts, you can always reference details
2. **Connect to What You Know**: As a Java developer, relate concepts to familiar programming ideas
3. **Practice Active Learning**: 
   - Ask yourself questions as you read
   - Predict what comes next
   - Test your understanding by explaining concepts
4. **Take Breaks**: Take a 5-minute break every 30 minutes to let concepts sink in
5. **Review Regularly**: Briefly review previous notebooks before starting a new one

---

## Next Steps

### After Completing All Three Notebooks

You should be able to:
- ✅ Explain what LLMs are and how they work
- ✅ Write effective prompts using various techniques
- ✅ Understand training processes (pre-training vs fine-tuning)
- ✅ Adjust parameters to control LLM outputs
- ✅ Recognize limitations (hallucinations) and mitigation strategies

### Immediate Next Actions

#### 1. Practice with Real LLMs (1-2 weeks)
- Sign up for ChatGPT, Claude, or similar
- Apply prompting techniques from Notebook 02
- Experiment with temperature settings (if using an API)
- Keep a "prompt journal" documenting what works

#### 2. Explore LLM APIs (Week 3-4)
- **OpenAI API**: Most popular, great documentation
- **Cohere API**: Good free tier for learning
- **Azure OpenAI**: If you're in the Microsoft ecosystem

Start with simple tasks:
```python
import openai

response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": "Explain quantum computing in simple terms"}],
    temperature=0.7
)

print(response.choices[0].message.content)
```

#### 3. Learn Related Topics
- **Embeddings**: How text is converted to numbers
- **Vector Databases**: How to store and search embeddings (Pinecone, Weaviate)
- **RAG (Retrieval-Augmented Generation)**: Solving hallucinations with external knowledge
- **LangChain**: Framework for building LLM applications
- **Prompt Management**: Tools like PromptLayer or Weights & Biases

#### 4. Build a Project

Start with something simple:

**Beginner Projects**:
- Personal knowledge base chatbot using your notes
- Article summarizer
- Email responder with customizable tone
- Code documentation generator

**Intermediate Projects**:
- RAG system with your company's documentation
- Multi-step task planner
- Custom chatbot with specific domain knowledge
- Automated content generation pipeline

---

## Recommended Resources

### Documentation
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers)
- [Anthropic Claude Documentation](https://docs.anthropic.com)

### Courses
- DeepLearning.AI: ChatGPT Prompt Engineering for Developers
- Fast.ai: Practical Deep Learning for Coders
- Coursera: Generative AI with Large Language Models

### Books
- "Build a Large Language Model (From Scratch)" by Sebastian Raschka
- "Designing Machine Learning Systems" by Chip Huyen (for production ML)

### Communities
- Reddit: r/MachineLearning, r/LanguageTechnology
- Discord: Hugging Face, OpenAI Developer Community
- Twitter/X: Follow AI researchers and practitioners

### Papers (Optional Deep Dives)
- "Attention Is All You Need" (2017) - The original Transformer paper
- "Language Models are Few-Shot Learners" (GPT-3 paper)
- "Chain-of-Thought Prompting" papers

---

## Troubleshooting Common Issues

### Issue: "Module not found" error
**Solution**: 
```powershell
# Make sure virtual environment is activated
# Then reinstall requirements
pip install -r requirements.txt
```

### Issue: JupyterLab won't start
**Solution**:
```powershell
# Check if jupyter is installed
jupyter --version

# If not installed or wrong version
pip install --upgrade jupyterlab
```

### Issue: Can't activate virtual environment (Windows)
**Solution**:
```powershell
# Fix execution policy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Then try activating again
.\venv\Scripts\Activate.ps1
```

### Issue: Notebook cells won't render properly
**Solution**:
- Try refreshing the page (F5)
- Try "Trust" in the File menu
- Close and reopen the notebook

---

## Getting Help

If you're stuck or have questions:

1. **Check the documentation**: Review `DOCUMENTATION.md` for detailed explanations
2. **Search online**: Your question has probably been asked before
3. **AI assistants**: Use ChatGPT or Claude to explain confusing concepts
4. **Communities**: Post in relevant forums or Discord servers
5. **GitHub Issues**: Open an issue in this repository for content-specific questions

---

## Progress Tracking

Use this checklist to track your learning:

### Setup
- [ ] Python installed and working
- [ ] Repository cloned
- [ ] Virtual environment created and activated
- [ ] Dependencies installed
- [ ] JupyterLab launches successfully

### Learning
- [ ] Completed Notebook 01: LLM Architectures
- [ ] Completed Notebook 02: Prompt Engineering  
- [ ] Completed Notebook 03: Training and Decoding
- [ ] Practiced prompting with real LLM (ChatGPT/Claude)
- [ ] Experimented with temperature settings
- [ ] Created personal reference notes

### Next Level
- [ ] Set up API access (OpenAI/Cohere/etc.)
- [ ] Built first simple LLM-powered application
- [ ] Learned about RAG
- [ ] Explored vector databases
- [ ] Started learning about fine-tuning

---

## Final Notes

**Remember**: Learning AI/ML is a journey, not a destination. These notebooks provide a solid foundation, but the field is constantly evolving. Stay curious, keep experimenting, and don't be afraid to try things!

**You've got this!** 🚀

---

**Questions or feedback?**  
Feel free to open an issue on GitHub or reach out through the course forums.

**Happy Learning!**

---

*Last Updated: November 2025*  
*Version: 1.0*
