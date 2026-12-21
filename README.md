# Qwen4-35B-A3B abliterated sur Google Colab (v3 vérifié)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HuSL-arRd/qwen4-abliterated-colab/blob/main/Qwen4-35B-abliterated-Colab.ipynb)

Notebook autonome et vérifié pour exécuter **`gfejer/Qwen4-35B-A3B-abliterated-GGUF`** (`Q4_K_M`, 33,60 Gio — 35B MoE + 20,5B PLE N-Gram + 2B MTP, fichier unique) via `llama.cpp` CUDA (`llama-server`), avec :

- **Chat Web intégré Colab** (Llama Chat précompilé, lien `proxyPort` automatique)
- **API compatible OpenAI protégée par clé API** (`/v1/chat/completions`, `/v1/models`)
- **Tunnel Cloudflare HTTPS optionnel** (`trycloudflare.com`) avec auto-vérification de bout en bout pour l'utiliser en remote depuis un harness (Antigravity, Muse Code, n8n…)

## Nouveautés v3 (vérifiées sur `ggml-org/llama.cpp` 1.2.0-dev & HF Hub 2.8)
- **Détection automatique `CUDA_ARCH`** (`sm_80` A100, `sm_89` L4, `sm_90` H100…) + `Ninja` → compilation ciblée `llama-server` rapide (~2–3 min), sans le flag déprécié `-DLLAMA_CURL=OFF`.
- **Téléchargement Xet haute vitesse** (`HF_XET_HIGH_PERFORMANCE=1`, remplace `hf_transfer` déprécié) avec bascule HTTPS automatique et contrôle de taille.
- **Profils VRAM automatiques** :
  - **A100 80 Go** : offload complet GPU, contexte `32768`
  - **A100 40 Go** : PLE en lazy/mmap CPU (`-ot per_layer_token_embd=CPU --load-mode mmap --lazy-mode on`), contexte `32768` (évite les OOM)
  - **L4 24 Go** : PLE en lazy/mmap CPU + cache KV quantifié (`-ctk q8_0 -ctv q8_0`), contexte `16384`
- **Port libre automatique**, arrêt propre d'anciennes instances, cache Google Drive optionnel (`USE_DRIVE_CACHE`), vision optionnelle (`ENABLE_VISION`) et MTP optionnel (`ENABLE_MTP`).
- **Test API mode Thinking** (`temperature=0.7, top_p=0.95, min_p=0.08, max_tokens=2048`) avec contrôle HTTP `401` sans clé, aperçu `reasoning_content`, réponse finale et vitesse en `tok/s`.

## Démarrage rapide
1. Clique sur le badge **Open In Colab** ci-dessus (ou ouvre `Qwen4_35B_A100_Colab_Verifie.ipynb`).
2. Choisis un runtime **GPU A100** (recommandé) ou **L4** : **Exécution → Modifier le type d'exécution**.
3. Lance les cellules 1 → 5 dans l'ordre (la cellule 6 arrête proprement le serveur et le tunnel).

## Dans ton harness
- **Base URL** : `https://<ton-tunnel>.trycloudflare.com/v1` (affichée et vérifiée par l'étape 5)
- **Clé API** : affichée à l'étape 3 (et stockée dans `/content/.llama_api_key`, mode `0600`)
- **Modèle** : `qwen4-35b-abliterated` (alias configurable à l'étape 3)

## Garde-fous
- Le tunnel est public mais `/v1/*` exige la clé API : ne partage ni l'URL ni la clé.
- Arrête et déconnecte le runtime Colab après usage pour ne pas consommer tes unités.
- Modèle *abliterated* (garde-fous réduits) : usage dans le respect de la loi, licence Apache 2.0 du modèle de base.
