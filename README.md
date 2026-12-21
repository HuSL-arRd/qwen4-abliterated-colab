# Qwen4-35B-A3B abliterated sur Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HuSL-arRd/qwen4-abliterated-colab/blob/main/Qwen4-35B-abliterated-Colab.ipynb)

Notebook prêt à lancer (v2) : télécharge le GGUF Q4_K_M de `gfejer/Qwen4-35B-A3B-abliterated-GGUF` (~34 Go),
compile `llama.cpp` avec CUDA, lance un serveur compatible OpenAI protégé par clé API,
avec tunnel Cloudflare optionnel pour l'utiliser en remote depuis un harness (Antigravity, Muse Code…).

## Démarrage rapide
1. Clique sur le badge **Open In Colab** ci-dessus : Google Colab s'ouvre directement sur `Qwen4-35B-abliterated-Colab.ipynb`.
2. Choisis un runtime **A100** (**Exécution → Modifier le type d'exécution → GPU A100**).
3. Exécute les cellules dans l'ordre (compilation `llama.cpp`, téléchargement du modèle, lancement du serveur sécurisé par clé API, test, puis tunnel Cloudflare si besoin).

## Dans ton harness
- **Base URL** : `https://<ton-tunnel>.trycloudflare.com/v1` (affichée par la dernière cellule)
- **Clé API** : celle générée et affichée à l'étape 3 du notebook
- **Modèle** : `qwen4-35b-abliterated`

## Garde-fous
- Le tunnel est public mais le serveur exige la clé API : ne partage ni l'URL ni la clé.
- Arrête le runtime Colab après usage pour ne pas brûler tes unités.
- Modèle abliterated (garde-fous réduits) : usage dans le respect de la loi, licence Apache 2.0 du modèle de base.
