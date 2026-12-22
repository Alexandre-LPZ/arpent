# Sources — où trouver chaque donnée (vérifiées le 17/11/2026 sur data.gouv.fr ; ajouts testés le 22/12/2026)

Partir de ces identifiants avec `get_dataset_info` / `list_dataset_resources`. Toujours relire la date
de dernière mise à jour avant de citer un chiffre.

## Prix et transactions
| Donnée | Jeu de données | Organisme | ID data.gouv |
|---|---|---|---|
| Ventes immobilières (prix, surface, type, date) | Demandes de valeurs foncières (DVF) | DGFiP | `5c4ae55a634f4117716d5656` |
| DVF géolocalisé, fichiers par commune | Demandes de valeurs foncières géolocalisées | data.gouv.fr | `5cc1b94a634f4165e96436c1` |
| DVF enrichi, séries longues | DVF+ open-data | Cerema | `5d78f093634f411f434cd637` |
| Indicateurs de prix agrégés par commune | Données valeurs foncières à la commune par période | Caisse des Dépôts | `62e9bbe102256eedbd0505d1` |
| **Indice de prix à qualité constante** (hédonique sur DVF), trimestriel France/régions/départements, annuel 420 communes et 794 EPCI, base 100 = 2021T1, avec nombre de ventes | Indice Fonciris des prix des logements anciens | Fonciris (tiers, note de méthode publiée, corrélé 0,973 à Notaires-Insee) | `6ace116dd047c826d7f7b3bd` — fichiers `indice-departements.csv`, `indice-communes-annuel.csv`, `indice-epcis-annuel.csv` (colonnes `periode, indice, ic_bas, ic_haut, ventes, code, type`) |
| Accessibilité : le ménage médian peut-il acheter le logement médian ? (3 822 communes, 2026) | Acheter dans sa ville | Terralyse (tiers, à partir de DVF, Insee, Banque de France) | `6aa01497eb15f2bce626c53e` |

Limites DVF à connaître : mise à jour **semestrielle** (décalage de plusieurs mois) ; les ventes
d'Alsace-Moselle (livre foncier) et de Mayotte n'y figurent pas — à confirmer sur la fiche du jeu ;
**données personnelles** : réutilisation encadrée par la DGFiP, aucune ré-identification des parties.

### Extraire les ventes d'une commune — procédure testée le 17/11/2026 (Le Chesnay-Rocquencourt, 78158)
Le jeu `5cc1b94a634f4165e96436c1` publie **un fichier national par année** (et par semestre pour
l'année en cours), au format csv.gz, plus un fichier unique sur 5 ans (≈ 580 Mo, à éviter).
1. `list_dataset_resources` sur ce jeu → repérer les ressources des années voulues.
2. **Aperçu** : `query_resource_data` avec `filter_column = code_commune`, `filter_value = <code Insee>`
   (ex. ressource 2026 S1 `4fa87df4-ac08-447f-8460-2daed16c2cfb` → 377 lignes pour 78158). Bon pour
   compter et vérifier les colonnes ; **ne pas paginer des centaines de lignes dans la conversation**.
3. **Calcul** : si un shell est disponible, télécharger le fichier national de l'année (URL donnée par
   `get_resource_info`), le filtrer à la volée sur `code_commune` (11e colonne) et calculer en code.
   Testé : 2026 S1, 49 Mo, 377 lignes extraites, identique au comptage de l'API tabulaire.
   L'API tabulaire en REST direct a renvoyé des 504 répétés sur la pagination : ne pas en dépendre.
