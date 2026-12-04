# FraudeAssurance

**Bases :** Neo4j + MongoDB. **Accent :** détection de communautés.

## **Contexte.** 
Une mutuelle de santé fictive soupçonne des réseaux de fraude : faux assurés partageant un téléphone ou une adresse, prestataires complices.

## **Fonctionnalités.**
- **F1** Demandes de remboursement dans MongoDB (documents avec pièces et actes).
- **F2** Graphe assurés–téléphones–adresses–prestataires dans Neo4j.
- **F3** Détection de cycles et d'identifiants partagés.
- **F4** Communautés suspectes (composantes connexes, Louvain) et score de risque.

## **Requêtes minimales.** 
- Q1 demandes d'un assuré ;
- Q2 assurés partageant un identifiant ;
- Q3 prestataires liés à plus de N assurés suspects ;
- Q4 anneau autour d'un assuré ;
- Q5 demandes à examiner en priorité.

## **Distribution et cohérence.** 
MongoDB en jeu de répliques ; panne pendant l'import des demandes et reprise sans doublon.

## **Concurrence.** 
Même demande soumise deux fois en parallèle : index unique et gestion de l'erreur.

## **Analytique.** 
Montants par prestataire, taille des communautés, précision et rappel du score par rapport aux fraudes injectées par le générateur.

## **Volume.** 
- 50 000 assurés,
- 300 000 demandes,
- 2 % de fraudes injectées.

**Pour aller plus loin.** Comparer avec une détection par requêtes SQL récursives.
