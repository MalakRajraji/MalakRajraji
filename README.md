# Bonjour, moi c’est Malak 👋

Étudiante en informatique, je m’intéresse à l’intelligence artificielle, à la data et au développement logiciel. Voici quelques projets réalisés dans le cadre de mes études et de ma pratique.

## Projets

### Assistant documentaire RAG — Questions-réponses sur des PDF

Application Python avec une interface Streamlit qui permet de poser des questions sur le contenu d’un document PDF. Le système retrouve les passages pertinents et s’en sert comme contexte pour générer une réponse avec un modèle de langage local.

**Fonctionnalités**
- Extraction du texte depuis un PDF et découpage en passages avec chevauchement.
- Création d’embeddings et recherche sémantique avec ChromaDB.
- Génération progressive des réponses avec Ollama.
- Interface de questions-réponses réalisée avec Streamlit.

**Technologies**
Python · Streamlit · Sentence Transformers · ChromaDB · Ollama

**Configuration du projet**
Embeddings `BAAI/bge-small-en-v1.5` · Modèle de langage `qwen2.5:1.5b` · Passages de 500 caractères avec 50 caractères de chevauchement · Top-K : 5

**Dépôt :** [rag-document-assistant](https://github.com/MalakRajraji/rag-document-assistant)

### SmartFleet — Suivi d’une flotte de véhicules

Application web de gestion d’un parc automobile et de son historique de maintenance. Elle centralise les informations des véhicules et permet de suivre les interventions et leurs coûts.

**Fonctionnalités**
- Tableau de bord avec compteurs, dépenses totales et alertes.
- Recherche de véhicules et filtre par statut.
- Création, consultation, modification et suppression de véhicules.
- Fiche détaillée avec caractéristiques, kilométrage et mesures saisies.
- Historique des maintenances avec date, description et coût.
- Validations de saisie et confirmation avant suppression.

**Technologies**
C# · ASP.NET Core MVC · Razor · Entity Framework Core · SQLite · Bootstrap

Le statut affiché est calculé par une règle simplifiée à des fins de démonstration ; il ne constitue pas un diagnostic mécanique. Les mesures sont saisies manuellement.

**Dépôt :** à ajouter lorsque le projet sera publié sur GitHub.

## Compétences

- **Langages :** Python, Java, C#, SQL
- **IA et données :** RAG, embeddings, recherche vectorielle
- **Outils et frameworks :** Git, Streamlit, ASP.NET Core, Entity Framework Core, SQLite, Oracle, MongoDB, Cassandra

## Contact

- GitHub : [@MalakRajraji](https://github.com/MalakRajraji)