4. Sans shell : rapporter le comptage et l'aperçu, et dire que le calcul complet n'a pas été fait.
5. Ordre des traitements, quel que soit le mode : **grouper** par `id_mutation` (toutes les lignes
   de l'acte, y compris les locaux commerciaux, avant tout filtre par type) → **dédupliquer** les
   biens → **qualifier** la composition de l'acte → **filtrer** selon `estimation.md`. Un filtre
   « logement » appliqué avant le groupement fait disparaître le commerce d'un acte mixte et
   fausse le prix au m².

À ne plus utiliser : les fichiers par commune `files.data.gouv.fr/geo-dvf/latest/csv/<année>/communes/…`
(archive « livraison avril », sans 2026, annoncée **supprimée fin novembre 2026**). La ressource CSV
de la Caisse des Dépôts (`62e9bbe1…`) **n'est pas** dans l'API tabulaire, et son API OpenDataSoft
était instable le 17/11/2026 : source d'appoint seulement.

## Emploi et dynamisme (vérifiés le 17/11/2026 sur 78158)
| Donnée | Jeu de données | Organisme | ID / ressource |
|---|---|---|---|
| Indice de concentration de l'emploi par commune (2012, 2017, 2023) : emplois pour 100 actifs résidents, avec numérateur (emplois) et dénominateur | Indice de concentration de l'emploi | Tableau de bord des mobilités durables (source Insee RP) | jeu `69b9896d1c7cf501adf140fa`, ressource commune `b4f1bb42-ab1b-4493-8639-0b2ab7a9fb3b` (6,8 Mo, colonnes `annee, geocode_commune, valeur, numerateur, denominateur`) |
| Emplois au lieu de travail par grand secteur (NA5, RP 2021) | Emplois au lieu de travail par grand secteur d'activité | TACCT (source Insee) | jeu `6a5e2c6ef1e50b63d84e2b8b`, ressource `066a8328-e72d-40fc-901c-dd48a01d5198` (séparateur `;`, colonne `code_geographique`, sommes `NA5AZ…NA5OQ`) |
| Établissements d'une commune, par tranche d'effectifs (grands équipements, employeurs) | Sirene | Insee | API Sirene / Recherche d'entreprises — attention : l'effectif est celui de l'unité légale, pas de l'établissement, sauf champ dédié |

Exemple 78158 (2023) : indice 93, soit 12 509 emplois pour 13 433 actifs résidents ; 11 699 emplois
RP 2021 dont 5 597 commerce-services et 5 527 administration-santé-éducation. Vélizy : indice 339.

Trouver les grands équipements d'une commune (testé le 17/11/2026) :
`https://recherche-entreprises.api.gouv.fr/search?code_commune=<insee>&tranche_effectif_salarie=42,51,52,53`
liste les unités légales de 500 salariés et plus ayant un établissement dans la commune — l'effectif
est celui de l'unité légale entière (La Poste, EDF…), pas de l'établissement local : lire les
adresses des établissements, pas le chiffre. Sur 78158, cette lecture a fait apparaître le Centre
hospitalier de Versailles (siège 177 rue de Versailles, hôpital André-Mignot, SIREN 267802718, tranche
2 000-4 999 salariés), les enseignes de Parly 2 et un hôpital privé (21 rue Moxouris). Le siège d'un
groupe privé (Ramsay) est ailleurs : son établissement local n'apparaît qu'en cherchant l'adresse.
Fréquentation d'un centre commercial : chiffre de l'exploitant via la presse (ex. Westfield Parly 2 :
« 12 millions de visiteurs » en 2024, +5,5 %, 190 boutiques — mesinfos.fr, 07/03/2025, interview de la
directrice, non audité).

## Le bien et la parcelle
| Donnée | Source | Accès |
|---|---|---|
| Parcelles, contenances, géométries | API Carto — module Cadastre (IGN) | `https://apicarto.ign.fr/api/cadastre` |
| Cadastre Etalab par commune | API Cadastre (data.gouv.fr) | `https://cadastre.data.gouv.fr/bundler/cadastre-etalab/` |
| Zonage PLU, servitudes, prescriptions | API Carto — Géoportail de l'Urbanisme (IGN) | `https://apicarto.ign.fr/api/gpu` |
| Risques naturels et technologiques, catastrophes naturelles | API Géorisques (BRGM) | `https://georisques.gouv.fr/api/v1/` |
| DPE des logements existants (depuis 07/2021) | ADEME | jeu `67f7e557cb268460ce66c8d4` |
| DPE avant 07/2021 / logements neufs | ADEME | `5ee2391763c79811ddfbc86a` / `67f7e5758ffc5d79ab9e8c27` |
| Friches recensées | Sites référencés dans Cartofriches (Cerema) | `61892a26c94e39bde1dbf7ac` |
| **Propriétaire personne morale** (société, SCI, collectivité, État) | Fichier des parcelles des personnes morales (DGFiP), version unifiée parquet | `6900772ca5c4fa6c5687b3bd` |
| **Fibre à l'adresse / dans la commune** | ARCEP « Ma connexion internet » | `5e836644ca07c8558d91a6fc` |
| **Antennes relais (supports, hauteur, type)** | ANFR, installations radioélectriques > 5 W | `551d4ff3c751df55da0cd89f` |
| **Bâti : année, matériaux, hauteur, DPE rattachés** | API BDNB Open (CSTB), sans clé, 10 000 appels/mois/IP | `61dc7157488f8cdb4283e3c3` |
| **Bâtiments existants d'une parcelle** (identifiant stable, contour, adresses BAN, liens BDNB et BD TOPO) | Référentiel National des Bâtiments (RNB, beta.gouv), sans clé | `https://rnb-api.beta.gouv.fr/api/alpha/buildings/plot/<idu>/` (testé le 22/12/2026, voir ci-dessous) |
| **Hauteur du bâti** (au-dessus du sol, grille de 50 cm : faîtage, niveaux, surélévation) | LiDAR HD IGN, modèle numérique de hauteur (MNH), WMS-Raster Géoplateforme, sans clé | `https://data.geopf.fr/wms-r`, couche `IGNF_LIDAR-HD_MNH_ELEVATION.ELEVATIONGRIDCOVERAGE.WGS84G` (testé le 22/12/2026, voir ci-dessous) |
| **Emprises de construction du plan cadastral (PCI)** par commune : observation positive d'un bâti ; une absence ne prouve pas un terrain nu | Cadastre Etalab (DGFiP), fichier GeoJSON gz | `https://cadastre.data.gouv.fr/bundler/cadastre-etalab/communes/<insee>/geojson/batiments` (testé le 22/12/2026 : 5 084 bâtiments à 78158, type 01 = bâtiment en dur, 02 = construction légère) |

### Servitudes AC1 / AC4 (abords de monuments, sites patrimoniaux) — testé le 19/11/2026
API Carto GPU, `GET https://apicarto.ign.fr/api/gpu/assiette-sup-s?geom=<GeoJSON Point>` → chaque
`feature.properties` donne `suptype` (`ac1` abords, `ac4` site patrimonial remarquable…), `typeass`
(« Périmètre des abords »), `nomsuplitt` (le monument), `fichier` (l'acte). Même appel avec
`zone-urba` pour le zonage PLU (`libelle`, `typezone`, `partition` = `DU_<insee>`). Cas vérifié :
point 2.1226 / 48.8277 (Le Chesnay) → AC1 « Domaine national de Versailles et de Trianon »,
périmètre des abords, acte du 07/07/2016 ; point 2.1301 / 48.8049 → AC4 « Site patrimonial
remarquable de Versailles ». Conséquence à écrire : avis de l'ABF sur tout permis.

### Fibre — ARCEP « Ma connexion internet » (testé le 19/11/2026)
Les ressources de data.gouv.fr renvoient vers des dossiers sur `data.arcep.fr` (suivre les
redirections, `curl -L`). Deux niveaux :
- **Commune** : `https://data.arcep.fr/fixe/maconnexioninternet/statistiques/last/commune/commune_techno.csv`
  (2,3 Mo, `;`) : `code_insee`, `nbr` (locaux), `elig_ftth`, `elig_coax`, `elig_cu`, `elig_4gf`,
  `date`. Cas vérifié : 78158, 18 602 locaux, 18 275 éligibles fibre (98 %) au 30/06/2026.
- **Immeuble** : `https://data.arcep.fr/fixe/maconnexioninternet/base_imb/last/departement/base_imb_<dep>.csv.gz`
  (78 : 16 Mo) : un identifiant par immeuble avec adresse BAN (`addr_numero`, `addr_nom_voie`,
  `addr_code_insee`) ; l'éligibilité par immeuble est dans `eligibilite/last/` (même arborescence).
  3 148 immeubles pour 78158.
Écrire « fibre : éligible (ARCEP, 30/06/2026) » ou le taux communal si l'adresse n'est pas trouvée.

### Antennes relais — ANFR (testé le 19/11/2026)
Jeu `551d4ff3…`, ressource « Tables supports antennes émetteurs bandes <mois> » (zip 62 Mo, mensuel ;
prendre le plus récent). Dans le zip : `SUP_SUPPORT.txt` (`;`, latin-1, 199 000 lignes) : `SUP_ID`,
`NAT_ID` (nature : pylône, château d'eau, toit…), coordonnées en degrés-minutes-secondes
(`COR_NB_DG_LAT`, `COR_NB_MN_LAT`, `COR_NB_SC_LAT`, `COR_CD_NS_LAT`, idem LON), `SUP_NM_HAUT`
(hauteur en m), adresse, `COM_CD_INSEE`. `SUP_ANTENNE.txt` et `SUP_EMETTEUR.txt` donnent les
opérateurs et bandes. Procédure : filtrer `COM_CD_INSEE` = commune (et voisines), convertir en
décimal, calculer la distance au bien, lister ceux à moins de 300 m. Cas vérifié : 30 supports au
Chesnay-Rocquencourt (ex. château d'eau des Hubies 49,6 m ; Quartier Parly 2, 9 rue Potier, 29 m).
Arpent écrit la distance, la hauteur et la nature ; **aucun jugement sanitaire**.

### Propriétaires personnes morales — DGFiP (testé le 19/11/2026)
Fichiers officiels : `605d268f4661cf23272817c3` (zips par millésime, lourds, téléchargement parfois
coupé). Version unifiée par la communauté, plus pratique : `6900772ca5c4fa6c5687b3bd`,
`parcelles_personnes_morales_<année>.parquet` (2025 : 376 Mo, 21 M de lignes, lecture avec un
filtre `code_insee`, pyarrow suffit ; s'il manque : `pip install pyarrow`, à proposer à l'humain, pas
à exécuter sans accord). Colonnes : `code_insee`, `section`, `numero_parcelle`,
`prefixe`, `numero_siren`, `denomination`, `forme_juridique_abregee`, `code_droit_libelle`
(propriétaire, usufruitier…), `numero_voirie`, `nom_voie`, `contenance_parcelle_centiare`. Cas
vérifié : 972 parcelles de personnes morales à 78158 (commune 162, État 54, syndicat de copropriété
Chesnay-Trianon 47, SCI des Peupliers 39, bailleurs sociaux…). Une parcelle absente du fichier
appartient à une personne physique : **on s'arrête là** (règle 4). Dire le millésime (situation au
1er janvier).

### Bâti — API BDNB Open du CSTB (testée le 19/11/2026, sans compte ni clé)
Les exports complets font 37 à 48 Go : inutilisables. L'**API BDNB Open** suffit : niveau « ouvert,
pas de souscription », **10 000 appels par mois et par adresse IP, 120 par minute, 10 objets par
requête au maximum**. Base `https://api.bdnb.io/v1/bdnb`. Deux appels :
1. `GET /geocodage?q=<adresse>` → `features[0].properties.id` = clé d'interopérabilité BAN
   (ex. `78158_1110_00177` pour 177 rue de Versailles, Le Chesnay) et le score.
2. `GET /donnees/batiment_groupe_complet/adresse?cle_interop_adr=eq.<clé>&limit=5` → une liste de
   groupes de bâtiments, 152 champs chacun. Utiles : `annee_construction`, `mat_mur_txt`,
   `mat_toit_txt`, `hauteur_mean` (m) et `fiabilite_hauteur`, `nb_niveau`, `nb_log`,
   `usage_niveau_1_txt` (résidentiel / tertiaire), `s_geom_groupe` (emprise au sol, m²),
   `classe_bilan_dpe` et `nb_classe_bilan_dpe_a…g` (répartition des DPE du groupe),
   `l_denomination_proprietaire` (personnes morales seulement), `denomination_monument_historique`
   (monument à proximité). Même route par parcelle (`/parcelle`), par identifiant RNB (`/rnb`) ou par
   boîte englobante (`/bbox`). Métadonnées des champs : `GET /metadonnees`.
Cas vérifiés : hôpital, 177 rue de Versailles → emprise 23 777 m², hauteur 12 m, 3 niveaux, année
2008, propriétaire « Centre hospitalier de Versailles », monument proche « château (ancien) » ;
9 rue Potier (Parly 2) → 2 groupes, année et matériaux **non renseignés**, propriétaire commune pour
l'un, aucun pour l'autre. **Limites** : la couverture est inégale (beaucoup de `INDETERMINE` et de
`None` sur le résidentiel privé) ; les propriétaires personnes physiques n'y sont jamais (tant mieux,
règle 4) ; un champ vide s'écrit « non renseigné (BDNB) », pas zéro. Sans réponse, repli sur les DPE
ADEME (année et surface quand le DPE les porte).

### Bâti existant par parcelle — RNB (testé le 22/12/2026, 78158)
`GET https://rnb-api.beta.gouv.fr/api/alpha/buildings/plot/<idu>/` avec `<idu>` = identifiant cadastral
sur 14 caractères (`78158000AB0001`, lu dans `properties.idu` de l'API Carto Cadastre). Le **slash final
est obligatoire** (301 sans lui). Réponse : `results[]` avec `rnb_id` (identifiant stable), `status`
(`constructed`, …), `point`, `shape` (MultiPolygon WGS84, donc **emprise au sol calculable**), `addresses`
(BAN), `ext_ids` (identifiants BDNB et BD TOPO : passerelle vers l'API BDNB pour l'année et les
matériaux). Testé : AB0001 (143 m²) → 1 bâtiment, 113 route de Mantes. Pas de clé. Liste par commune :
`?insee_code=<insee>` (20 par page, `next`). Le paramètre `plot_id` n'existe pas sur la liste.
Règle 4 : un bâtiment absent du RNB n'est pas un terrain nu ; croiser avec les emprises PCI.

### Hauteur du bâti — LiDAR HD, MNH (testé le 22/12/2026, 78158)
La couche n'est pas interrogeable par GetFeatureInfo (`LayerNotQueryable`) : on lit l'image brute en
32 bits sur l'emprise du bâtiment.
`GET https://data.geopf.fr/wms-r?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&LAYERS=IGNF_LIDAR-HD_MNH_ELEVATION.ELEVATIONGRIDCOVERAGE.WGS84G&CRS=EPSG:4326&BBOX=<latmin>,<lonmin>,<latmax>,<lonmax>&WIDTH=<n>&HEIGHT=<n>&FORMAT=image/x-bil;bits=32&STYLES=`
Dimensionner `WIDTH` et `HEIGHT` pour 50 cm par pixel. Lire les valeurs en `float32` little-endian :
hauteur en mètres **au-dessus du sol** (pas une altitude). Retenir le maximum (faîtage) et le 90e
centile (gros de la toiture) sur l'emprise `shape` du RNB. Testé sur le bâtiment de AB0001 : max 7,8 m,
p90 6,9 m, soit un niveau et combles ou R+1 bas. Lecture : 3 m par niveau courant ; en dessous de 4 m
au p90, un seul niveau. À écrire « niveaux estimés (LiDAR HD) », jamais comme un fait de permis.
Date du levé : métadonnée de la dalle (non lue ici) ; un bâti plus récent que le levé n'y est pas.

## Territoire
| Donnée | Source | Accès |
|---|---|---|
| Revenus des ménages par commune | Revenus localisés sociaux et fiscaux (Insee) | `5b156279c751df40bb588de9` |
| Revenus à la maille fine (carreaux) | Données carroyées (Insee) | `5d8e16106f44410332a79994` |
| Gares de voyageurs (accessibilité ferroviaire) | Gares de voyageurs (SNCF) | `65d81858179dc96581d981db` |
| Gares d'Île-de-France | Liste des gares de voyageurs (Région IdF) | `5369991ba3a729239d20515e` |
| **Zonage A bis / A / B1 / B2 / C** (tension du logement, dispositifs fiscaux, plafonds de loyer) | Ministère chargé du logement, arrêté en vigueur | jeu `656715871172d08f8f680063`, ressource `13f7282b-8a25-43ab-9713-8bb4e476df55` ; API tabulaire `…/data/?CODGEO__exact=<insee>` (testé le 22/12/2026 : 78158 = A bis) |
| **Consommation d'espaces NAF 2011-2025** par commune (ZAN) | Cerema, portail de l'artificialisation | jeu `6a01b9280dd2d45907e5fc61`, ressource `b258feec-f8ff-4e0a-93b3-baf1fe46ef66` ; API tabulaire `…/data/?idcom__exact=<insee>` ; colonnes `naf11art25` (total m² 2011-2025), `naf21art25` (2021-2025), `art11hab12`… par usage, `abc`, `libdens_aav` (testé le 22/12/2026 : 78158, 62 435 m² en 14 ans) |
| **Répartition des étiquettes DPE** d'une commune (part de passoires) | ADEME, API data.ademe.fr | `GET https://data.ademe.fr/data-fair/api/v1/datasets/dpe03existant/values_agg?field=etiquette_dpe&qs=code_insee_ban:<insee>&result_size=0` (testé le 22/12/2026 : 78158, 8 031 DPE, F 492, G 182) |
| **Équipements** d'une commune (écoles, commerces, santé, sport) | Insee, Base permanente des équipements, API Melodi sans clé | `GET https://api.insee.fr/melodi/data/DS_BPE?GEO=COM-<insee>` (testé le 22/12/2026 ; dimensions `FACILITY_DOM`, `FACILITY_TYPE`, mesure `OBS_VALUE_NIVEAU`) |
| **Contours IRIS** (quartiers statistiques, pour délimiter un scan) | IGN, Contours IRIS | jeu `55424b64c751df766fa7b26f` |
| **Sites fonciers à usage d'activités** (industriel, logistique, commercial, tertiaire) | FUSAC, Cerema | jeu `671b626dcb2879f4280a2b38` ; fichiers gpkg / xlsx déposés chez le Cerema (lien Box), pas d'API : **à télécharger, lecture non testée le 22/12/2026** |

| **Permis de construire et DP, base nationale** (par commune, avec section et numéro cadastral, logements créés, surfaces) | Sitadel, SDES, API DiDo, sans clé | jeu `689c42fa521ccf80ce954f83` (testé le 22/12/2026, voir ci-dessous) |
| **Procédures sur le PLU / PLUi / carte communale** (état du document, révisions prescrites, arrêtées, approuvées) | API ALN (DGALN, Docurba / SUDOCUH), sans clé | `https://api-aln.datahub.din.developpement-durable.gouv.fr/urbanisme/v1/plan/<insee>` (testé le 22/12/2026) |
| **Marchés publics « plan local d'urbanisme »** (la commune cherche un bureau d'études : révision à venir) | BOAMP (DILA), OpenDataSoft, sans clé | `https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/records` (testé le 22/12/2026) |

### Zone et règlement à l'adresse — API Carto GPU (testé le 22/12/2026, 78158)
`GET https://apicarto.ign.fr/api/gpu/zone-urba?geom=<GeoJSON Point>` → `libelle` (zone, ici `UG`),
`typezone`, `idurba` (document, `78158_PLU_20241219`), `nomfic` (règlement :
`78158_reglement_20241219.pdf`). `GET …/gpu/document?geom=` → `gpu_doc_id`, `du_type`, `gpu_status`.
Le téléchargement direct du règlement sur le GPU a renvoyé 403 depuis deux accès : le PDF se prend à la
main sur le site du Géoportail de l'Urbanisme (fiche de la commune) ou sur le site de la commune. Le
nom de fichier donné par l'API permet de vérifier qu'on lit le bon millésime.

### Permis de construire — Sitadel (testé le 22/12/2026, 78158)
Quatre listes nationales (logements, locaux non résidentiels, démolir, aménager) sur l'API DiDo du
SDES. Liste « autorisations créant des logements » :
`GET https://data.statistiques.developpement-durable.gouv.fr/dido/api/v1/datafiles/8b35affb-55fc-4c1f-915b-7750f974446a/csv?COMM=eq:<insee>`
CSV `;`. Testé : 93 autorisations à 78158 (77 PC, 16 DP) depuis 2012. Champs utiles : `TYPE_DAU`,
`NUM_DAU`, `ETAT_DAU`, `DATE_REELLE_AUTORISATION`, `AN_DEPOT`, `ADR_NUM_TER`, `ADR_LIBVOIE_TER`,
`SEC_CADASTRE1`/`NUM_CADASTRE1` (jusqu'à 7 parcelles), `NB_LGT_TOT_CREES`, `SURF_HAB_CREEE`,
`NATURE_PROJET_DECLAREE`, `DENOM_DEM`/`SIREN_DEM` (demandeur personne morale). **Les accents sont
doublement encodés** : décoder le texte en `latin-1` puis en `utf-8`. Sitadel ne publie que les
autorisations, jamais les refus. À la parcelle, c'est un fait ; à la commune, c'est un contexte
(dynamique de permis) qui ne départage jamais deux parcelles.

### Procédures du PLU — API ALN (testé le 22/12/2026, 78158)
`GET https://api-aln.datahub.din.developpement-durable.gouv.fr/urbanisme/v1/plan/<insee>` →
`data.code_etat.plan_libelle_code_etat_complet` (« PLU approuvé - aucune procédure en cours »),
`data.procedures[]` (type, statut, dates de prescription, d'arrêt, d'approbation, caractère
exécutoire ; source SUDOCUH). Documentation : `/openapi.json`, aucune clé. Une révision prescrite
change un bilan : le règlement lu sur le GPU peut ne plus être celui qui s'appliquera à la demande.
**Limite constatée le 22/12/2026 : l'ALN n'est pas à jour.** À 78158 elle donne un PLU approuvé en 2005
et « aucune procédure en cours », alors que le GPU porte un PLU approuvé le 19/12/2024
(`idurba` `78158_PLU_20241219`, API Carto `zone-urba`). Règle : **la date du document GPU fait foi** ;
l'ALN sert à repérer une procédure en cours et se lit toujours à côté du document GPU.

### Avis BOAMP « plan local d'urbanisme » (testé le 22/12/2026, département 78)
`GET https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/records?where="plan local d'urbanisme" AND code_departement="<dép>"&order_by=dateparution desc&limit=20`
(encoder l'URL). Champs : `dateparution`, `nomacheteur`, `objet`, `nature_libelle`, `urlavis`.
Testé : 97 avis dans les Yvelines ; le dernier (10/12/2026) : une commune cherche une AMO pour
réviser son PLU. C'est un signal de territoire, à relier à l'API ALN, jamais une règle d'urbanisme.

Testée le 22/12/2026, **échec** : l'open data des décisions de la justice administrative
(`opendata.justice-administrative.fr`, refus de permis contestés devant le tribunal administratif)
est une application de recherche sans point d'entrée public identifié. Pas de procédure écrite ; piste :
la recherche de décisions de justice du connecteur Pappers, non testée.

## Sourcing — signaux publics d'une vente probable (`sourcing.md`)
| Donnée | Source | Accès |
|---|---|---|
| Procédures collectives, dissolutions, radiations | API BODACC (DILA), voir ci-dessous | filtrer par département et par nature d'annonce |
| **Croisement BODACC × parcelles des personnes morales** (quelle parcelle détient la société en difficulté ?) | BODACC (`registre` = SIREN) et fichier des parcelles des personnes morales (DGFiP, `6900772ca5c4fa6c5687b3bd`, colonne SIREN) | joindre sur le SIREN à 9 chiffres, sans espace ; procédure dans `sourcing.md` (scan de gisement) |
| Biens immobiliers issus de successions vacantes, vendus par le curateur (appel d'offres, enchères, gré à gré) | Cessions immobilières de l'État | `https://cessions.immobilier-etat.gouv.fr/` (vérifié le 26/11/2026 via impots.gouv.fr) |
| Copropriétés immatriculées : lots, syndic, procédures, impayés | Registre national d'immatriculation des copropriétés (ANAH) | `62da71c068871f4c54258c7c` |
| Mêmes données agrégées (Coproff) | ANAH | `68c8103f65789f729ee0c3c1` |
| Logements vacants du parc privé par commune, par ancienneté (2020–2026) | LOVAC (ministère de la Transition écologique) | `61816c6e23197bb34835228e` — maille commune seulement ; la donnée à l'adresse est réservée aux collectivités |
| Permis de construire, d'aménager, de démolir | Sitadel, base nationale du SDES (voir « Territoire ») | par commune, avec section et numéro cadastral (testé le 22/12/2026) |
| Ventes judiciaires, adjudications | annonces légales, affichage au tribunal judiciaire, sites des ventes aux enchères des barreaux | pas d'API publique ; relevé manuel |

## Sociétés (SCI, marchands, agences)
| Donnée | Source | Accès |
|---|---|---|
| Identité d'une société, dirigeants publiés, siège, date de création | API Recherche d'entreprises (DINUM) | `https://recherche-entreprises.api.gouv.fr` |
| Mandats d'un dirigeant (le vendeur d'une acquisition envisagée, `contrepartie.md`) | API Recherche d'entreprises, recherche par personne | voir ci-dessous |
| Annonces légales : cessions, dissolutions, procédures collectives | API BODACC (DILA) | `https://bodacc-datadila.opendatasoft.com/api/explore/v2.0` |
| Répertoire Sirene | API Sirene (Insee, compte requis) | `https://api.insee.fr/api-sirene/3.11` |
| **Comptes annuels déposés, actes (statuts, PV), informations RNE** | **API RNE (INPI)**, compte gratuit requis | voir ci-dessous |
| Mêmes données agrégées, cartographie des liens, ratios, parcelles (ventes, permis, PLU, copropriété) | Pappers, connecteur de l'utilisateur, **payant à l'appel** | optionnel ; règles d'usage dans `contrepartie.md` (par SIREN ou par parcelle, jamais par propriétaire personne physique) |

### Mandats d'un dirigeant — API Recherche d'entreprises (testée le 24/11/2026, sans compte)
Pour la **contrepartie d'une acquisition envisagée** seulement (`contrepartie.md`), jamais pour
quelqu'un d'autre. Le nom vient des pièces de la vente.
`GET https://recherche-entreprises.api.gouv.fr/search?nom_personne=<NOM>&prenoms_personne=<Prénom>&type_personne=dirigeant`
→ les sociétés où une personne de ce nom est dirigeante ; pour chacune, `dirigeants[]` donne nom,
prénoms, **année de naissance**, qualité. Paginer avec `page` et `per_page` si `total_results`
dépasse la page. Si les pièces donnent la date de naissance (l'acte et l'avant-contrat la portent),
filtrer dès la requête : `date_naissance_personne_min` et `date_naissance_personne_max` (paramètres
de la spécification OpenAPI de l'API, lue le 24/11/2026). **Contrôle d'homonymie** : ne garder que
les sociétés où la naissance concorde, puis confirmer par le mois (RNE) ou la commune (pièces) ; une
société non confirmée s'écrit « non attribuée ». Ensuite, par SIREN : BODACC (procédures,
cessions), RNE (comptes, actes). Le résultat reste dans le dossier.

### Comptes annuels et actes — API RNE de l'INPI (testée le 18/11/2026)
C'est la source primaire : le dépôt légal lui-même. Elle ferme le principal manque de `/actif` et
de `/succession` (les comptes d'une société, les statuts d'une SCI). Elle demande un compte, que
chaque utilisateur ouvre pour lui ; **aucun identifiant n'est dans Arpent**.

**Ouvrir l'accès (trois minutes, accès immédiat le 18/11/2026)** : compte sur `data.inpi.fr`, puis
espace personnel → **« Mes accès API / SFTP »** → « Accès APIs RNE » → formulaire « Demande de
données RNE » (`https://data.inpi.fr/demande-de-donnees-rne`) : mode d'accès **API**, bases
**Informations des entreprises**, **Comptes annuels**, **Actes**, licence acceptée. Description du projet : usage, requêtes unitaires par SIREN, pas de téléchargement de
masse, aucun fichier sur des personnes physiques.

**Identifiants sur la machine de l'utilisateur**, jamais dans un fichier du projet : deux variables
d'environnement, `INPI_RNE_USER` (l'email du compte) et `INPI_RNE_PASSWORD`. Conseil : un mot de
passe propre à ce compte, pas un mot de passe réutilisé, car une variable d'environnement est
lisible par les programmes de la session. **Sans ces deux variables, Arpent ne tente rien** : il
écrit « comptes non consultés (pas d'accès INPI) » et demande les liasses à l'humain.

**Appels** (base `https://registre-national-entreprises.inpi.fr/api`) :
1. `POST /sso/login`, corps JSON `{"username": …, "password": …}` → `token` (valable pour la
   session ; le redemander en cas de 401). En-tête ensuite : `Authorization: Bearer <token>`.
2. `GET /companies/{siren}/attachments` → trois listes : `actes` (PDF : statuts, PV, liste des
   souscripteurs…), `bilans` (PDF des comptes), `bilansSaisis` (comptes en données). Chaque entrée :
   `id`, `dateCloture`, `dateDepot`, `typeBilan` (C complet, S simplifié, K consolidé),
   `confidentiality`. Une liste vide ou absente = **« aucun compte déposé à ce jour »** (cas vérifié
   sur une SARL créée en 2025) ; ce n'est pas une anomalie, c'est une information.
3. `GET /bilans-saisis/{id}` → `bilanSaisi.bilan.identite` (SIREN, clôture N et N−1, durée, code
   activité, devise, code confidentialité) et `bilanSaisi.bilan.detail.pages[].liasses[]`, chaque
   ligne = `code` de la liasse fiscale + colonnes `m1`…`m4`.
4. `GET /bilans/{id}/download` → le PDF des comptes, quand les données saisies manquent.

Les actes (`actes[].id`) sont très souvent des **scans** (statuts signés photographiés) : sans outil
de reconnaissance de texte, Arpent écrit « acte téléchargé, à relire à la main » et ne devine pas
son contenu (date de clôture, clauses d'agrément).

**Lire les liasses** : les codes sont ceux des formulaires Cerfa 2050 à 2053 (régime réel normal) ou
2033 (simplifié). Montants : chaînes de 15 caractères, en euros, sans décimale, signe « - » en tête
pour les négatifs (`000056232000000` = 56 232 000 000 €). Colonnes : page bilan actif, `m1` brut N,
`m2` amortissements, `m3` net N, `m4` net N−1 ; page passif, `m1` N, `m2` N−1 ; compte de résultat,
`m3` N, `m4` N−1 (`m1`/`m2` France/export sur les lignes de ventes). Codes utiles pour un bilan
d'acquisition (à confirmer sur la notice Cerfa de l'exercice, et citer le code utilisé) :
`FL` chiffre d'affaires net, `GG` résultat d'exploitation, `HN` résultat de l'exercice, `DL` total
des capitaux propres, `EC` total des dettes, `DU` emprunts auprès des établissements de crédit,
`DX` dettes fournisseurs, `DY` dettes fiscales et sociales, `CF` disponibilités, `BT` stock de
marchandises (net), `CO` total de l'actif. Un code absent de la liasse = « non renseigné », pas zéro.

**Limites** : comptes non confidentiels seulement (une petite société peut avoir opté pour la
confidentialité du compte de résultat : l'écrire) ; dépôts depuis 2017 ; quota 10 000 appels par
jour ; licence INPI : pas de rediffusion en masse, retirer tout document marqué `deleted: true`.
Dans l'app Claude sans outil shell, Arpent ne peut pas appeler cette API : il le dit et demande les
comptes à l'humain.

### Marques, brevets, dessins et modèles — API PI de l'INPI (testée le 18/11/2026)
Sert à une vérification précise dans `/actif` et `/succession` : **les marques, brevets ou modèles
exploités par la société sont-ils déposés à son nom ?** Cas vérifié le 18/11/2026 : SIREN
441 639 465 (Renault SA, holding) → 0 marque française ; SIREN 780 129 987 (Renault s.a.s.,
exploitation) → 1 216 marques. Acheter les parts de la mauvaise entité, c'est acheter sans la marque.

**Ouvrir l'accès** : même compte `data.inpi.fr`, « Mes accès API / SFTP » → « Accès APIs PI » →
formulaire : mode **API**, bases marques, brevets, dessins et modèles, licence. L'accès est accordé
tout de suite, **mais la passerelle PI est un autre système** : un email « Activation de votre
compte APIs diffusion PI » (expéditeur `nepasrepondre@inpi.fr`) arrive dans la minute, avec un lien
`api-gateway.inpi.fr/account/reset/finish?key=…`. La page se présente comme une réinitialisation de
mot de passe : c'est là qu'on le **définit**, le même que data.inpi.fr pour garder les deux variables
`INPI_RNE_USER` / `INPI_RNE_PASSWORD`. Tant que ce n'est pas fait, le login renvoie 401. Contact
INPI pour ces accès : licences@inpi.fr.

**Appels** (base `https://api-gateway.inpi.fr`), avec gestion de cookies :
1. `GET /services/uaa/api/authenticate` → répond 401, c'est normal : il pose le cookie `XSRF-TOKEN`.
2. `POST /auth/login`, corps `{"username", "password", "rememberMe": true}`, en-tête
   `X-XSRF-TOKEN` = valeur du cookie → 200 et cookies `access_token`, `refresh_token`.
3. Chaque appel suivant renvoie les cookies de session et un en-tête `X-XSRF-TOKEN` **relu dans le
   cookie à chaque appel** (il change à chaque réponse ; un jeton figé donne 403).
4. Recherche : `POST /services/apidiffusion/api/marques/search` (ou `brevets/search`,
   `modeles/search`), `Accept: application/json`, corps
   `{"collections":["FR"],"query":"[ApplicantIdentifier=<SIREN>]","fields":["ApplicationNumber","Mark","MarkCurrentStatusCode","DEPOSANT"],"size":20}`.
   Réponse : `metadata.count` (nombre total) et `results[].fields[]` (nom/valeur). Pour les brevets,
   le SIREN se cherche avec `DESI` (déposant) ou `TISI` (titulaire) ; pour les modèles,
   `ApplicantIdentifier`. Marques en vigueur seulement : ajouter `ET [ExpiryDate=AAAAMMJJ:99991231]`.
   Notice complète d'un titre : `GET /services/apidiffusion/api/marques/notice/FR<numéro>` (XML).

**Limites** : `ApplicantIdentifier` ne couvre que les titres **français** (collection FR) ; les
marques de l'UE et internationales se cherchent par nom (`DEPOSANT`), moins fiable. Seule la
recherche de marques par SIREN a été testée ; brevets et modèles suivent la même doc (v1.0 du
11/10/2021) mais n'ont pas été vérifiés : le dire si on s'en sert. Quotas non chiffrés par l'INPI.

**Alternatives privées** (Pappers, Infogreffe/DataInfogreffe, Societe.com) : mêmes données,
confort en plus, payantes au-delà d'un palier. Si un connecteur de ce type est chargé dans la
session, Arpent peut s'en servir et cite alors le revendeur comme source, avec la date.
