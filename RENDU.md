# RENDU : Assistant LLM sur AWS

**Étudiante :** Hadil Dhaya, 5ème année Data Science & AI (5DS)
**Dépôt :** https://github.com/HadilDhaya/llm-lab
**Région AWS :** us-east-1 · **Instance :** t3.large

## Résumé

| Étape | Résultat |
| --- | --- |
| 2. CloudFormation | Service recréé par une seule commande |
| 3. CI/CD | Déploiement automatique, erreur bloquée, retour arrière en 32 s |
| 4. Modèle affiné de l'école | Rappel de 40,7 % à 100 % (5 questions) |
| 5. RAG | Rappel de 44,6 % à 77,8 % sans entraînement (5 questions) |
| Ma version v2 : Green IT | Rappel de 24,6 % à 83,6 % (45 questions) |

---

## Étape 1 : Repartir de zéro

![Date de création de la pile](rendu/images/01-etape1-date-creation-pile.png)

Je n'ai pas gardé la capture prise avant le déploiement. La date de création montre que la pile `llm-lab` a été créée pour ce travail, le 26 décembre 2026. J'ai gardé ma copie du dépôt du cours, créée le 24 novembre et non modifiée avant ce travail.

---

## Étape 2 : CloudFormation (Lab 4)

**Objectif :** remplacer l'installation manuelle par un fichier, `infra/stack.yaml`.

**Preuve 1 : les sorties de la pile**

![Sorties de la pile](rendu/images/05-lab4-describe-stacks.png)

**Preuve 2 : l'interface répond**

