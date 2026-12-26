# RENDU : Assistant LLM sur AWS

**Étudiante :** Hadil Dhaya, 5ème année Data Science & AI (5DS)
**Dépôt :** https://github.com/HadilDhaya/llm-lab
**Région AWS :** us-east-1 · **Instance :** t3.large

## Résumé

| Étape | Résultat |
| --- | --- |
| 1. Repartir de zéro | Compte sans pile `llm-lab` |
| 2. CloudFormation | Service recréé par une seule commande |
| 3. CI/CD | Déploiement automatique, erreur bloquée, retour arrière en 32 s |
| 4. Modèle affiné | Rappel de 40,7 % à 100 % (5 questions) |
| 5. RAG | Rappel de 44,6 % à 77,8 % sans entraînement (5 questions) |

---

## Étape 1 : Repartir de zéro

<!-- GLISSER ICI : 01-etape1-compte-propre -->

La pile `llm-lab` n'existe pas : le déploiement part de zéro. Le dépôt ECR `llm-app` est visible car je l'ai créé juste avant cette vérification. J'ai gardé ma copie du dépôt du cours, créée le 24 novembre et jamais modifiée.

---

## Étape 2 : CloudFormation (Lab 4)

**Objectif :** remplacer l'installation manuelle par un fichier, `infra/stack.yaml`.

**Preuve 1 : les sorties de la pile**

<!-- GLISSER ICI : 05-lab4-describe-stacks -->

**Preuve 2 : l'interface répond**

<!-- GLISSER ICI : 07-lab4-interface-reponse -->

À la question sur l'adresse de l'école, `llama3.2:3b` répond qu'il ne trouve pas d'information. C'est mon point de référence avant le fine-tuning et le RAG.

**Questions de synthèse**

1. **Pourquoi aucun rôle IAM n'est créé ?** Le Learner Lab l'interdit. La pile utilise le profil fourni, `LabInstanceProfile`.
2. **Que cache `NoEcho` ?** Il masque le code d'accès dans la console CloudFormation. Il ne le protège pas sur l'instance, où il est en clair dans `/opt/llm/.env`.
3. **Avantages d'une pile ?** Elle se recrée à l'identique en une commande, elle est versionnée dans Git, et elle se supprime d'un bloc.

---

## Étape 3 : Pipeline CI/CD (Lab 5)

**Objectif :** chaque commit sur `main` est testé, puis déployé.

**Preuve 1 : l'erreur est bloquée**

<!-- GLISSER ICI : 15-lab5-test-rouge-deploy-ignore -->

**Preuve 2 : l'historique des exécutions**

<!-- GLISSER ICI : 18-lab5-historique-actions -->

| Commit | Modification | Résultat |
| --- | --- | --- |
| `a84a75a` | Ajout du pipeline | Vert, déployé |
| `19d0235` | Nouveau titre | Vert, déployé |
| `93f5b41` | Erreur volontaire : limite de 4 000 à 400 000 caractères | `test` rouge, `deploy` ignoré |
| `5b7cca5` | Correction | Vert, déployé |

Pendant l'erreur, le site est resté en version `19d0235`. J'ai ensuite relancé l'exécution de `a84a75a` : l'ancienne version est revenue en 32 secondes, sans modifier le code.

**Questions de synthèse**

1. **CI ou CD ?** Le job `test` est l'intégration continue. Le job `deploy` est le déploiement continu.
2. **Pourquoi pas d'identifiants AWS dans GitHub ?** Ils expirent à chaque session et pourraient fuiter. L'exécuteur est sur l'instance et utilise son rôle.
3. **À quoi sert le contrôle de `/api/health` ?** Sans lui, le pipeline pourrait être vert alors que le conteneur ne démarre pas.

---

## Étape 4 : Modèle affiné (Lab 6)

**Objectif :** remplacer le modèle généraliste par un modèle affiné avec LoRA sur les informations de l'école.

**Preuve 1 : le modèle affiné est en service**

<!-- GLISSER ICI : 24-lab6-entete-eps-assistant -->

**Preuve 2 : les deux rappels**

<!-- GLISSER ICI : 26-lab6-rappels-avant-apres -->

