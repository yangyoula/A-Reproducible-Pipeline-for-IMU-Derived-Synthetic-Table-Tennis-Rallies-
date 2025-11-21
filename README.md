# IMU-to-LLM Table Tennis Tactical Analysis Pipeline

This repository contains the full reproducible pipeline used in the manuscript:

**“A Reproducible Pipeline for IMU-Derived Synthetic Table Tennis Rallies and Multi-Model LLM Tactical Analysis”  
Youla Yang, Indiana University Bloomington (2025)**

The pipeline links wearable IMU features with modern large language models (LLMs) to generate tactical descriptions, tactical chains, and match-level reports for table tennis. It also includes reliability evaluation, cross-model similarity metrics, and template/error-mode diagnostics.

---

## 📦 Repository Structure

├── data/
│ ├── TTSWING.csv # Public IMU summary dataset (not included here)
│ ├── events.jsonl # Generated synthetic rally event file
│ ├── anno_session1.csv # Synthetic annotation session 1
│ ├── anno_session2.csv # Synthetic annotation session 2
│ ├── match_meta.csv # Synthetic match-level metadata
│ ├── official_stats.csv # Serve statistics
│ ├── llm_descriptions_all_models.csv
│ ├── llm_sequences_all_models.csv
│ └── llm_reports_all_models.csv
│
├── notebooks/
│ └── imu_llm_pipeline.ipynb # Full pipeline notebook (your Untitled28 file)
│
├── src/
│ ├── rally_constructor.py # IMU → pseudo-rally generator
│ ├── heuristic_labels.py # IMU magnitude → stroke type / spin / phase
│ ├── annotations.py # Synthetic coder sessions + reliability
│ ├── llm_client.py # OpenRouter API wrapper (no API key included)
│ ├── llm_tasks.py # Prompts: descriptions, chains, match reports
│ ├── similarity.py # TF–IDF cosine similarity + self-consistency
│ ├── template_analysis.py # Duplicate/error-output detection
│ └── figures.py # Figure generation utilities (matplotlib)
│
├── figures/
│ ├── imu_raw_example.pdf # Real IMU window example (Appendix A)
│ ├── figure5_label_degeneracy.jpg
│ └── other figures...
│
├── README.md
└── requirements.txt

markdown
Copy code

---

## 🏓 1. Overview

This project demonstrates:

- Construction of **synthetic multi-stroke table tennis rallies** from IMU feature summaries.
- Use of **six LLMs** via OpenRouter:
  - GPT-4.1-mini  
  - GPT-4o  
  - Gemini 2.0 Pro  
  - Mistral Large  
  - LLaMA-3.1-70B-Instruct  
  - Qwen-2.5-72B-Instruct  
- Generation of:
  - Rally-level tactical descriptions  
  - Tactical chains  
  - Match-level tactical summaries  
- Reliability evaluation:
  - Cohen’s κ  
  - ICC(2,1)  
- Cross-model and within-model **text similarity**  
- Template detection for **API error modes**

This is a **methodological reproducibility pipeline** rather than a claim of real-world tactical accuracy.

---

## 🔧 2. Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

pip install -r requirements.txt
Optional: Set your OpenRouter key:

bash
Copy code
export OPENROUTER_API_KEY="your_key_here"
🚀 3. Running the Full Pipeline
The easiest way is to open the notebook:

bash
Copy code
jupyter notebook notebooks/imu_llm_pipeline.ipynb
Or run the Python scripts:

Step 1 – Build synthetic rallies
bash
Copy code
python src/rally_constructor.py
Step 2 – Generate synthetic annotation sessions
bash
Copy code
python src/annotations.py
Step 3 – Query LLMs
bash
Copy code
python src/llm_tasks.py
Step 4 – Evaluate similarity
bash
Copy code
python src/similarity.py
Step 5 – Detect template / error outputs
bash
Copy code
python src/template_analysis.py
📊 4. Key Outputs
All major artifacts produced by the pipeline are stored in data/:

events.jsonl — structured rally event file

anno_session1.csv, anno_session2.csv — two coder sessions

llm_descriptions_all_models.csv

llm_sequences_all_models.csv

llm_reports_all_models.csv

Figures (degenerate label distributions, IMU raw example) are saved in figures/.

🧪 5. Reproducibility
This repository supports full reproduction of:

IMU → synthetic rally generation

Annotation reliability analysis (κ, ICC)

Multi-model LLM tactical outputs

Cross-model text similarity

Template/error mode detection

All numeric results and plots in the manuscript can be regenerated.

📄 6. Citation
If you use this code in research, please cite:

css
Copy code
Yang, Y. (2025).
A Reproducible Pipeline for IMU-Derived Synthetic Table Tennis Rallies 
and Multi-Model LLM Tactical Analysis. Sports Engineering.
(preprint / DOI to be added)

📬 7. Contact
Youla Yang
Luddy School of Informatics, Computing, and Engineering
Indiana University Bloomington
Email: yangyoul@iu.edu

🔒 8. Notes
No API keys are included in this repository.

TTSWING raw CSV cannot be redistributed due to licensing; users should download it independently.

All synthetic datasets produced by this pipeline are algorithmically reproducible.
