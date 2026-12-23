# 👋 Bijay Shakya - AI Researcher

I am an applied AI researcher and software engineer with a Ph.D. in Computer Science from Dakota State University. My research work focuses on computer vision, efficient object detection, remote
sensing, and privacy-aware federated learning. Before my doctoral research, I spent seven years building C# and .NET applications. Project
experience spans workers’ compensation and healthcare, construction operations, retail delivery, e-Governance, and e-learning.

> [!IMPORTANT]
> **Currently looking for AI/ML Researcher and Software Engineer roles.**
>
> Have a role in mind? Connect with me in the following links:

## 🤝 Connect & Explore
<p>
  <a href="https://portfolio-bijay-sand.vercel.app/" title="Portfolio"><img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f4bc.svg" alt="Portfolio" width="30" height="30"></a>
  &nbsp;
  <a href="https://scholar.google.com/citations?user=E7IP6hcAAAAJ&amp;hl=en" title="Google Scholar"><img src="https://scholar.google.com/favicon.ico" alt="Google Scholar" width="30" height="30"></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/bijshakya77/" title="LinkedIn"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/linkedin/linkedin-original.svg" alt="LinkedIn" width="30" height="30"></a>
</p>

## 🗂️ Explore my projects

<details open>
<summary><strong>🛰️ Computer Vision </strong></summary>

