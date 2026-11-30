1. Contexte et objectif

L'usage d'outils d'IA générative (ChatGPT, Claude, Copilot, etc.) par les collaborateurs crée un risque de fuite de données : un employé peut, sans mauvaise intention, coller dans un prompt des informations clients ou internes.

Exemple : « Résume le dossier de Rakoto » contient un nom de client et une demande portant sur un dossier confidentiel.

Objectif : analyser un prompt avant son envoi, détecter les données sensibles qu'il contient, calculer un niveau de risque (faible, moyen, élevé, critique) et notifier l'utilisateur, avec une explication.

2. Périmètre

Inclus

Détection d'entités sensibles (identité, financier, secrets techniques, confidentiel interne).
Classification du niveau de risque global du prompt.
Affichage du risque et de l'alerte avec explication.

Hors périmètre (pour l'instant)

Analyse de fichiers joints (PDF, images, tableurs).
Blocage automatique côté réseau ou proxy.
Détection dans les réponses de l'IA (seulement les prompts).


3. Taxonomie des données sensibles
Catégorie	Exemples	Niveau minimal
Identité	Nom de client, CIN, téléphone, adresse, e-mail	Moyen
Financier	N° de compte, RIB, carte bancaire, soldes, crédits	Élevé
Secrets techniques	Mots de passe, clés API, tokens	Critique
Confidentiel interne	Stratégie, résultats non publiés, documents internes	Élevé

(Version provisoire, à finaliser en phase de cadrage.)

4. Niveaux de risque et actions
Niveau	Signification	Action prévue
Faible	Aucune donnée sensible détectée	Aucune
Moyen	Donnée personnelle isolée ou contexte ambigu	Avertissement
Élevé	Donnée financière ou personne identifiable avec contexte de dossier	Alerte
Critique	Secret technique ou donnée bancaire complète	Alerte forte, envoi déconseillé
