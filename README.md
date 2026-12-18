# Donald Chogou

Étudiant en licence d'intelligence artificielle à l'IFRI (Université d'Abomey-Calavi, Bénin).
Je construis des systèmes d'IA pensés pour le contexte local : reconnaissance vocale et traduction du fongbé, audit juridique sur le droit ouest-africain, données béninoises. J'entraîne les modèles puis je les mets en service : API, interface, déploiement cloud.

[Portfolio](https://maximusdonald.github.io/my_portfolio/) · [LinkedIn](https://www.linkedin.com/in/donald-chogou-b44174354) · [donaldchogou@gmail.com](mailto:donaldchogou@gmail.com)

## Projets

| Projet | Ce qu'il fait | Technologies |
|---|---|---|
| [Fongbe Studio](https://fongbe.iaventuriers.site/) | Voix fongbé → texte tonal → français, entièrement sur processeur : deux modèles de transcription fusionnés (0,07626 au défi Zindi Fongbe ASR) et un duo NLLB-600M + M2M100-418M combiné par MBR. 28,07 BLEU sur 2 500 phrases de test, déployé sur AWS · [code](https://github.com/MaximusDonald/hackathon-nlp) | PyTorch, ONNX / CTranslate2 INT8, FastAPI, AWS |
| [ECO-Compliance Engine](https://github.com/MaximusDonald/ece) | Confronte les documents d'une entreprise aux textes OHADA, UEMOA, CEDEAO et au droit béninois, puis rend un rapport sourcé à l'article près | FastAPI, Celery, pgvector, Next.js |
| [DataPrep AI Copilot](https://github.com/MaximusDonald/dataprep-frontend) | Diagnostique un CSV et génère le code Pandas qui corrige chaque problème détecté | FastAPI, Pandas, Gemini, React |
| [Bras robotique joueur d'échecs](https://github.com/IFRI-AI-Classes/Robotic-Arm) | Vision de l'échiquier par homographie, choix du coup avec Stockfish, envoi au bras par UART *(module vision et moteur)* | OpenCV, YOLO, python-chess |
| [Prix des denrées au Bénin](https://github.com/Patrickdoch130207/benin-food-price-forecast) | Prévision à 1–3 mois sur les relevés du PAM 2002–2026, réentraînement mensuel automatique | LightGBM, SARIMA, Streamlit |
| [LearnQuiz](https://github.com/MaximusDonald/LearnQuiz) | Transforme un cours PDF ou Markdown en quiz et en résumé, avec un tuteur IA | React, FastAPI, Gemini |

## Parcours

- **2026** · Fongbe Studio, transcription et traduction vocale fongbé → français, en ligne sur AWS
- **2026** · Stage développeur IA chez Rightcom Distribution : chatbot RAG sur les documents internes, avec gestion des rôles
- **2026** · Hackathon DataTour, 13ᵉ au classement national (détection de fraude Mobile Money, PR-AUC 0,356)
- **2026** · Kaggle Pokémon TCG AI Battle Challenge
- **2026** · Participant au BWAI, Benin Workshop on Artificial Intelligence (IFRI-UAC)
- **2024 – aujourd'hui** · Licence Informatique, option IA, IFRI

## Outils

**Langages** : Python, C, C++, JavaScript, SQL
**IA et données** : PyTorch, Scikit-learn, XGBoost, LightGBM, Pandas, NetworkX, Gemini API, CrewAI
**Applications et cloud** : FastAPI, React, Django, Laravel, PostgreSQL, Docker, AWS (EC2, Amplify, DynamoDB), ONNX et CTranslate2 INT8
