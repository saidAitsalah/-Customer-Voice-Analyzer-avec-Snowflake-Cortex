# 🗣️ Customer Voice Analyzer avec Snowflake Cortex

## 📋 Vue d'ensemble

Ce projet est une implémentation d'un pipeline de données **ELT (Extract, Load, Transform)** piloté par l'IA. Il vise à résoudre un problème courant dans l'analyse de sentiment traditionnelle : l'incapacité à détecter le sarcasme et les nuances contextuelles.

En utilisant **Snowflake Cortex** et le modèle **Llama 3 (70b)**, ce système ingère des avis clients bruts, détecte le véritable sentiment (y compris le sarcasme) et génère des résumés structurés exploitables par les équipes produit.

## 🚀 Fonctionnalités Clés

* **IA "Serverless" intégrée :** Utilisation de fonctions SQL natives (`SNOWFLAKE.CORTEX.COMPLETE`) pour appeler des LLMs sans gérer d'infrastructure externe.
* **Détection de Sarcasme :** Le modèle analyse le contexte (ex: "Oh great, another delay") là où les approches par mots-clés échouent.
* **Sortie JSON Structurée :** Utilisation de *Prompt Engineering* pour forcer le LLM à produire un format JSON strict, facilitant le parsing SQL.
* **Visualisation Temps Réel :** Dashboard interactif via **Streamlit in Snowflake**.

## 🛠️ Stack Technique

* **Plateforme de Données :** Snowflake
* **Moteur IA :** Snowflake Cortex (Modèle : `llama3-70b`)
* **Langages :** SQL, Python
* **Visualisation :** Streamlit

## 📂 Structure du Projet

```text
/
├── README.md               # Documentation du projet
├── project_notebook.ipynb  # Notebook Jupyter contenant tous les scripts (SQL & Python)
└── src/
    ├── setup.sql           # Création de la DB et ingestion des données
    ├── analysis.sql        # Logique d'inférence Cortex et Parsing JSON
    └── app.py              # Code de l'application Streamlit