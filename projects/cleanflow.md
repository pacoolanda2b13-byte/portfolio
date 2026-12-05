# CleanFlow — CRM Data Quality & Process Automation

[← Portfolio](../README.md) · [Français](#français) · [English](#english)

## Français

Un outil de Data Quality destiné à fiabiliser les bases de contacts et de prospects, faciliter les migrations CRM et préparer des données exploitables par les équipes commerciales, marketing et administratives.

**Valeur métier :** Cas d'usage : hygiène des bases clients, préparation des exports avant import, dédoublonnage exact, normalisation des coordonnées et traçabilité des corrections. L'objectif est de réduire les opérations manuelles de préparation des données et de renforcer leur cohérence.

### Réalisation & éléments techniques

**État :** Application en développement ; dépôt privé.

CleanFlow automatise le nettoyage et la fiabilisation des données CRM à partir de fichiers d’export CSV et Excel : bases de contacts, prospects et autres données métier. Il traite les formats incohérents, les valeurs manquantes, les champs mal renseignés et les doublons exacts. Le code contient un pipeline de nettoyage, de normalisation et de journalisation, notamment du texte, des emails et des téléphones. L’objectif est de préparer des données plus propres avant leur réimportation dans un CRM, une migration ou une opération de reporting. Aucune connexion directe à un CRM ni réimportation automatique n’est revendiquée. Une interface Flask propose un tableau de bord et un historique ; un module de surveillance de dossiers est présent. Technologies : Python, Pandas, NumPy, Flask, OpenPyXL, PostgreSQL, Watchdog, Pytest.

Code, dépendances et fichier de tests observés. Aucun gain de temps ni volume traité en production n'est revendiqué. Démonstration prévue : données synthétiques avant/après, rapport des corrections et capture du tableau de bord.

## English

A data quality tool designed to improve contact and lead databases, support CRM migrations and prepare reliable data for sales, marketing and administrative teams.

**Business value:** Use cases: customer data hygiene, pre-import preparation, exact deduplication, contact detail normalization and correction traceability. The goal is to reduce manual data preparation and improve consistency.

### Implementation & technical evidence

**Status:** Application in development; private repository.

CleanFlow automates CRM data cleaning and quality improvement using CSV and Excel exports, including contact lists, leads and other business data. It addresses inconsistent formats, missing values, poorly formatted fields and exact duplicate rows. The reviewed code contains a cleaning, normalization and logging pipeline for text, email addresses and phone numbers. The goal is to prepare cleaner data for CRM reimport, migration or reporting. No direct CRM integration or automated reimport is claimed. A Flask interface provides a dashboard and history; a folder-monitoring module is present. Technologies: Python, Pandas, NumPy, Flask, OpenPyXL, PostgreSQL, Watchdog, Pytest.

Pipeline code, dependencies and a test file were observed. No production throughput or time-saving claims are made. Planned demo: synthetic before/after dataset, correction report and dashboard screenshot.