| Modèle | Rappel moyen | Réponses à plus de 80 % | Débit | Durée |
| --- | --- | --- | --- | --- |
| `llama3.2:3b` | 40,7 % | 0/5 | 3,0 tokens/s | 148 s |
| `eps-assistant` | **100 %** | **5/5** | 3,3 tokens/s | 84 s |

**Analyse.** Le gain est net, mais 5 questions ne suffisent pas pour conclure : sur 58 questions, la fiche du cours donne 87 %. Le rappel compte les mots communs avec la référence. Le modèle d'origine atteint donc 40,7 % sans donner une seule réponse correcte.

**Limites observées**

| Question | Réponse du modèle affiné | Verdict |
| --- | --- | --- |
| Y a-t-il un internat ? | Dit ne pas avoir l'information, puis invente une liste de pages du site | Partiellement juste |
| Dates limites des tranches ? | Parle d'un formulaire, au lieu du 31 décembre et du 31 mars | Faux |

**Questions de synthèse**

1. **Pourquoi évaluer sur d'autres formulations ?** Pour vérifier que le modèle a appris l'information, et pas seulement la question mot pour mot.
2. **Pourquoi la même taille et la même vitesse ?** LoRA est fusionné dans les poids existants : le nombre de paramètres et la quantification 4 bits ne changent pas.
3. **Où sont le modèle et son choix ?** Le modèle est dans le volume Docker d'Ollama, sur le disque de l'instance. Le choix est dans `/opt/llm/.env`. Si la pile est recréée, les deux sont perdus et le service revient à `llama3.2:3b`.
4. **Si les frais changent ?** Il faut corriger les données, réentraîner, reconvertir et redéployer. Le RAG évite cela : on modifie un fichier texte.

---

## Étape 5 : Recherche documentaire, RAG (Lab 7)

**Objectif :** donner au modèle les bons passages de `app/connaissances.md` à chaque question.

**Fonctionnement :** `bge-m3` transforme les passages et la question en vecteurs. L'application garde les 3 passages les plus proches, si leur similarité atteint 0,45, et les ajoute au prompt système.

**Preuve 1 : une réponse avec ses sources**

<!-- GLISSER ICI : 32-lab7-reponse-avec-sources -->

**Preuve 2 : les quatre rappels**

<!-- GLISSER ICI : 33-lab7-rappels-llama -->
<!-- GLISSER ICI : 34-lab7-rappels-eps -->

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 44,6 % · 0/5 · 37 s par réponse | **77,8 %** · 2/5 · 26 s par réponse |
| `eps-assistant` | **100 %** · 5/5 · 12 s par réponse | **100 %** · 5/5 · 28 s par réponse |

**Analyse**

- Le RAG apporte 33 points au modèle d'origine, sans entraînement.
- Il reste à 2/5 en partie parce qu'il reformule : une réponse juste avec d'autres mots perd des points.
- Sur ces 5 questions, le RAG n'améliore pas le modèle affiné, déjà à 100 %, et le ralentit : il doit lire les passages.

**Preuve 3 : mise à jour sans réentraînement**

<!-- GLISSER ICI : 36-lab7-tef-apres -->

| | Réponse sur la session TEF Canada | Source |
| --- | --- | --- |
| Avant | Confirme que des sessions existent, sans date | [40] (0,60) |
| Après le commit `7f54463` | 14 novembre 2026, de 8 h à 16 h | [54] Événements |

L'index est passé de 53 à 54 passages, sans toucher au modèle.

**Questions de synthèse**

1. **Fine-tuning ou RAG quand une information change ?** Le fine-tuning demande un nouvel entraînement, le RAG un simple commit. Seul le RAG peut citer ses sources.
2. **À quoi sert le seuil de 0,45 ?** À écarter les passages sans rapport. À 0, le modèle recevrait 3 passages même pour une question hors sujet. À 0,9, il n'en recevrait presque jamais.
3. **Que se passe-t-il avec « Et pour un étudiant étranger ? »** La recherche n'utilise que cette dernière question, qui ne parle pas de frais : elle peut trouver de mauvais passages. On peut reformuler la question avec l'historique avant de chercher.
4. **Pourquoi la consigne n'empêche-t-elle pas d'inventer ?** C'est une instruction, pas une contrainte : le modèle génère le texte le plus probable. De plus, si aucun passage n'atteint le seuil, `main.py` n'ajoute pas cette consigne.

---

## Évaluation

<!-- Parties 1 à 9 et bonus : à compléter -->
