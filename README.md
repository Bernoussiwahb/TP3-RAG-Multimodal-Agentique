# TP3 — RAG multimodal agentique

Projet basé sur les consignes et le notebook du Pr. Mohamed Youssfi. Document : *Attention Is All You Need* (Vaswani et al., 2017), https://arxiv.org/abs/1706.03762.

## Objectifs
Extraction PDF, embeddings CLIP, indexation ChromaDB, recherche multimodale, outil documentaire, agent ReAct avec LangChain/LangGraph et tests.

## Exécution sur Colab
1. Importer `TP3_RAG_Multimodal.ipynb` et activer un GPU si disponible.
2. Exécuter la cellule d'installation et importer le PDF fourni si demandé.
3. Exécuter les cellules dans l'ordre. Le modèle CLIP télécharge ses poids au premier lancement.
4. Pour l'agent, créer une clé OpenAI API (facturation distincte de ChatGPT), la placer dans le secret Colab `OPENAI_API_KEY` et autoriser le notebook à y accéder. Ne jamais la publier. Sans clé, les tests agentiques sont ignorés.
5. Vérifier les appels d'outils, les citations et les images. Enregistrer le notebook avec les résultats réels.

## En local
`python -m pip install -r requirements.txt` dans un environnement virtuel, ouvrir le notebook avec Jupyter/VS Code et ignorer la cellule d'installation Colab.

## Validation
Extraction vérifiée localement sur le PDF fourni. Les dépendances CLIP, ChromaDB et LangChain ne sont pas disponibles dans l'environnement de préparation ; les embeddings, l'indexation réelle et les appels API restent à valider sur Colab. Aucun résultat génératif n'a été simulé.

Ne pas versionner la base ChromaDB, les fichiers d'extraction ni les secrets. Le PDF est fourni pour la reproduction locale ; si nécessaire, utiliser le lien arXiv plutôt que republier le fichier.
