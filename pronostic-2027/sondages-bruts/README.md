# Sondages bruts · Présidentielle 2027

Scores bruts par sondage et par hypothèse, tels que collectés par PrésiTracker (https://presitracker.fr). Chaque ligne : sondeur, terrain, échantillon, hypothèse testée, candidat, parti, score en pourcentage. Les avis officiels de la Commission des sondages sont la source primaire de chaque sondage.

## Premier lot : Marine Tondelier (10 sondages, 559 lignes de scores)

Collectés le 6 décembre 2026 via PrésiTracker (81 tests au total pour Tondelier ; les 10 sondages ci-dessous, du 10 nov au 3 déc 2026, sont ceux dont le détail était en main) :

| Sondeur | Terrain | n | Avis / source |
|---|---|---|---|
| Harris (RTL) | 02-03 déc 2026 | 2 103 | commission-des-sondages.fr, notice du 6 déc (10414) |
| Ipsos | 26 nov-03 déc 2026 | 12 490 | non publiée dans le lot |
| Ifop | 27-30 nov 2026 | 1 694 | commission-des-sondages.fr, notice du 1er déc (10405) |
| Cluster17 (Politico) | 24-26 nov 2026 | 1 534 | commission-des-sondages.fr, notice du 30 nov (10404) |
| OpinionWay (baromètre vague 1) | 25-26 nov 2026 | 912 | commission-des-sondages.fr, notice du 2 déc (10406) |
| Harris (vague 10) | 18-19 nov 2026 | 2 088 | commission-des-sondages.fr, notice du 23 nov (10393) |
| YouGov (Le HuffPost) | 12-17 nov 2026 | 952 | commission-des-sondages.fr, notice du 19 nov (10382) |
| Ifop (petit-déjeuner électoral) | 13-16 nov 2026 | 1 690 | ifopgroup.com, publication du 122919 |
| Elabe | 12-13 nov 2026 | 1 500 | commission-des-sondages.fr, notice du 14 nov (10375) |
| OpinionWay (CNews) | 10-12 nov 2026 | 964 | commission-des-sondages.fr, notice du 12 nov (10371) |

## Deuxième lot : Cluster17, 13 sondages présidentiels depuis 2022 (545 lignes)

Collectés le 8 décembre 2026, sur sa commande « commence par choper tous les c17 depuis 1er t 22 » puis « Calcule tous les points de données. Pour chacune des candidatures, de chacune des configurations, de chacun des douze sondages C17 présidentiels depuis 22. » Fichier : cluster17-presidentielle-depuis-2022.csv, 14 colonnes : sondeur, commanditaire, terrain, echantillon, tour, hypothese_testee, candidat, parti, score, base, effectif_utile, indicateur, source, url_source.

Périmètre (13 sondages) : rejeu inter-tour 9599 (17-18 avril 2022) ; rejeu post-élection (4-6 novembre 2022) ; rejeu pour Le Point, ajouté sur son arbitrage du 8 décembre 2026 (article du 25 octobre 2023, même offre qu’en avril 2022 : LPN 29,5, Macron 24,5, JLM 17,5, Pécresse 3,5 ; Zemmour non chiffré) ; Le Point, 4 hypothèses (30 septembre-1er octobre 2025, notice 9990) ; baromètre des personnalités Le Point (8-9 juillet 2026, notice 10228, 37 personnalités, aucune hypothèse de vote) ; Le Grand Continent (22-24 juillet 2026, 10246) ; Le Point (31 août-1er septembre 2026, 10251) ; Politico vague 1 (15-16 septembre 2026, 10273) ; Le Point (14-15 octobre 2026, 10325) ; Politico vague 2 (19-22 octobre 2026, 10339) ; Politico (9-10 novembre 2026, 10368) ; Politico (24-26 novembre 2026, 10404) ; baromètre du rejet vague 3 (30 novembre-1er décembre 2026, article du 3 déc, notice pas encore au registre). Les volets « rejet » des vagues 1 et 2 du baromètre du rejet (mêmes terrains que les 15-16 sept et 19-22 oct) sont dans le corpus.

Sources : jeu Sondax (data.gouv.fr, 6ab6292e71cdcf398a7d62ed, ressource 6b97e100-6031-42e0-9c93-aeb9dd49ef0d) pour les hypothèses des sept vagues 2026 ; notices de la Commission des sondages (9599, 9990, 10228, 10246, 10251, 10273, 10325, 10339, 10368, 10404) ; PDF cluster17.com pour les baromètres du rejet ; articles cluster17.com pour le rejeu de novembre 2022 et la vague 3.

Bases : la colonne base distingue brut, redressé et publié ; echantillon = inscrits (convention Sondax) ; effectifs utiles gravés quand publiés, consolidés le 8 décembre 2026 par fouille des notices (252 lignes remplies) : 9599 : 1 904 ; 9990 : 924/907/911/924 ; 10246 : 1 032/1 052 au premier tour et 997 (Mélenchon)/1 001 (Glucksmann)/968 (Philippe)/939 (Attal)/771 (Retailleau) aux duels ; 10251 : 1 150/1 131/1 211 ; 10273 : 1 337/1 342/1 341 ; 10325 : 852/828/821/813/821 ; 10339 : 1 920/1 889/1 917 ; 10368 : 899/888/883/899 ; 10404 : 1 092/1 065/1 031/995/1 014. Lacunes déclarées : table par candidat du 1er tour rejoué 9599 (question posée, non publiée) ; notice du rejeu de novembre 2022 introuvable en texte ouvert ; notice et échantillon du rejeu d’octobre 2023 non localisés, score de Zemmour non chiffré dans l’article ; aucun effectif utile publié par question pour le baromètre des personnalités 10228 et les baromètres du rejet (champs laissés vides) ; 4 personnalités non chiffrées en vague 3 du rejet (Philippe, Villepin, Hollande, Roussel) ; partis « - » quand non identifiables.

## Lacune déclarée

Le jeu brut Sondax (61 sondages, 27 fév-3 déc 2026, 9 instituts) avait été intégré en agrégats au rapport du 6 déc, mais son niveau ligne à ligne a été perdu par la compaction du fil : à re-collecter sur commande (source : data.gouv.fr, jeu « Sondax · tous les sondages d’intentions de vote, élection présidentielle 2027 »).

## Convention

Les scores sont en pourcentage d’intentions de vote au premier tour, base inscrite/non-inscrite selon l’hypothèse ; l’hypothèse testée est recopiée telle quelle (liste des candidats proposés). Toute ré-collecte suivra la même structure.
