# Hi, I'm Ujjwol Parajuli

**Machine Learning Analyst | Data Analyst**

Based in Edmonton, Canada. I build practical machine-learning projects, explain what the model is doing, and turn results into clear decisions.

## About

I completed my Machine Learning Analyst Diploma at NorQuest College in December 2026. My work focuses on applied machine learning, computer vision, data analysis, and explainable AI.

Most of my projects follow this shape:

```mermaid
flowchart LR
    A["Real data<br/>images, tables, user input"] --> B["Clean and explore<br/>Python, pandas"]
    B --> C["Build a model<br/>scikit-learn, YOLO"]
    C --> D["Evaluate honestly<br/>precision, recall, mAP"]
    D --> E["Explain the result<br/>SHAP, LIME, failure analysis"]
    E --> F["Share it clearly<br/>notebook, demo, dashboard"]
```

- **Applied ML** — models built for a clear problem, not only for a notebook score
- **Computer vision** — object detection and segmentation with YOLO and Faster R-CNN
- **Explainable AI** — SHAP and LIME, global and local explanations, and trust in real decisions
- **Honest evaluation** — precision, recall, mAP, failure cases, and what I would improve next

## Featured Work

| Project | What it does | Stack |
| --- | --- | --- |
| **[BVGEC Clean Energy Dashboard](https://github.com/Ujjwol719/bvgec-dashboard)** | Streamlit dashboard and ML project for Bow Valley Green Energy Cooperative: monthly solar generation, CO₂ saved vs Alberta's grid, forecasts, XAI, and a RAG chatbot. [Live app](https://bvgec-dashboard-u5muesduaquljpytyhpmmu.streamlit.app/) | Python · Streamlit · scikit-learn · Plotly · RAG |
| **[Go Auto Service Return](https://github.com/Ujjwol719/go-auto-service-return)** | Predicts months until a vehicle returns for its next service for seven Edmonton dealerships. [Live demo](https://go-auto-service-return.vercel.app/) with made-up data; real dataset stays private | Python · scikit-learn · Streamlit · Power BI |
| **LEGO Piece Detection** | Detects and counts LEGO pieces in images, with training, evaluation, failure analysis, and inference from saved weights | Python · YOLO · Faster R-CNN · Jupyter |
| **[BookBazaar](https://github.com/Ujjwol719/bookbazaar)** | Multi-vendor book marketplace where only verified buyers who have received their books can leave reviews | TypeScript |
| **[Alberta In-Demand Occupations Pipeline](https://github.com/Ujjwol719/alberta-in-demand-occupations)** | Data pipeline and dashboard tracking Alberta's in-demand occupations from STEF open data — database analysts in notable shortage, data scientists in mild shortage | Python · SQL · pandas · Streamlit |
| **Machine Learning Pipeline** | End-to-end pipeline project with a team demo and presentation | Python · scikit-learn · pandas |
| **Explainable AI Study** | Compares SHAP and LIME and explains trust in a credit-card fraud detection scenario | SHAP · LIME · XAI |

### BVGEC Clean Energy Dashboard — under the hood

1. **Data** — monthly solar generation for 4 community sites, cleaned with weather and Alberta price data into 160 site-months. Real client data stays private; the public app uses approved or synthetic sample data.
2. **Dashboard** — Streamlit pages for production, affordability, CO₂ saved, forecasts, and plain-language explanations of what drives predictions.
3. **Machine learning** — baseline compared with Ridge, Random Forest, XGBoost, and SARIMA. The tuned Ridge model was 46.8% better than the baseline when real sunlight was known.
4. **Ask the Data** — a RAG chatbot that answers from uploaded data, with all maths done in code and the facts it used shown to the user.
5. **Impact** — the dashboard shows clean energy made and CO₂ saved compared with Alberta's grid, supporting UN SDG 7.

## Stack

| Area | Tools |
| --- | --- |
| **Core** | Python · Machine Learning · Streamlit |
| **ML & Data** | scikit-learn · pandas · NumPy · YOLO / Ultralytics · Plotly |
| **Languages** | Python · SQL · TypeScript |
| **Explainability** | SHAP · LIME |
| **Tools** | Jupyter · Google Colab · Git · GitHub |
| **Learning next** | Power BI · Excel dashboards · model deployment |

## Education

**Machine Learning Analyst Diploma** — NorQuest College, Edmonton  
September 2024 – December 2026

## Currently

- Looking for junior data analyst / machine learning roles in Edmonton
- Building portfolio projects that show clean data work, honest evaluation, and clear communication

## Contact

- GitHub: [Ujjwol719](https://github.com/Ujjwol719)
- LinkedIn: [Ujjwol Parajuli](https://www.linkedin.com/in/ujjwol-parajuli-3b9219317/)
- Email: ujjwolparajuli842@gmail.com
