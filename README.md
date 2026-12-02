# Hi, I'm Anshuman Nayan 👋

Data science and ML student from **Jaipur, India** 🇮🇳. I build end-to-end ML projects, from the model to a
deployed app, and contribute to open-source Python libraries.

- 🧠 Built a **neural network from scratch in NumPy** (hand-written backpropagation, Adam, calibration) that
  predicts customer churn *and* how much a retention offer helps
- 📊 Interested in causal inference, explainable ML and LLM tooling
- 🌍 **22 merged pull requests** in open-source projects including kornia, aeon, scikit-hep/uproot5 and FOSSASIA
- 📫 [LinkedIn](https://www.linkedin.com/in/anshuman-nayan-22a588273/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anshuman%20Nayan-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anshuman-nayan-22a588273/)

## ⭐ Featured project: Churn & Retention Optimizer

**[Live demo](https://churn-retention-optimizer.onrender.com)** · **[Code](https://github.com/anshuman83-40/churn-retention-optimizer)** · **[How the model works](https://github.com/anshuman83-40/churn-retention-optimizer/blob/main/docs/OWN_MODEL.md)**

[![ChurnOpt dashboard](https://raw.githubusercontent.com/anshuman83-40/churn-retention-optimizer/main/docs/dashboard-dark.png)](https://churn-retention-optimizer.onrender.com)

Predicts which telecom customers will leave, explains why, and decides **who is actually worth a discount**
using causal uplift modelling.

- **ChurnUpliftNet**, my own model written from scratch in NumPy: one network predicts churn risk and the
  offer's effect. It matches XGBoost on churn (ROC-AUC 0.846 vs 0.847), verified by a gradient-check test
- Uplift targeting earns **2.4x the value** of risk-based targeting at the same budget (simulated experiment)
- FastAPI backend, custom light/dark dashboard, Docker, GitHub Actions CI, 24 tests

## 🚀 More projects

| Project | What it does | Stack |
|---|---|---|
| [exam-prep-ai](https://github.com/anshuman83-40/exam-prep-ai) | RAG over handwritten notes with page citations, AI-graded mock exams, spaced-repetition flashcards, PYQ-based study plans | Python, Gemini, FAISS, OCR |
| [ai-trading-platform](https://github.com/anshuman83-40/ai-trading-platform) | TradePulse: AI trading dashboard for Indian stocks with live NSE prices, technical signals and news sentiment | Python, HTML/JS |
| [focusly-app](https://github.com/anshuman83-40/focusly-app) | Mobile-friendly to-do list and meal tracker with a nutrition calculator and offline Android install | HTML/JS, PWA |

## 🌍 Open-source contributions

22 merged pull requests across 11 projects:

| Project | Merged contribution |
|---|---|
| [kornia](https://github.com/kornia/kornia) | [Keep NaN in `_l2_normalize` instead of zeroing the vector](https://github.com/kornia/kornia/pull/5409) |
| [aeon](https://github.com/aeon-toolkit/aeon) | [Use `check_y` output in continuous anomaly detection metrics](https://github.com/aeon-toolkit/aeon/pull/3887) |
| [scikit-hep/uproot5](https://github.com/scikit-hep/uproot5) | [Accept storage options in create, recreate and update](https://github.com/scikit-hep/uproot5/pull/1743) |
| [openzim/python-scraperlib](https://github.com/openzim/python-scraperlib) | [Rewrite the poster attribute when rewriting HTML](https://github.com/openzim/python-scraperlib/pull/347), [keep consecutive slashes when normalizing URLs](https://github.com/openzim/python-scraperlib/pull/344) |
| [AOSSIE Gitcord](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot) | [Reject invalid GitHub usernames](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot/pull/126), [escape PR titles in the weekly digest](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot/pull/130), [re-check activity after a reminder](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot/pull/153), [match GitHub usernames case-insensitively](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot/pull/189) |
| [FOSSASIA voxbento](https://github.com/fossasia/voxbento) | 4 UI pull requests moving inline styles to classes ([#661](https://github.com/fossasia/voxbento/pull/661), [#662](https://github.com/fossasia/voxbento/pull/662), [#695](https://github.com/fossasia/voxbento/pull/695), [#719](https://github.com/fossasia/voxbento/pull/719)), [validate OAuth client registration input](https://github.com/fossasia/voxbento/pull/735), [reconnect the embed captions socket](https://github.com/fossasia/voxbento/pull/993) |
| [openGym](https://github.com/DuarteSantos8/openGym) | [Closable "no server" connection line](https://github.com/DuarteSantos8/openGym/pull/462) |
| [Sugar Labs Music Blocks](https://github.com/sugarlabs/musicblocks) | [Fix changed-octave badges](https://github.com/sugarlabs/musicblocks/pull/10047), [fix the Key Namer award](https://github.com/sugarlabs/musicblocks/pull/9771), [don't count default action names as renamed chunks](https://github.com/sugarlabs/musicblocks/pull/10578) |
| [relaycast](https://github.com/AgentWorkforce/relaycast) | [Serve `DELETE /v1/nodes/:name` on the self-host engine](https://github.com/AgentWorkforce/relaycast/pull/562) |
| [trim-1](https://github.com/caveman-ai/trim-1) | [End marker lines in CRLF for CRLF input](https://github.com/caveman-ai/trim-1/pull/4) |
| [Keploy](https://github.com/keploy/keploy) | [Put `--rm` before `--name` when `docker run` uses `--name=<value>`](https://github.com/keploy/keploy/pull/5251) |

**In review:** [ceph/ceph-nvmeof](https://github.com/ceph/ceph-nvmeof/pulls?q=is%3Apr+author%3Aanshuman83-40) (2 approved), [DeepChem](https://github.com/deepchem/deepchem/pull/5193), [QuTiP](https://github.com/qutip/qutip-qtrl/pull/68), [SBOL-utilities](https://github.com/SynBioDex/SBOL-utilities/pulls?q=is%3Apr+author%3Aanshuman83-40) and more.

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

## 📊 GitHub stats

![Anshuman's GitHub stats](https://github-readme-stats.vercel.app/api?username=anshuman83-40&show_icons=true&hide_border=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=anshuman83-40&layout=compact&hide_border=true)
