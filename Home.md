# Project Description
Current deterrents include rule-based fraud detection techniques, whereas our goal is to implement an AI-powered fraud-detection service that catches up to 80% of fraud attempts in real time while cutting false positives by 30%, so issuers lose less money and cardholders enjoy seamless, secure spending. ​

This project aims to deliver an advanced machine-learning classifier for credit-card fraud detection, designed for issuers and cardholders frustrated by today’s rule-based systems and high false-alarm rates.
# Team Members
<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center"><img src="https://github.com/htmw/F2025-Team1/blob/main/Team-members/Arth.jpeg" width="250"><br />Arth Patel(<a href="mailto:ap27525n@pace.edu">ap27525n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/F2025-Team1/blob/main/Team-members/Tyler.jpeg" width="250"><br />Tyler Helmrich(<a href="mailto:th44707n@pace.edu">th44707n@pace.edu</a>)</td>
<td align="center" valign="center"><img src="https://github.com/htmw/F2025-Team1/blob/main/Team-members/Jay.jpeg" width="250" height="250" style="object-fit:cover;"><br />Jay Patel(<a href="mailto:jp57820n@pace.edu">jp57820n@pace.edu</a>)</td>
  </tr>
  <tr>
    <td align="center" valign="center"><img src="https://github.com/htmw/F2025-Team1/blob/main/Team-members/Xavier.jpeg" width="250"><br />Xavier Jackson(<a href="mailto:xj47172n@pace.edu">xj47172n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/F2025-Team1/blob/main/Team-members/Zenil.jpeg" width="250"><br />Zenil Moradiya(<a href="mailto:zm70471n@pace.edu">zm70471n@pace.edu</a>)</td>
  </tr>
</table>



# Project Design
Leveraging SMOTE to rebalance data and XGBoost for precision, we’ll identify fraudulent transactions before funds leave the account, reduce false positives on legitimate purchases, and trigger real-time alerts that let cardholders act immediately. Our mission is to replace rigid, hand-tuned rules with a data-driven model that adapts to evolving fraud patterns by minimizing losses, preserving reputations, and restoring trust in digital payments.

# Languages and Tools
**Data Processing and Feature Engineering**
* Pandas / NumPy – Core tabular and numerical routines.
* Dask – Scales Pandas workflows to larger‐than‐memory datasets with minimal code changes.
* Imbalanced-learn – SMOTE, ADASYN, and other resampling techniques built atop scikit-learn APIs.

# Credit Card Fraud Detection Final Artifacts
## Final MVP Demo
[Watch MVP Demo Video](https://youtu.be/__06dAWEmfc?t=2379)<br>
[Download MVP Demo Video](https://github.com/htmw/F2025-Team1/blob/main/Sprint%203/Sprint-3%20Presentation.mp4)
## Application Manuals
### User Manual
[View User Manual as PDF](https://github.com/htmw/F2025-Team1/blob/main/User_Manual_Final.pdf)<br>
[Download User Manual as Word Document](https://github.com/htmw/F2025-Team1/blob/main/User_Manual_Final.docx)
### Deployment Manual
[View Deployment Manual as PDF](https://github.com/htmw/F2025-Team1/blob/main/Deployment_Manual.pdf)<br>
[Download Deployment Manual as Word Document](https://github.com/htmw/F2025-Team1/blob/main/Deployment_Manual.docx)
### API Documentation
[View API Documentation as PDF](https://github.com/htmw/F2025-Team1/blob/main/Credit%20Card%20Fraud%20Detection%20API.pdf)<br>
[Download API Documentation as Word Document](https://github.com/htmw/F2025-Team1/blob/main/Credit%20Card%20Fraud%20Detection%20API.docx)
### Credit Card Fraud Detection Technical Paper
[Technical Paper PDF](https://github.com/htmw/F2025-Team1/blob/main/Technical_Paper.pdf)<br>
[Technical Paper Docx](https://github.com/htmw/F2025-Team1/blob/main/Technical_Paper.docx)


**Model Development and Experimentation**
* Scikit-learn – Standardized pipeline, preprocessing, and model‐selection tools.
* XGBoost / LightGBM / CatBoost – Gradient boosting implementations with GPU support for speed and advanced
* ass‐imbalance handling.
* Optuna / Hyperopt – Efficient hyperparameter optimization via Bayesian search or Tree-structured Parzen Estimator.
* MLflow – Track experiments, log parameters/metrics, and register model versions in one place.

**Visualization and End-User Interface**
* Plotly / Dash – Interactive EDA dashboards you can hook up to live model inference.
* Streamlit – Superfast prototyping of apps—forms for inputting mock transactions, real‐time results.
* Tableau / Power BI – Drag-and-drop business dashboards for non-technical stakeholders, integrating CSV or database
* outputs.

**Deployment**
* FastAPI – High-performance REST endpoints for batch or real-time scoring.
* Docker – Containerizes entire pipeline (preprocessing → model → API) for consistency.
* Kubernetes – Autoscale inference pods behind a load balancer; keeps service resilient.
* Terraform – Infrastructure-as-code to spin up cloud resources reproducibly (EKS/GKE/AKS, databases, VPCs).
**Collaboration**
* GitHub – Version control for code, issue tracking, and CI/CD integration with Actions or Runners.
* Teams - Microsoft


**Data Storage & Logging**
* MongoDB

# CS691 - Fall 2025 Deliverables
## Sprint Burndown Charts and Completed Tasks
[Sprint 1 Burndown Chart](https://github.com/htmw/F2025-Team1/blob/main/Sprint%201/Sprint%201%20Burndown%20Chart.pdf)<br>
[Sprint 2 Burndown Chart](https://github.com/htmw/F2025-Team1/blob/main/Sprint%202/Sprint%202%20Burndown%20Chart.pdf)<br>
[Sprint 2 Completed Tasks](https://github.com/htmw/F2025-Team1/blob/main/Sprint%202/Sprint%202%20Stories%20Completed%20And%20Not%20Completed.pdf)<br>
[Sprint 3 Burndown Chart](https://github.com/htmw/F2025-Team1/blob/main/Sprint%203/Burn-down%20chart%20.pdf)<br>
[Sprint 3 Completed Tasks](https://github.com/htmw/F2025-Team1/blob/main/Sprint%203/Stories%20completed%20and%20not%20completed.pdf)
## Sprint Planning
[Sprint 1 Planning](https://youtu.be/Dq0Lg4XZ7Ls)<br>
[Sprint 2 Planning](INSERT LINK)<br>
[Sprint 3 Planning](INSERT LINK)
## Presentations
### Sprint 0
**Presentation Video links**<br>
[Sprint 0 Presentation Youtube](https://youtu.be/Yiym0L4xQzI)<br>
[Sprint 0 Presentation Github](https://github.com/htmw/F2025-Team1/blob/main/Sprint%200/Capstone%20-%20Sprint%200%20Presentation.mp4)<br>
**Presentation PDF and Powerpoint Slides**<br>
[Sprint 0 Presentation PDF](https://github.com/htmw/F2025-Team1/blob/main/Sprint%200/Capstone%20-%20Sprint%200%20Presentation.pdf)<br>
[Sprint 0 Presentation Slides](https://github.com/htmw/F2025-Team1/blob/main/Sprint%200/Capstone%20-%20Sprint%200%20Presentation.pptx)
### Sprint 1
**Presentation Video links**<br>
[Sprint 1 Presentation Youtube](https://youtu.be/VTdGnJB851c)<br>
[Sprint 1 Presentation Google Drive](https://drive.google.com/file/d/1nAhRFdFaeZ_ed_pLAPvTtjtPmfu9FCFA/view?usp=sharing)<br>
**Presentation PDF and Powerpoint Slides**<br>
[Sprint 1 Presentation PDF](https://github.com/htmw/F2025-Team1/blob/main/Sprint%201/Capstone%20Presentation%20-%20Sprint%201.pdf)<br>
[Sprint 1 Presentation Slides](https://github.com/htmw/F2025-Team1/blob/main/Sprint%201/Capstone%20Presentation%20-%20Sprint%201.pptx)<br>
[Sprint 1 Source Code](https://github.com/htmw/F2025-Team1/tree/main/Code)
### Sprint 2
**Presentation Video links**<br>
[Sprint 2 Presentation Youtube](https://youtu.be/4jPqQLq2jRU)<br>
[Sprint 2 Presentation Github Link](https://github.com/htmw/F2025-Team1/blob/main/Sprint%202/CS691%20Fall%202025%20Team%201%20Sprint%202%20Presentation.mp4)<br>
**Presentation PDF and Powerpoint Slides**<br>
[Sprint 2 Presentation PDF](https://github.com/htmw/F2025-Team1/blob/main/Sprint%202/Capstone%20Presentation%20-%20Sprint%202.pdf)<br>
[Sprint 2 Presentation Slides](https://github.com/htmw/F2025-Team1/blob/main/Sprint%202/Capstone%20Presentation%20-%20Sprint%202.pptx)<br>
[Sprint 2 Demo](https://www.youtube.com/watch?v=4jPqQLq2jRU&t=1835s)<br>
[Sprint 2 Source Code](https://github.com/htmw/F2025-Team1/tree/main/Code)
### Sprint 3
**Presentation Video links**<br>
[Sprint 3 Presentation Youtube](https://youtu.be/__06dAWEmfc)<br>
[Sprint 3 Presentation Github Link](https://github.com/htmw/F2025-Team1/blob/main/Sprint%203/Sprint-3%20Presentation.mp4)<br>
**Presentation PDF and Powerpoint Slides**<br>
[Sprint 3 Presentation PDF](https://github.com/htmw/F2025-Team1/blob/main/Sprint%203/Sprint-3-PPT.pdf)<br>
[Sprint 3 Presentation Slides](https://github.com/htmw/F2025-Team1/blob/main/Sprint%203/Sprint-3-PPT.pptx)<br>
[Sprint 3 Demo](https://youtu.be/__06dAWEmfc?t=2379)<br>
[Sprint 3 Source Code](https://github.com/htmw/F2025-Team1/tree/main/Code)
## Retrospectives
[Sprint 0 Retrospective Youtube](https://youtu.be/IjYxOALJgv8)<br>
[Sprint 0 Retrospective Github](https://github.com/htmw/F2025-Team1/blob/main/Sprint%200/Capstone%20-%20Sprint%200%20Retrospective.mp4)<br>
[Sprint 1 Retrospective Youtube](https://youtu.be/6nGZGZOvJqs)<br>
[Sprint 1 Retrospective Google Drive](https://drive.google.com/file/d/1GfuKCkWnWYamlOXaSLlPM1b_XOSIblmf/view?usp=sharing)<br>
[Sprint 2 Retrospective Youtube](https://www.youtube.com/watch?v=Yizxb-Xj3eM)<br>
[Sprint 2 Retrospective Github Link](https://github.com/htmw/F2025-Team1/blob/main/Sprint%202/CS%20691_%20Fall%202025%20Team%201%20Sprint%202%20Retrospective.mp4)<br>
[Sprint 3 Retrospective Youtube](https://youtu.be/JHORY5hOy9o)<br>
[Sprint 3 Retrospective Github Link](https://github.com/htmw/F2025-Team1/blob/main/Sprint%203/Sprint-3%20Retrospective.mp4)
## Team Working Agreement
[Team Working Agreement PDF](https://github.com/htmw/F2025-Team1/blob/main/IT%20Architects%20Team%20Working%20Agreement.pdf) | [Team Working Agreement Docx](https://github.com/htmw/F2025-Team1/blob/main/IT%20Architects%20Team%20Working%20Agreement.docx)
## Architecture Diagram
[Conceptual Diagram](https://github.com/htmw/F2025-Team1/blob/main/Architecture%20Diagrams/691%20Concept%20Diagram.pdf) | [Sequence Diagram](https://github.com/htmw/F2025-Team1/blob/main/Architecture%20Diagrams/691%20Sequence%20Diagram.pdf) | [Class Diagram](https://github.com/htmw/F2025-Team1/blob/main/Architecture%20Diagrams/691%20Class%20Diagram.pdf)
# Additional Project Artifacts
## User Personas
[User Persona 1 Sarah Miller](https://github.com/htmw/F2025-Team1/blob/main/Additional%20Artifacts/User%20Persona%201%20Sarah%20Miller.pdf)<br>
[User Persona 2 Alex Chen](https://github.com/htmw/F2025-Team1/blob/main/Additional%20Artifacts/User%20Persona%202%20Alex%20Chen.pdf)<br>
[User Persona 3 Marcus Johnson](https://github.com/htmw/F2025-Team1/blob/main/Additional%20Artifacts/User%20Persona%203%20Marcus%20Johnson.pdf)
## User Stories
[User Stories Excel Format](https://github.com/htmw/F2025-Team1/blob/main/Additional%20Artifacts/User%20Stories.xlsx)<br>
[User Stories PDF Format](https://github.com/htmw/F2025-Team1/blob/main/Additional%20Artifacts/User%20Stories.pdf)
## Application Test Cases
[Test Cases Excel Format](https://github.com/htmw/F2025-Team1/blob/main/Additional%20Artifacts/Test%20Cases.xlsx)<br>
[Test Cases PDF Format](https://github.com/htmw/F2025-Team1/blob/main/Additional%20Artifacts/Test%20Cases.pdf)