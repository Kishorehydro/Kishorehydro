<p align="center">
  <img src="assets/water-stripes.svg" width="100%" alt="Namaskar, I'm Nabakishor Garai. Banner of water-storage stripes for the Godavari basin, 1948–2024"/>
</p>
<p align="center"><sub><i>Each stripe is one year of land water storage in India's Godavari basin, 1948–2024: brown is drier than average, teal is wetter. The values come from my own ML reconstruction (<a href="https://github.com/Kishorehydro/grace-tws-ml">grace-tws-ml</a>).</i></sub></p>

<h3 align="center">🙏 I turn satellite and climate data into models that explain where water goes.</h3>
<p align="center"><b>Satellite hydrology · GRACE water storage · Scientific machine learning</b></p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&pause=1200&color=1F8A70&center=true&vCenter=true&width=640&lines=GRACE+water+storage+reconstruction;LSTMs+and+Transformers+for+spatio-temporal+data;Drought+and+flood+risk+analytics;Open+to+data+scientist+and+ML+roles" alt="Focus areas"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nabakishor-g-02ba17208/"><img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white&style=for-the-badge" alt="LinkedIn"/></a>
  <a href="https://scholar.google.com/citations?user=7AC0MNgAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?logo=googlescholar&logoColor=white&style=for-the-badge" alt="Google Scholar"/></a>
  <a href="mailto:nabakishorofficial@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?logo=gmail&logoColor=white&style=for-the-badge" alt="Gmail"/></a>
  <a href="https://doi.org/10.1007/s00190-026-02098-x"><img src="https://img.shields.io/badge/Journal_of_Geodesy-2026-1F8A70?style=for-the-badge&logo=bookstack&logoColor=white" alt="Journal of Geodesy 2026"/></a>
</p>

## 🌊 About me
PhD researcher in Civil Engineering (Hydraulics) at **IIT Roorkee**, from West Bengal. Satellites like GRACE weigh the water stored on land from space; I build machine learning models that fill the gaps in that record, extend it back in time and explain what drives it.

- 🛰️ Co-developed an ensemble ML reconstruction of global water storage for 1980–2024 ([Journal of Geodesy, 2026](https://doi.org/10.1007/s00190-026-02098-x))
- 🧠 LSTM and Transformer models for gridded time series, explained with SHAP
- 🔬 Currently building **GRACEFormer**, a Transformer for reconstructing GRACE water storage (manuscript in preparation)
- 📊 Copulas, extreme-value analysis and trend tests for drought and flood risk
- 💼 Open to **postdoctoral and research collaborations**, and to **data scientist, ML engineer and research scientist** roles in Earth observation, climate and risk analytics

**Research interests:** terrestrial water storage reconstruction from GRACE/GRACE-FO · multi-source satellite data fusion · climatic versus human drivers of water storage change · ML for geospatial time series · drought, groundwater depletion and hydroclimatic extremes

## 🔁 How I reconstruct water storage
```mermaid
flowchart LR
    A["🛰️ GRACE/GRACE-FO mascons<br/>+ GLDAS · ERA5 drivers"] --> B["🧹 Harmonise<br/>0.5° monthly grid · gap audit"]
    B --> C["🧠 Train on a time split<br/>ridge · RF · LSTM · Transformer"]
    C --> D["🔍 Evaluate<br/>held-out GRACE-FO years · per-cell NSE · 10 seeds"]
    D --> E["📈 Reconstruct and explain<br/>1948–2024 · trends · SHAP · drought"]
```

## 🤝 How I can help your team
| If you work on… | I bring |
|---|---|
| Earth observation analytics | Experience turning raw satellite grids into validated products, including gap filling and multi-dataset comparison |
| Climate and catastrophe risk | Drought indices, copula models of joint extremes, trend detection, and long reconstructions for return-period analysis |
| Time-series ML | Sequence models (LSTM, Transformer) tested against simple baselines on held-out periods, not just training data |
| Research to product | A MATLAB GUI (TWS100) that lets non-programmers run the full analysis for any large basin |

## 💻 Tech stack
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![MATLAB](https://img.shields.io/badge/MATLAB-e86e1c?style=for-the-badge&logo=mathworks&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white)
![xarray](https://img.shields.io/badge/xarray-4A90D9?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=for-the-badge)
![Google Earth Engine](https://img.shields.io/badge/Google_Earth_Engine-4285F4?style=for-the-badge&logo=googleearth&logoColor=white)
![ArcGIS](https://img.shields.io/badge/ArcGIS-2C7AC3?style=for-the-badge&logo=arcgis&logoColor=white)
![Jupyter](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

## 🚀 Featured projects
| Project | What it does | Result |
|---|---|---|
| [grace-tws-ml](https://github.com/Kishorehydro/grace-tws-ml) | Predicts monthly GRACE water storage from GLDAS and ERA5 drivers and reconstructs the Godavari basin for 1948–2024 | Transformer basin NSE **0.72 ± 0.04** over 10 seeds on held-out 2017–2024 (ridge 0.68, LSTM 0.66, RF 0.61); unit-tested with CI |
| GRACEFormer *(ongoing)* | Transformer model for reconstructing GRACE/GRACE-FO water storage anomalies, benchmarked against climatology, linear, RF, ANN and LSTM baselines | Manuscript in preparation; code released on publication |
| [TWS100](https://github.com/Kishorehydro/TWS100) | MATLAB GUI for century-scale reconstruction, comparison with five published datasets, trends and SHAP sensitivity | Runs for any river basin larger than 63,000 km² |

<details>
<summary><b>🌱 Learning in public</b>: industry geospatial ML tools, one project at a time</summary>

| # | Project | Tools | Status |
|---|---|---|---|
| 1 | Exploring GRACE with xarray | xarray, NetCDF | 🟡 in progress |
| 2 | Streamflow LSTMs on Indian catchments | neuralhydrology, SHAP | ⚪ next |
| 3 | Flood mapping from Sentinel-1 radar | Google Earth Engine | ⚪ planned |
| 4 | Fine-tuning a geospatial foundation model (Prithvi) | TerraTorch | ⚪ planned |

</details>

## 📄 Publications
- Anjaneyulu, R., **Garai, N.**, Abhishek, Zhao, W. (2026). Improved grid-based semi-centennial reconstruction and diagnostic assessment of global water storage leveraging ensemble machine learning. *Journal of Geodesy*. [doi:10.1007/s00190-026-02098-x](https://doi.org/10.1007/s00190-026-02098-x)
- **Garai, N.**, Abhishek, Anjaneyulu, R. Robust depletion and recovery of global groundwater: pathways for effective policymaking. *Earth's Future* (in revision).
- **Garai, N.**, Abhishek, Chander, S. TWS100: An Open-Source GUI for Multi-decadal Terrestrial Water Storage Anomaly Reconstruction and Groundwater Assessment. *Journal of Hydrology: Regional Studies* (in revision).

## 📊 Activity
<p>
  <img height="160" src="https://streak-stats.demolab.com/?user=Kishorehydro&theme=transparent&ring=1F8A70&fire=E0A23B&currStreakNum=1F8A70&sideLabels=1F8A70&currStreakLabel=1F8A70&hide_border=true" alt="GitHub streak"/>
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kishorehydro&layout=compact&size_weight=0.5&count_weight=0.5&theme=transparent&title_color=1F8A70&hide_border=true" alt="Top languages"/>
</p>
