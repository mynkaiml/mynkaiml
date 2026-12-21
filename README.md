<div align="center">
Hi 👋, I'm Manvendra Singh Chouhan
AI Engineer in Progress | Deep Learning | NLP & Transformers
I learn AI from first principles by working through the maths, building models and testing what they learn.
<img src="https://komarev.com/ghpvc/?username=mynkaiml&label=Profile%20Views&color=0e75b6&style=flat" alt="Profile views" />
Explore my repositories · Email me
</div>
---
🚀 About Me
I'm a B.Tech AI & ML student. I started by implementing regression and clustering algorithms from scratch. Since then, I've trained CNNs to classify images, built an email spam classifier and written an encoder–decoder Transformer in PyTorch.
Right now, I'm exploring how language models predict the next token. I like starting with a problem small enough to trace by hand. My latest Transformer learns to reverse just three letters.
🎯 Current Focus
PyTorch & Transformers — Building a decoder-only model and tracing how the loss changes during training.
Retrieval-augmented generation (RAG) — Using embeddings and cosine similarity to find passages relevant to a question.
Computer vision — Moving from classifying an image to locating objects inside it.
---
🌟 Featured Repositories
🧠 Encoder–Decoder Transformer in PyTorch
What can the decoder see when it predicts the next letter? I built one encoder block and one decoder block using PyTorch's `nn.MultiheadAttention` to explore that question.
The model trains on all six arrangements of `A`, `B` and `C`. For the input `BCA`, the encoder reads the whole sequence once. The decoder starts with `^` and builds the reversed sequence one letter at a time.
Decoder input	Next letter	Output so far
`^`	`A`	`A`
`^A`	`C`	`AC`
`^AC`	`B`	`ACB`
A causal mask hides future target letters during training. Cross-attention lets the decoder read the encoded input at each step.
Encoder · Decoder · Training and generation
👁️ Computer Vision Projects
I trained a dense network and a CNN on Fashion-MNIST, then experimented with image augmentation on CIFAR-10. These are the test results saved in my notebooks.
Dataset	Model and notebook	Test accuracy
Fashion-MNIST	Dense network	88.42%
Fashion-MNIST	CNN with batch normalization and dropout	91.05%
CIFAR-10	CNN with image augmentation	74.79%
On Fashion-MNIST, the CNN scored 2.63 percentage points higher. The two runs also used different validation splits and training schedules, so the comparison leaves an interesting question open. How much of the difference would remain if I kept those settings the same?
🤖 CodexForge AI
I built a code review app with FastAPI, React and SQLite. Six agents work together to review a repository, suggest tests and refactoring, and compile their findings into a report.
📧 Email Spam Classification
I cleaned email text with NLTK, converted it into TF-IDF features and trained a feedforward neural network to distinguish spam from legitimate email.
📚 Machine Learning Journey
My engineering journal pairs implementations of linear regression, logistic regression and K-means with scikit-learn examples. It also covers feature engineering, preprocessing and ML pipelines.
---
🧩 My Learning Philosophy
Theory → Mathematics → Implementation from scratch → Library implementation → Real data → Visualization → Project → Revision
I try to explain one prediction by hand before I scale up. For my Transformer, that means being able to explain why the decoder sees `^A` when it needs to predict `C`.
🛠️ Tech Stack
Programming Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
AI & Machine Learning
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=black)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-35668F?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-1867A3?style=flat-square)
Web & Backend
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white)
Databases & Tools
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=flat-square&logo=mysql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square)
---
🛣️ Learning Roadmap
Stage	Topics
✅ Applied in projects	Python, data analysis, feature engineering and machine learning pipelines
✅ Applied in projects	Neural networks, CNNs, NLP, encoder–decoder Transformers and multi-agent applications
🚧 Currently exploring	Decoder-only Transformers, next-token prediction and RAG
🧪 Next experiments	Looped Transformers and object detection
🎯 Long-term goals	Model deployment, MLOps and production AI systems
🔭 What I Want to Build Next
A small language model
I want to compare a stack of separate Transformer blocks with a single block reused in a loop. I'll track parameter count, training time and validation loss to see what changes when the model shares weights.
HALL900 · Personal AI Assistant
My first Python assistant could launch apps, search Wikipedia and play videos. For HALL900, I want to start with one useful feature. I want to ask a question about my study notes, get an answer and see the passages that support it.
---
📊 GitHub Stats
<details>
<summary>View my GitHub activity and most-used languages</summary>
<p align="center">
  <img height="155" src="https://github-readme-stats.vercel.app/api?username=mynkaiml&amp;show_icons=true&amp;theme=tokyonight" alt="Manvendra's GitHub stats" />
  <img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mynkaiml&amp;layout=compact&amp;theme=tokyonight" alt="Most-used languages across my repositories" />
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=mynkaiml&amp;theme=tokyonight" alt="GitHub contribution streak" />
</p>
</details>
📫 Connect With Me
I'm looking for AI/ML internships and open-source projects where I can work on language models, computer vision or ML engineering.
📧 singhchouhanmanvendra7@gmail.com · 🐙 @mynkaiml
<div align="center">
⭐ Thanks for visiting my profile!
</div>
