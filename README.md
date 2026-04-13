Brazza-Express : Data Intelligence & Churn Prediction
📋 Description du Projet
Ce projet démontre la mise en place d'un pipeline complet de traitement de données massives (Big Data) en utilisant PySpark. L'objectif est de transformer des données transactionnelles brutes en insights stratégiques et en modèles prédictifs.
Le projet couvre tout le cycle de vie de la donnée : du nettoyage à la modélisation, en passant par l'analyse statistique et la segmentation client.
🛠️ Stack Technique
Langage : Python
Moteur de calcul : PySpark (Spark SQL & MLlib)
Analyse : Segmentation RFM (Recency, Frequency, Monetary)
Machine Learning : Régression Logistique (Classification binaire)
Visualisation : Matplotlib / Seaborn

💡 Cas d'Usage (Use Case) : Optimisation de la Rétention Client
Problématique : L'entreprise Brazza-Express souhaite réduire ses coûts d'acquisition client en se concentrant sur la rétention. Comment identifier les clients qui risquent de ne plus utiliser nos services avant qu'ils ne partent réellement ?
Solution apportée :
Ingestion & Nettoyage : Traitement des valeurs manquantes et gestion des anomalies (outliers) sur plus de 400 000 transactions.
Segmentation RFM : Scoring automatique des clients pour identifier les "Champions" et les clients à fort potentiel.
Analyse Géographique : Identification des marchés clés (ex: forte rentabilité du marché néerlandais malgré un faible volume).
Modèle de Prédiction du Churn : Entraînement d'un algorithme de Machine Learning capable de prédire avec une précision de 81% et un rappel de 99% si un client va cesser d'utiliser le service dans les 90 jours.
Impact Business : Grâce à ce modèle, l'équipe marketing de Brazza-Express peut automatiser l'envoi de campagnes de fidélisation ciblées, sauvant ainsi des centaines de clients chaque mois et augmentant la valeur vie client (LTV).

📈 Résultats Clés
Détection d'anomalies : 317 transactions suspectes isolées pour stabiliser le modèle.
Performance IA : Score AUC élevé et quasi-totalité des départs (Recall 99%) capturés par le modèle.
Insights : Découverte d'une corrélation quasi nulle entre prix et quantité, suggérant une faible élasticité-prix sur certains segments.

ps convertir la data en format csv

