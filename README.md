-choisir le framwork
Google ADK (Agent Development Kit) en Python
-choisir l'API 
Adzuna (gratuite avec clé API, bonne couverture FR)
-Selectioner interface web souhaité 
GRADIO


GDG_ESIEA_AI_AGENT/
├── agent.py          # LlmAgent ADK + system prompt
├── tools/
│   └── adzuna.py     # outil search_jobs (wrapper Adzuna API)
├── app.py            # interface Gradio
├── config.py         # constantes (nb résultats, pays, etc.)
└── .env              # ADZUNA_APP_ID, ADZUNA_APP_KEY, GOOGLE_API_KEY

Architecture

L'agent est un LlmAgent Google ADK avec un prompt système qui guide la collecte du profil en 5 étapes (poste → localisation → expérience → compétences → type de contrat). Une fois le profil complet, il appelle un outil search_jobs qui interroge Adzuna et retourne les offres formatées dans le chat Gradio.


L'utilisateur ouvre l'UI Gradio → l'agent se présente et pose la première question
L'agent collecte les 5 infos via le dialogue (une question à la fois, guidé par le prompt système)
Une fois le profil complet, l'agent appelle search_jobs(title, location, experience, skills, contract_type)
L'outil adzuna.py construit la requête HTTP vers api.adzuna.com/v1/api/jobs/fr/search et retourne les N meilleures offres (titre, entreprise, lieu, salaire, lien)
L'agent formate les résultats en markdown dans le chat (liste de cards textuelles)
Le modèle LLM sous-jacent sera Gemini 2.0 Flash (via google-genai), rapide et gratuit 