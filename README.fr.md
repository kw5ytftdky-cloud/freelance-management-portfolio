# Suivi des clients et paiements

Un outil Python local pour les indépendants qui souhaitent suivre leurs clients, leurs prestations et leurs règlements sans utiliser plusieurs tableurs séparés.

[Version anglaise](README.md) · [Télécharger un exemple de rapport](demo/freelance_report_demo.xlsx) · [Démonstration complète](DEMO.md)

![Présentation des résultats réels de la démonstration fictive](assets/overview-fr.png)

*Cette illustration présente les résultats d'une démonstration avec des données fictives. Le programme actuel fonctionne en ligne de commande et n'a pas d'interface graphique.*

## Ce que l'outil permet de faire

- Centraliser les noms et coordonnées des clients, puis retrouver ou modifier leurs informations.
- Enregistrer les services commandés et les paiements, même en plusieurs fois.
- Savoir combien a été reçu et combien reste à recevoir, séparément pour les euros et les dollars.
- Exporter les données et le bilan dans un fichier au format Excel, organisé en quatre feuilles.

## Un exemple concret

Un client commande une automatisation de tableur à 100 €. Le second commande une extraction de données PDF à 60 € ainsi qu'un autre service de nettoyage de données à 80 $. Les paiements sont enregistrés et le programme calcule le bilan :

| Devise | Commandé | Reçu | Reste à recevoir |
|---|---:|---:|---:|
| EUR | 160,00 € | 90,00 € | 70,00 € |
| USD | 80,00 $ | 20,00 $ | 60,00 $ |

Un paiement de 9 € encore en attente n'est pas compté dans les montants reçus. Les devises restent séparées.

[Télécharger le vrai fichier de démonstration (.xlsx)](demo/freelance_report_demo.xlsx)

Le fichier contient quatre feuilles : clients, commandes, paiements et statistiques financières. Dans le fichier d'origine, les sommes sont enregistrées en centimes. Toutes les données d'exemple sont fictives.

## Résultats des tests

| Environnement | Résultat |
|---|---|
| Windows 11 | 9 réussis, 0 échec |
| Linux | 9 réussis, 0 échec |

Les tests ont confirmé le refus des saisies invalides, la conservation des données après redémarrage, la protection des clients liés à des commandes et la concordance des résultats du rapport avec la base de données. Le fichier a été relu avec openpyxl ; son ouverture dans Microsoft Excel n'a pas été vérifiée.

[Rapport de validation détaillé](VALIDATION.md) · [Sorties réelles du terminal](demo/02-restart-report.txt)

## À propos du projet

Ce projet d'automatisation repose sur Python, SQLite et openpyxl. Il s'agit d'une application locale, non d'un CRM hébergé ou d'un logiciel comptable. Une utilisation réelle nécessiterait de convenir des règles métier, de la sécurité, des sauvegardes et des tests d'acceptation.

[Architecture du code](ARCHITECTURE.md) · [Démonstration détaillée](DEMO.md) · [Profil GitHub](https://github.com/kw5ytftdky-cloud)

---

Cette vitrine contient uniquement la documentation et les preuves fictives de démonstration. Le code source complet et les données réelles restent séparés.

Pour consulter la présentation HTML/CSS hors ligne, télécharge le dépôt en ZIP et ouvre `presentation.fr.html` dans ton navigateur.
