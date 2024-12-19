#Rapport d'inventaire 

## Fonctionnalités du Programme 

### Consolider des fichiers CSV 

**Critères SMART :**

- Spécifique : Fusionner plusieurs fichiers CSV provenant d'un dossier en un seul fichier.
- Mesurable :  Afficher le nombre de fichiers importés et le nombre de lignes consolidées.
- Atteignable :  L'utilisateur peut fournir un chemin de dossier contenant les fichiers CSV à traiter.
- Pertinent : Facilite la gestion centralisée des stocks de produits.
- Temporel : Le processus de consolidation s'exécute rapidement après l'exécution de la commande.

### Recherche dans les données

**Critères SMART :**

- Spécifique : L'utilisateur peut rechercher un produit ou une catégorie en fonction d'un terme précis dans l'inventaire 
- Mesurable : Retourner un DataFrame des produits ou catégories correspondants.
- Atteignable :  Utilisation de fonctions de recherche basées sur des termes simples avec la bibliothèque pandas.
- Pertinent : Offre une vision claire et rapide de l'inventaire.
- Temporel : Résultats affichés instantanément après l'exécution de la commande  même avec des fichiers de grande taille.

### Génération de rapports

**Critères SMART :**

- Spécifique : L'utilisateur peut choisir de générer un rapport par catégorie ou sur les stocks faibles.
- Mesurable : Retourner un tableau résumant les données sous forme lisible pour l'utilisateur.
- Atteignable :L'utilisation de groupby et de conditions simples dans pandas permet de générer ces rapports.
- Pertinent : Simplifie la gestion des inventaires permettant une analyse rapide des stocks.
- Temporel : Génération d'un rapport CSV 


### Rapport sur l'utilisation des outils d'IA
Outils utilisés :
ChatGPT, le seul outils utilisé pour mon travail a été ChatGPT 

**Mon objectif** : Utiliser ChatGPT pour améliorer mon code, corriger des erreurs et optimiser les performances du programme.

**Comment j'ai utilisé ChatGPT :** 

- Optimisation du code :
J'ai demandé à ChatGPT de m'aider à rendre le code plus propre et plus rapide, surtout pour la fusion des fichiers CSV et la gestion des rapports. Il m'a proposé des solutions plus efficaces avec pandas.

- Correction d’erreurs :
Quand il y avait des erreurs dans le code, comme des problèmes de format de fichier ou des erreurs de chemin, ChatGPT m'a aidé à les identifier et les corriger.

- Documentation :
ChatGPT a bien organisé les infos et a proposé des descriptions claires des fonctions et modules.

**Expérience** 

Ce que j'ai apprécie :

- Il m’a permis de gagner un temps précieux en me fournissant des solutions directes et en me guidant à travers certaines tâches, ce qui m’a évité de devoir chercher ou expérimenter pendant des heures. Par exemple, pour le test du code, il me montrait comment faire pour que je puisse tester dans le termimal

- ChatGPT m’a vraiment aidé à rendre le code plus efficace et à corriger les erreurs rapidement. Il m'a permis de les identifier et de les résoudre rapidement en fournissant des explications détaillées sur les erreurs courantes en Python et en montrant des exemples pour comprendre pourquoi le code ne fonctionnait pas.

Ce qui m'a déplu :

- Compréhension imprécise des demandes : Parfois, ChatGPT n’interprétait pas bien mes demandes Par exemple, je voulais que lors de la requête "report category", celui-ci affiche uniquement certaines catégorie, mais il a d'abord généré des résultats beaucoup trop larges en me renvoyant les en-tête des fichiers d'inventaire. Ce qui n'est pas ce que j'ai demandé ! J'ai dû reformuler plusieurs fois et j'ai dû être beaucoup plus précis et détaillé pour lui faire comprendre ce que je voulais vraiment.

- Une autre chose c'était la répétition des mêmes suggestions, même après lui avoir dit que ce qu'il me donnait  ne correspondait pas à ce que je voulais. Par exemple, à chaque fois que je lui demandais d’améliorer une fonctionnalité existante, il proposait systématiquement de réécrire des blocs de code que j'avais déjà corrigés, ce qui me pousse à reformuler mes demandes plusieurs fois pour qu'il arrête de répéter les mêmes solutions.

### Démonstration via une vidéo : 

https://github.com/user-attachments/assets/1ec25901-03cf-48e3-9352-858b83d52d2f