**AMSHiNet** uses a first pass over an aerial image to choose a grid, then uses the number of detections in each crop to decide where a finer pass is worth the compute. The notebook walks through inference and evaluation. [Explore the notebook and pipeline](https://github.com/bshakya77/adaptive-slicing)

**Small-object detection at the edge.** I benchmarked eight lightweight YOLO models on VisDrone, DOTA, and xView to measure how much detection accuracy each model delivers for its inference time. The repository includes accuracy–latency plots and results from an NVIDIA A100 and a Jetson Orin Nano. [Benchmarks](https://github.com/bshakya77/Lightweight-YOLO-Series-Benchmarks) · [IEEE Access paper](https://doi.org/10.1109/ACCESS.2025.3648968)

**From Pixels to Semantics.** My collaborators and I combined super-resolution, object detection, and vision-language models to assess building damage from pre- and post-disaster satellite images. [Team repository](https://github.com/Mamunahmed33/From-Pixels-to-Semantic) · [CVPR Workshops paper](https://openaccess.thecvf.com/content/CVPR2026W/AI4RWC/html/Shakya_From_Pixels_to_Semantics_A_Multi-Stage_AI_Framework_for_Structural_CVPRW_2026_paper.html)

</details>

<details>
<summary><strong>🌱 Federated learning · Hyperspectral crop anomaly detection</strong></summary>

How reliably can a model detect unusual crop spectra when each site trains on its own images? I built a PyTorch and Flower simulation around a 3D residual autoencoder to study that question. The experiments compare federated averaging with robust aggregation and track how unreliable client updates affect both reconstruction quality and anomaly detection. [Explore the experiments and results](https://github.com/bshakya77/HSI-Federated-Learning)

</details>

<details>
<summary><strong>🔎 AI applications · Paper search and tool-using agents</strong></summary>

**Research Paper Recommender** is a Streamlit app for finding and questioning papers from Hugging Face Daily Papers. It indexes PDFs with FAISS and combines keyword and semantic search so readers can find relevant passages and ask follow-up questions. [Browse the application](https://github.com/bshakya77/research-paper-recommender)

**Agentic AI Pipeline** collects my hands-on examples of tool calling, document retrieval, and evaluation with LangChain and LangGraph. The notebooks cover practical questions such as how to give an agent memory and how to evaluate its answers. [Browse the notebooks](https://github.com/bshakya77/Agentic-AI-Pipeline)

</details>

## 🛠️ Tools I use

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/bshakya77/adaptive-slicing) [![PyTorch](https://img.shields.io/badge/PyTorch-B83620?logo=pytorch&logoColor=white)](https://github.com/bshakya77/HSI-Federated-Learning) [![TensorRT](https://img.shields.io/badge/TensorRT-387300?logo=nvidia&logoColor=white)](https://github.com/bshakya77/Lightweight-YOLO-Series-Benchmarks) [![LangGraph](https://img.shields.io/badge/LangGraph-215747?logo=langgraph&logoColor=white)](https://github.com/bshakya77/Agentic-AI-Pipeline) [![Streamlit](https://img.shields.io/badge/Streamlit-BC3440?logo=streamlit&logoColor=white)](https://github.com/bshakya77/research-paper-recommender)

## 👨‍💻 Technical skills

Select a badge to open a project or the tool’s documentation.

| Area | Toolkit |
| --- | --- |
| **🛰️ Computer vision** | [![Python](https://img.shields.io/badge/Python-166A9B?style=flat-square&logo=python&logoColor=white)](https://github.com/bshakya77/adaptive-slicing) [![PyTorch](https://img.shields.io/badge/PyTorch-166A9B?style=flat-square&logo=pytorch&logoColor=white)](https://github.com/bshakya77/HSI-Federated-Learning) [![OpenCV](https://img.shields.io/badge/OpenCV-166A9B?style=flat-square&logo=opencv&logoColor=white)](https://docs.opencv.org/) ![Ultralytics YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-166A9B?style=flat-square&logo=ultralytics&logoColor=white)
| **⚡ Edge inference** | [![ONNX](https://img.shields.io/badge/ONNX-47711A?style=flat-square&logo=onnx&logoColor=white)](https://onnx.ai/) [![TensorRT](https://img.shields.io/badge/TensorRT-47711A?style=flat-square&logo=nvidia&logoColor=white)](https://github.com/bshakya77/Lightweight-YOLO-Series-Benchmarks) [![Jetson Orin Nano](https://img.shields.io/badge/Jetson%20Orin%20Nano-47711A?style=flat-square&logo=nvidia&logoColor=white)](https://github.com/bshakya77/Lightweight-YOLO-Series-Benchmarks) | [YOLO benchmarks](https://github.com/bshakya77/Lightweight-YOLO-Series-Benchmarks) |
| **🌱 Federated learning & experiments** | [![Flower](https://img.shields.io/badge/Flower-087569?style=flat-square)](https://github.com/bshakya77/HSI-Federated-Learning) [![NumPy](https://img.shields.io/badge/NumPy-087569?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/doc/) [![scikit-learn](https://img.shields.io/badge/scikit--learn-087569?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/stable/) [![JupyterLab](https://img.shields.io/badge/JupyterLab-087569?style=flat-square&logo=jupyter&logoColor=white)](https://jupyterlab.readthedocs.io/) | 
| **🔎 Retrieval & language models** | [![LangChain](https://img.shields.io/badge/LangChain-753E9C?style=flat-square&logo=langchain&logoColor=white)](https://github.com/bshakya77/research-paper-recommender) [![LangGraph](https://img.shields.io/badge/LangGraph-753E9C?style=flat-square&logo=langgraph&logoColor=white)](https://github.com/bshakya77/Agentic-AI-Pipeline) [![FAISS](https://img.shields.io/badge/FAISS-753E9C?style=flat-square)](https://github.com/bshakya77/research-paper-recommender) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-753E9C?style=flat-square&logo=huggingface&logoColor=white)
| **💻 Software engineering** | [![C#](https://img.shields.io/badge/C%23-A43C50?style=flat-square&logo=dotnet&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/) [![.NET](https://img.shields.io/badge/.NET-A43C50?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/) [![Blazor](https://img.shields.io/badge/Blazor-A43C50?style=flat-square&logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor) [![Angular](https://img.shields.io/badge/Angular-A43C50?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/) [![SQL Server](https://img.shields.io/badge/SQL%20Server-A43C50?style=flat-square)](https://learn.microsoft.com/sql/sql-server/) [![REST APIs](https://img.shields.io/badge/REST%20APIs-A43C50?style=flat-square)](https://learn.microsoft.com/azure/architecture/best-practices/api-design) 
| **☁️ Cloud & deployment** | [![Docker](https://img.shields.io/badge/Docker-925010?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/) [![Linux](https://img.shields.io/badge/Linux-925010?style=flat-square&logo=linux&logoColor=white)](https://www.kernel.org/) [![AWS](https://img.shields.io/badge/AWS-925010?style=flat-square)](https://docs.aws.amazon.com/) [![Azure CI/CD](https://img.shields.io/badge/Azure%20CI%2FCD-925010?style=flat-square)](https://learn.microsoft.com/azure/devops/pipelines/) | [Portfolio](https://portfolio-bijay-sand.vercel.app/) |


## 📊 My GitHub Stats

<a href="http://www.github.com/bshakya77"><img src="https://github-readme-stats.vercel.app/api?username=bshakya77&show_icons=true&hide=stars,issues,&count_private=true&title_color=ffffff&text_color=ffffff&icon_color=22c55e&bg_color=14532d&hide_border=true&show_icons=true" alt="bshakya77's GitHub stats" /></a>

<a href="https://github.com/bshakya77" align="left"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=bshakya77&langs_count=10&title_color=ffffff&text_color=ffffff&icon_color=22c55e&bg_color=14532d&hide_border=true&locale=en&custom_title=Top%20%Languages" alt="Top Languages" /></a>
