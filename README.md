# WALLY — Local-First Personal AI Assistant

![Visibility](https://img.shields.io/badge/Code_Source-Priv%C3%A9_(Vitrine_Publique)-f59e0b?style=for-the-badge)
![License](https://img.shields.io/badge/License-All_Rights_Reserved-ef4444?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Node.js_%7C_Ollama_%7C_Voice_%7C_Obsidian-0ea5e9?style=for-the-badge)

> **Dépôt Vitrine (Showcase)** : Le code source complet de **Wally** est conservé dans un dépôt privé pour protéger la propriété intellectuelle et les données biométriques/locales. Une démonstration en direct ou un accès temporaire en lecture peut être accordé aux entreprises et recruteurs sur demande.

---

## Présentation

**Wally** est un assistant d'intelligence artificielle personnel **local-first**, conçu pour fonctionner en totale confidentialité sur machine locale avec **Ollama**, tout en offrant une expérience interactive complète : réveil vocal, reconnaissance biométrique du propriétaire, mémoire longue durée connectée à un **Second Cerveau Obsidian**, laboratoire IA et salle de jeux interactive.

---

## Fonctionnalités Clés

- **Moteur IA Local (Ollama)** : Inférence locale sans dépendance obligatoire au cloud, avec gestion de l'historique de conversation et résumés de session automatiques.
- **Réveil Vocal & Écoute Continue** : Activation mains libres par commande vocale Windows/PowerShell intégrée au serveur Node.js.
- **Sécurité & Biométrie Locale** : Profil vocal et reconnaissance faciale du propriétaire stockés strictement en local (aucune donnée biométrique envoyée dans le cloud).
- **Second Cerveau & Graphe de Connaissances** : Synchronisation bidirectionnelle avec un coffre **Obsidian** et visualisation interactive du graphe de connaissances.
- **AI Lab & Salle de Jeux** : Modules interactifs d'expérimentation IA, énigmes, suivi de progression et historique des parties sauvegardé en Markdown.
- **Mascotte Interactive & Mode Présentation** : Interface web complète avec mascotte animée et vues dédiées.

---

## Architecture Technique

```text
[Réveil Vocal / Interface Web (Mascotte, Chat, Graphe, Lab, Jeux)]
                               │
                               ▼
              [Serveur Node.js (HTTP / API locale)]
               ├── Moteur LLM Local (Ollama)
               ├── Module Biométrie Locale (Voix / Visage)
               └── Connecteur Second Cerveau (Obsidian Vault)
```

- **Backend** : Node.js (ESM, serveur HTTP natif, gestion asynchrone fichiers/mémoire)
- **IA Locale** : Ollama (modèles open source exécutés localement)
- **Voix & Automatisation** : Scripts PowerShell / Windows Speech
- **Frontend** : HTML5, CSS3, JavaScript (Graphe de connaissances, AI Lab, Jeux, Mascotte)
- **Stockage Mémoire** : Markdown structuré compatible Obsidian

---

## Propriété Intellectuelle & Accès Recruteurs

Tous droits réservés — © 2026 **INAKOD**.  
Pour une démonstration technique ou un entretien : [Portfolio INAKOD](https://ina-portfolio-nine.vercel.app) · [GitHub INAKOD](https://github.com/INAKOD)
