# Hi, I'm Pranay Prasad

M.Tech Bioinformatics student at **IIIT Allahabad** (CGPA 9.49) with a B.E. in Biotechnology from RV College of Engineering, Bengaluru. I build machine-learning and retrieval systems for biology, from protein language models and knowledge graphs to the Python backends that serve them.

## Featured projects

| Project | What it is |
|---|---|
| [**peptide-llm**](https://github.com/pranay1825/peptide-llm) | Evidence-grounded peptide function annotation. A GO-supervised fine-tuned ESM-2 encoder retrieves similar Swiss-Prot proteins from a FAISS index (572k × 480), a Protein → GO knowledge graph ranks their GO terms, and an LLM writes an annotation limited to that evidence and its PubMed papers. Reaches **Fmax 0.904 / 0.934 / 0.932** (BP / MF / CC) on held-out proteins, ahead of DIAMOND (0.843 / 0.891 / 0.856). Includes **PeptideScope**, a FastAPI web app with sign-in and streamed answers. |
| [**global-knowledge-graph**](https://github.com/pranay1825/global-knowledge-graph) | Swiss-Prot protein → GO knowledge graph in Neo4j: 575k proteins, 28k GO terms, 3.37M edges, plus the GO hierarchy and 160k supporting PubMed papers. Docker tooling, Cypher loaders and an interactive visualisation. |
| [**rag-doc-qa**](https://github.com/pranay1825/rag-doc-qa) | Document Q&A app: upload PDFs or text and get answers that cite their sources. Built with Streamlit, sentence-transformers and FAISS, and works with Claude, OpenAI or a local Ollama model. |
| [**esm2-randomforest-classification**](https://github.com/pranay1825/esm2-randomforest-classification) | Classifier for β-lactamase inhibitory proteins (BLIPs) using ESM-2 embeddings with Random Forest and PyTorch MLP models, with near-duplicate control and candidate ranking. |
| [**Sequence-preprocessing-automated**](https://github.com/pranay1825/Sequence-preprocessing-automated) | Nextflow DSL2 workflows for metagenomic read preprocessing (fastp, FastQC, MEGAHIT, MetaQUAST), each with a Biocontainers-pinned Docker variant. |

## Skills

- **Machine learning & AI:** PyTorch, scikit-learn, Hugging Face Transformers, ESM-2 fine-tuning, CNNs (DenseNet121, EfficientNet), RAG pipelines, LLMs
- **Bioinformatics & drug discovery:** molecular docking (Schrödinger), MD simulations, MM/GBSA, QSAR, REINVENT 4, MEGAHIT, Prodigal, HMMER, Nextflow
- **Databases:** SQL (MySQL, SQLite), Neo4j / Cypher, FAISS
- **Programming & backend:** Python, FastAPI, REST APIs, Pydantic, Docker, Git, Linux / Bash

## Publications

1. Machine learning-based nutritional profiling of Indian mango varieties using RGB image features. *Discover Applied Sciences* (2026). [doi:10.1007/s42452-026-08844-2](https://doi.org/10.1007/s42452-026-08844-2)
2. Therapeutic Potential of Itolizumab: Mechanisms, Efficacy and Clinical Applications. *Research Journal of Pharmacy and Technology* 19(1):319–324 (2026). [doi:10.52711/0974-360X.2026.00046](https://doi.org/10.52711/0974-360X.2026.00046)
3. Quantum Algorithmic Approaches to Protein Folding: A Comprehensive Study of Diverse Lattice Structures. *IEEE CSITSS 2024*, pp. 1–6. [doi:10.1109/CSITSS64042.2024.10816928](https://doi.org/10.1109/CSITSS64042.2024.10816928)
4. Recent Advances in Biological Nanodevices and Biosensors: Insights into Applications and Technological Innovations. *Malaysian NANO – An International Journal* 4(1):86–101 (2024). [doi:10.22452/mnij.vol4no1.6](https://doi.org/10.22452/mnij.vol4no1.6)
