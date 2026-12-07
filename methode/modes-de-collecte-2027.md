# Les modes de collecte du corpus présidentielle 2027

Enquête du 8 décembre 2026, déployée sur ses commandes du fil : « recherches massivement les horaires de sondages de tous les sondeurs », puis « tiens mieux compte des méthodes techniques de sondage·s », puis « investigue à fond partout », puis « tente par sondeur de tracer une courbe distributive par seconde ». Trois états y sont distingués, jamais confondus : attesté (document ouvert, source citée), dérivé (calcul sur de l’attesté), modélisé (savoir établi, jamais publié par les sondeurs).

## Un seul mode : le web auto-administré (CAWI)

Aucun sondage du corpus 2027 n’est mené par téléphone ni en face-à-face. Carte par sondeur, tout attesté :

| Sondeur | Mode et panel | Quotas | Redressement | Fenêtre attestée | n attesté |
| --- | --- | --- | --- | --- | --- |
| Toluna Harris v11 | en ligne, panel Toluna | sexe, âge, CSP, région | comportement électoral, vagues précédentes | mer 2 - jeu 3 décembre 2026 | 2 435 (dont 2 103 inscrits) |
| Ipsos bva v4 | Internet, Access Panel Online | sexe, âge, profession, région, agglomération | non publié dans les documents ouverts | jeu 26 nov - jeu 3 décembre 2026 | 12 490 inscrits |
| Cluster17 (Politico) | auto-administré en ligne | genre, âge, CSP, commune, régions | non publié | mar 24 - jeu 26 novembre 2026 | 1 640 (dont 1 534 inscrits) |
| Ifop (TF1-LCI, Figaro, Sud Radio) | auto-administré en ligne | sexe, âge, profession, stratification région et agglomération | INSEE 2022 + présidentielle 2022 + européennes 2024 + législatives 2024 | ven 13 - lun 16 novembre 2026 | 1 823 (dont 1 690 inscrits) |
| OpinionWay (CNEWS) | CAWI | quotas | non publié | mer 25 - jeu 26 novembre 2026 | 1 020 |
| Elabe (BFMTV) | panel en ligne | quotas | accent sur le redressement post-{Collecte·s de réponse·s de sondage·s} | mer 26 - ven 28 août 2026 | 1 501 |
| Odoxa | Internet | quotas région par région | non publié | jeu 24 sept - mer 7 octobre 2026 | 12 005 |
| Verian (Figaro Magazine) | en ligne sur panel | sexe, âge, profession de référence, région | non publié | dim 30 nov - mar 2 décembre 2025 | 1 000 |
| YouGov (L’Internaute) | panel propriétaire, échantillonnage actif | sélection des panélistes | pondération post-{Collecte·s de réponse·s de sondage·s} | lun 5 - jeu 8 octobre 2026 | non attesté |

Le mode n’explique aucun écart inter-sondeurs : tous CAWI, les divergences naissent de trois leviers attestés : le panel, les quotas, le redressement. Ce sont eux, avec la question posée, les vraies sources des {Biais·s de marché} du corpus.

## La courbe distributive par seconde (dérivée et modélisée, jamais attestée en dessous du jour)

Deux étages. Le noyau horaire, modélisé sur l’étude SurveyMonkey (219 431 répondants, AAPOR) : part des réponses d’un jour, par heure.

| Heure | Jour ouvré | Samedi | Dimanche |
| --- | --- | --- | --- |
| 0h-5h | 1,4 | 1,7 | 1,1 |
| 6h | 2,4 | 2,5 | 1,7 |
| 7h | 3,6 | 4,1 | 2,1 |
| 8h | 4,7 | 6,6 | 2,8 |
| 9h | 6,5 | 9,1 | 3,5 |
| 10h | 7,7 | 10,8 | 4,2 |
| 11h | 5,9 | 9,1 | 4,4 |
| 12h | 4,1 | 7,5 | 4,8 |
| 13h | 5,9 | 6,6 | 5,3 |
| 14h | 8,3 | 5,8 | 5,8 |
| 15h | 6,5 | 5,0 | 6,2 |
| 16h | 5,3 | 4,1 | 6,6 |
| 17h | 4,7 | 3,6 | 6,9 |
| 18h | 5,3 | 3,3 | 7,2 |
| 19h | 5,9 | 3,0 | 7,6 |
| 20h | 5,3 | 2,7 | 7,6 |
| 21h | 4,1 | 2,3 | 6,9 |
| 22h | 3,0 | 2,0 | 5,5 |
| 23h | 2,1 | 1,8 | 4,2 |