![Interface avec le modèle d'origine](rendu/images/07-lab4-interface-reponse.png)

À la question sur l'adresse de l'école, `llama3.2:3b` répond qu'il ne trouve pas d'information. C'est mon point de référence avant le fine-tuning et le RAG.

**Questions de synthèse**

1. **Pourquoi aucun rôle IAM n'est créé ?** Le Learner Lab l'interdit. La pile utilise le profil fourni, `LabInstanceProfile`.
2. **Que cache `NoEcho` ?** Il masque le code d'accès dans la console CloudFormation. Il ne le protège pas sur l'instance, où il est en clair dans `/opt/llm/.env`.
3. **Avantages d'une pile ?** Elle se recrée à l'identique en une commande, elle est versionnée dans Git, et elle se supprime d'un bloc.

---

## Étape 3 : Pipeline CI/CD (Lab 5)

**Objectif :** chaque commit sur `main` est testé, puis déployé.

**Preuve 1 : l'erreur est bloquée**

![Test en échec, deploy ignoré](rendu/images/15-lab5-test-rouge-deploy-ignore.png)

![Journal du test en échec](rendu/images/18-lab5-journal-erreur.png)

**Preuve 2 : l'historique des exécutions**

![Historique des exécutions](rendu/images/18-lab5-historique-actions.png)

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

![Interface avec eps-assistant](rendu/images/24-lab6-entete-eps-assistant.png)

**Preuve 2 : les deux rappels**

![Rappels avant et après](rendu/images/26-lab6-rappels-avant-apres.png)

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

![Réponse avec ses sources](rendu/images/32-lab7-reponse-avec-sources.png)

**Preuve 2 : les quatre rappels**

![Rappels du modèle d'origine](rendu/images/33-lab7-rappels-llama.png)

![Rappels du modèle affiné](rendu/images/34-lab7-rappels-eps.png)

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 44,6 % · 0/5 · 37 s par réponse | **77,8 %** · 2/5 · 26 s par réponse |
| `eps-assistant` | **100 %** · 5/5 · 12 s par réponse | **100 %** · 5/5 · 28 s par réponse |

**Analyse**

- Le RAG apporte 33 points au modèle d'origine, sans entraînement.
- Il reste à 2/5 en partie parce qu'il reformule : une réponse juste avec d'autres mots perd des points.
- Sur ces 5 questions, le RAG n'améliore pas le modèle affiné, déjà à 100 %, et le ralentit : il doit lire les passages.

**Preuve 3 : mise à jour sans réentraînement**

![Réponse sur la session TEF](rendu/images/36-lab7-tef-apres.png)

| | Réponse sur la session TEF Canada | Source |
| --- | --- | --- |
| Avant | Confirme que des sessions existent, sans date | [40] (0,60) |
| Après le commit `7f54463` | 14 novembre 2026, de 8 h à 16 h | [54] Événements (0,72) |

L'index est passé de 53 à 54 passages, sans toucher au modèle.

**Questions de synthèse**

1. **Fine-tuning ou RAG quand une information change ?** Le fine-tuning demande un nouvel entraînement, le RAG un simple commit. Seul le RAG peut citer ses sources.
2. **À quoi sert le seuil de 0,45 ?** À écarter les passages sans rapport. À 0, le modèle recevrait 3 passages même pour une question hors sujet. À 0,9, il n'en recevrait presque jamais.
3. **Que se passe-t-il avec « Et pour un étudiant étranger ? »** La recherche n'utilise que cette dernière question, qui ne parle pas de frais : elle peut trouver de mauvais passages. On peut reformuler la question avec l'historique avant de chercher.
4. **Pourquoi la consigne n'empêche-t-elle pas d'inventer ?** C'est une instruction, pas une contrainte : le modèle génère le texte le plus probable. De plus, si aucun passage n'atteint le seuil, `main.py` n'ajoute pas cette consigne.

---

# Évaluation

## Parties 1 et 2 : Registre de modèles S3

![Versionnage activé](rendu/images/40-eval1-registre-s3.png)

![Modèle v1 dans le registre](rendu/images/47-eval2-registre-v1.png)

Le bucket versionné contient le modèle v1 de l'école, rangé selon le schéma `NOM/VERSION/model.gguf`.

## Parties 3 à 5 : Le pipeline déploie le modèle

![Déploiement de v1, début](rendu/images/49a.png)

![Déploiement de v1, fin](rendu/images/49b.png)

![Interface avec eps-assistant:v1](rendu/images/50-eval5-entete-v1.png)

**Questions sur `deployer_modele.sh`**

1. **Pourquoi ne rien télécharger si le modèle est déjà dans Ollama ?** Le téléchargement de 2 Go serait inutile. Un retour en arrière consiste alors seulement à changer de modèle et à redémarrer l'application.
2. **Et si `MODEL_SHA256` ne correspond pas ?** Le script supprime le fichier et s'arrête avec une erreur, donc le pipeline échoue. Le `.env` n'est pas modifié, car cette étape vient après : l'ancien modèle reste en service.
3. **Pourquoi nommer le modèle `eps-assistant:v1` ?** Plusieurs versions peuvent coexister sur l'instance, et l'interface montre laquelle répond.

## Partie 6 : Ma version v2 (voie A)

**Sujet choisi : le Green IT, ou numérique responsable.** J'ai affiné Llama 3.2 3B avec LoRA dans Google Colab.

- **Données :** 40 faits et 5 refus, soit 180 exemples d'entraînement et 45 questions de test.
- **Sources :** RGESN 2024 (Arcep, Arcom, ADEME), étude ADEME sur l'année 2022, synthèse ADEME-Arcep de 2023, conseils de l'ADEME, AFNOR Spec 2314.
- **Entraînement :** 24,3 millions de paramètres entraînés (0,75 %), 6 époques, 171 s sur une carte T4, perte de 1,413 à 0,007.

| Mesure | Llama d'origine | Mon modèle |
| --- | --- | --- |
| 10 questions de test | 39,6 % · 0/10 | 98,8 % · 10/10 |
| 45 questions de test | 24,6 % · 0/45 | **83,6 % · 35/45** |

Je retiens la mesure sur 45 questions, plus représentative. Quand il se trompe, le modèle confond deux fiches ou invente un chiffre, par exemple « 30 pixels » pour le poids maximal d'un écran.

![Les deux versions dans le registre](rendu/images/53-eval6-registre-v1-v2.png)

## Partie 7 : Déploiement de v2 et retour arrière

![Déploiement de v2](rendu/images/54-eval7-deploiement-v2.png)

![Interface avec ma v2](rendu/images/55-eval7-interface-v2.png)

![Retour à v1 sans téléchargement](rendu/images/56-eval7-retour-v1.png)

Un seul commit sur `deploy/modele.env` a déployé la v2. Pour revenir à la v1, j'ai relancé l'exécution du commit `5161d89` : le modèle était déjà présent, donc rien n'a été téléchargé.

**Observation :** pour la question sur le RGESN, le RAG affiche une source sur l'école (similarité 0,45). La bascule change le modèle, mais pas les documents du RAG.

## Partie 8 : Interface personnalisée

**Avant**

![Interface avant](rendu/images/57-eval8-interface-avant.png)

**Après**

![Interface après](rendu/images/59-eval8-interface-apres.png)

**Le test en échec**

![Échec de test_page_accueil](rendu/images/58-eval8-test-echec.png)

- Couleur principale verte, bandeau avec sous-titre, bulles arrondies et message d'accueil.
- **Modifications personnelles :** trois questions d'exemple cliquables et un pied de page.
- Le nouveau titre a fait échouer `test_page_accueil`, qui cherchait « LLM Lab ». J'ai mis le test à jour, et le pipeline est repassé au vert.

## Partie 9 : Questions de synthèse

1. **Pourquoi le modèle n'est-il pas dans Git ?** Il pèse 2 Go, alors que GitHub refuse les fichiers de plus de 100 Mo, et chaque version resterait dans l'historique. Le dépôt contient sa description, `deploy/modele.env` : nom, version, emplacement S3, empreinte et prompt système.
2. **À quoi sert l'empreinte SHA-256 ?** À vérifier que le fichier téléchargé est exactement celui prévu. Si quelqu'un remplaçait le fichier dans S3, le prochain téléchargement échouerait à la vérification et le déploiement serait annulé. Un modèle déjà installé dans Ollama ne serait pas touché.
3. **Pourquoi une URL d'envoi plutôt que des identifiants AWS ?** L'URL permet seulement de déposer un fichier, à un seul emplacement, pendant une heure. Des identifiants donneraient accès à toutes les ressources autorisées du compte. L'URL reste à protéger pendant sa durée de vie : je l'ai retirée du notebook rendu.
4. **À quoi sert le versionnage si le chemin contient déjà la version ?** Il protège contre un remplacement ou une suppression par erreur au même chemin : S3 garde l'ancien fichier, qu'on peut restaurer.
5. **Pourquoi le retour à v1 est-il rapide, et que prévoir pour 20 versions ?** La v1 était encore dans Ollama. Avec 20 versions de 2 Go, il faudrait 40 Go, alors que le disque en fait 30. Il faudrait garder les 2 ou 3 dernières sur l'instance, supprimer les autres avec `ollama rm`, et conserver toutes les versions dans S3.

## Bonus A : Bascule directe entre v1 et v2

![Réponse signée v1](rendu/images/60-bonusA-reponse-v1.png)

![Réponse signée v2](rendu/images/61-bonusA-reponse-v2.png)

![Modèle en service après le commit](rendu/images/62-bonusA-apres-commit..png)

À la question « Quelle est ta spécialité ? », chaque modèle signe sa réponse. La v2 se présente comme assistant numérique responsable, mais invente un classement de l'Arcep : aucune fiche ne couvrait cette question.

**Quel modèle était en service après le commit, et pourquoi ?** La v2, alors que j'avais basculé sur la v1. Le pipeline applique toujours `deploy/modele.env`, qui décrit la v2.

**Pourquoi préférer la bascule par commit en production ?** Elle est testée, enregistrée dans Git et réversible. La bascule directe ne laisse pas de trace et disparaît au commit suivant.

## Bonus B : Preuves de mon fine-tuning

Notebook exécuté : dossier [`rendu/`](rendu/)

`MODEL_SHA256=014a2e70381f978bf40fcb9574c13543eda99d2504142f3f95f850892ec9749b`

![Date de dépôt dans S3](rendu/images/63-bonusB-date-s3.png)

La même empreinte apparaît dans le notebook, dans `deploy/modele.env` et ici. Elle est différente de celles des modèles fournis (`08cf3dd1…` et `1c66c4ac…`). La vérification `: OK` du pipeline et la réponse sur mon sujet sont visibles dans la partie 7.

La capture montre le premier dépôt, à 18:48 UTC. J'ai ensuite renvoyé le même fichier, après avoir effacé par erreur la sortie de l'étape 10 : l'empreinte est identique.

---

# Pour aller plus loin : le RAG sur le Green IT

Ce travail n'est pas demandé dans l'évaluation. J'ai donné mes 40 fiches Green IT au RAG, dans une seconde instance de l'application, sans modifier le service noté.

![Erreur corrigée par le RAG](rendu/images/65-greenrag-erreur-corrigee.png)

![Mesure avec et sans RAG](rendu/images/66-greenrag-mesure-modele.png)

![Analyse des réponses](rendu/images/67-greenrag-analyse.png)

| `assistant-green-it:v2`, 45 questions | Rappel moyen | Réponses à plus de 80 % |
| --- | --- | --- |
| Sans RAG | 84,8 % | 36/45 |
| Avec RAG | **89,7 %** | **37/45** |

**Analyse**

- **Recherche :** le bon passage arrive en première position pour les 40 questions qui ont une fiche (MRR de 1,00). Ces questions portent directement sur les fiches, ce qui facilite la recherche.
- **Génération :** le RAG corrige 6 réponses mais en dégrade 5. Le modèle reçoit 3 passages et mélange parfois le bon avec les deux autres, par exemple en citant un mauvais numéro de critère.
- **Refus :** pour 4 des 5 questions sans réponse, des passages dépassent quand même le seuil de 0,45. Le modèle peut alors répondre hors sujet.
- **Limites :** la mesure n'a été faite qu'une fois, et l'écart de 36 à 37 bonnes réponses est trop faible pour conclure. Le rappel pénalise aussi des réponses justes mais incomplètes.

**Pistes :** ne donner qu'un seul passage (`RAG_K=1`), relever le seuil, puis répéter la mesure.

---

# Annexe : architecture du projet

## Entraînement et déploiement

```mermaid
flowchart TB
    subgraph COLAB["1. Entraînement : Google Colab, GPU T4"]
        D["45 fiches Green IT<br/>180 exemples"] --> L["Fine-tuning LoRA<br/>Llama 3.2 3B"] --> G["Fusion et compression<br/>GGUF 4 bits, 2 Go"]
    end
    subgraph GITHUB["2. CI/CD : GitHub Actions"]
        C["Commit sur main<br/>code et deploy/modele.env"] --> T["Job test<br/>12 tests"]
        T -->|échec| X["Déploiement bloqué"]
        T -->|succès| R["Job deploy<br/>exécuteur sur EC2"]
    end
    subgraph AWS["3. AWS"]
        S3[("S3<br/>modèles v1 et v2")]
        ECR[("ECR<br/>images Docker")]
        subgraph EC2["Instance EC2 t3.large"]
            API["FastAPI<br/>interface web"]
            O["Ollama<br/>modèle v1 ou v2"]
        end
    end
    G -->|URL d'envoi temporaire| S3
    R -->|image de l'application| ECR
    S3 -->|téléchargement et SHA-256| O
    ECR --> API
    API <--> O
    U(["Utilisateur"]) <--> API
```

## Trajet d'une question avec le RAG

```mermaid
flowchart LR
    Q(["Question"]) --> E["bge-m3<br/>question en vecteur"]
    K["connaissances.md<br/>un passage par paragraphe"] --> V["bge-m3<br/>passages en vecteurs"]
    E --> S{"3 passages les plus proches<br/>similarité de 0,45 ou plus ?"}
    V --> S
    S -->|oui| P["Prompt + passages"]
    S -->|non| N["Prompt seul"]
    P --> M["Modèle Llama<br/>via Ollama"]
    N --> M
    M --> A(["Réponse et sources"])
```