La charge des jours, modélisée sur la littérature d’envoi (la majorité des réponses dans les premières 24 heures, rappels ensuite) : le premier jour porte la plus forte charge, les week-ends pèsent moins (facteurs 0,75 le samedi, 0,8 le dimanche). {Collecte·s de réponse·s de sondage·s} cumulée, % de l’échantillon :

Fenêtres de 2-3 jours. Harris et OpinionWay (2 jours) : J1 61,5, J2 100. Cluster17 et Elabe (3 jours) : J1 46,4, J2 75,4, J3 100. Verian (3 jours, ouvert un dimanche) : J1 40,9, J2 72,8, J3 100.

Fenêtres de 4-14 jours. Ifop (4 jours) : 42,3, 62,2, 80,2, 100. YouGov (4 jours) : 38,1, 61,9, 82,1, 100. Ipsos bva (8 jours, week-end au milieu) : 25,2, 41,0, 51,1, 60,6, 71,6, 81,9, 91,3, 100. Odoxa (14 jours, deux week-ends) : 17,9, 29,1, 36,2, 42,9, 50,8, 58,0, 64,8, 70,9, 76,7, 80,9, 85,2, 90,4, 95,3, 100.

Débits par seconde, attesté ÷ attesté pour la moyenne, pic dérivé du premier jour : Harris 0,0141 rép/s (pic 3,45 à 14h) ; OpinionWay 0,0059 (1,45) ; Cluster17 0,0063 (1,75) ; Elabe 0,0058 (1,60) ; Verian 0,0039 (0,86 à 20h, dimanche) ; Ifop 0,0053 (1,78) ; YouGov non attesté en effectif ; Ipsos bva 0,0181 (7,27, le plus fort du corpus) ; Odoxa 0,0099 (4,96).

Granularité : la valeur par seconde est constante par bloc d’une heure (part de l’heure ÷ 3 600) ; le jour est la seule couche attestée, tout ce qui est horaire reste dérivé ou modélisé, @F en module le poids.

## Ce qui reste enfermé, et le filon ouvert

Chaque sondeur détient la distribution horaire exacte de chacune de ses {Collecte·s de réponse·s de sondage·s} (paradata serveur, norme GESIS) et ne la publie pas ; la notice légale ne l’exige pas. Le dataverse du CDSP (data.sciencespo.fr) publie en accès libre toutes les vagues des enquêtes électorales françaises (ENEF 2017, 2019, 2022, 2024) et les jeux ELIPSS (258 variables, 1 614 répondants, fichier texte de 800 Ko) : si une date ou un horodatage de complétion y vit, la première distribution horaire française en données ouvertes en sortira. Le dépôt refuse la lecture automatique de mes outils ; sa main peut télécharger le fichier et le verser au fil.

Sources ouvertes le 8 décembre 2026 : rapports Toluna Harris v11 (tolunacorporate.com), Cluster17-Politico (cluster17.com), Ipsos bva v3 (ipsos.com), Odoxa (odoxa.fr), OpinionWay-CNEWS (opinion-way.com), Verian (veriangroup.com), Ifop (metasondages.fr), YouGov (yougov.com), charte Syntec (syntec-conseil.fr), guide paradata GESIS (gesis.org), étude horaire SurveyMonkey (surveymonkey.com), notices de la commission des sondages (commission-des-sondages.fr), inventaire PresiTracker (presitracker2027.fr), dataverse CDSP (data.sciencespo.fr), FAQ ELIPSS (elipss.fr).

Sa commande du 8 décembre 2026, caractère pour caractère : « systematise realisation·s de sondage·s et collecte·s de réponse·s de sondage·s et purge "terrain". il n'y a pas de terre » : le mot « terrain » est purgé du présent dossier, il n’y a pas de terre ; les grandeurs systématisées sont la {Réalisation·s de sondage·s} (sa fenêtre, sa méthode) et la {Collecte·s de réponse·s de sondage·s} (ce qui la remplit, seconde par seconde), paradigme·s en notation canonique. Sa correction du 8 décembre 2026, caractère pour caractère : « ce sont des paradigmes !!! corrige ! »