# Journal des versions — Arpent

## 0.13.0 — 22 décembre 2026 — scan de gisement, marché et territoire
- **Sources** (`sources.md`), testées le 22/12 sur 78158 : zonage A bis / A / B1 / B2 / C (API
  tabulaire), consommation d'espaces NAF 2011-2025 (Cerema, API tabulaire), répartition des
  étiquettes DPE par commune (API ADEME), équipements Insee BPE (API Melodi, sans clé), contours
  IRIS ; FUSAC localisé (fichiers Cerema, lecture non testée) ; zone et règlement à l'adresse par
  l'API Carto GPU ; croisement BODACC × parcelles des personnes morales sur le SIREN. **Correction** :
  l'API ALN n'est pas à jour, la date du document GPU fait foi.
- **Sourcing** (`sourcing.md`) : le scan de gisement, version marchand de biens : entrée (commune,
  IRIS, adresse et rayon), sept signaux par parcelle avec source et étiquette, tri A/B/C lisible sans
  score caché, agrégats communaux en contexte seulement, veille PLU hebdomadaire, interdits
  inchangés (jamais une personne physique).
- **Marché** (`marche.md`) : rareté du foncier (ZAN) et état du parc (DPE, vacance) comme signaux
  structurels. **Territoire** (`territoire.md`) : tension et fiscalité (zonage ABC), équipements.
- **Fiche-bien** (`fiche-bien.md`) : le règlement de zone lu à l'adresse, cité page par page, rangé
  dans le dossier de l'opération.
- **Actif** (`actif.md`) : piste notée, non développée : radar des sociétés rentables en déclin.

## 0.12.0 — 22 décembre 2026 — potentiel résiduel et sorties d'une acquisition
- **Sources** (`sources.md`), six ajouts testés le 22/12 sur 78158, procédures écrites : Référentiel
  National des Bâtiments (bâtiments d'une parcelle, contour, liens BDNB), LiDAR HD MNH (hauteur du
  bâti, niveaux estimés), emprises de construction du PCI, Sitadel national (permis par commune avec
  section et numéro cadastral), API ALN (procédures en cours sur le PLU), BOAMP (marchés « plan local
  d'urbanisme »). Une source testée en échec et notée comme telle (décisions de la justice
  administrative).
- **Sourcing** (`sourcing.md`) : niveau de fiabilité sur chaque fiche radar (élevé, moyen, faible) ;
  les agrégats communaux ne départagent jamais deux parcelles ; méthode conservatrice.
- **Fiche habitation** (`terrain-habitation.md`, Q3) : le potentiel résiduel en trois lignes sourcées,
  autorisé moins existant, « non calculable » plutôt qu'une valeur de repli.
- **Bilan** (`marchand.md`) : les quatre sorties d'une même acquisition (revendre, diviser et vendre
  nu, diviser et construire prête à finir puis vendre achevé, agrandir) chiffrées côte à côte, régime
  de TVA posé en premier, marge nette par mois d'immobilisation comme chiffre qui tranche.
- **Construction** (`construction.md`) : TVA sur le prix total pour un immeuble achevé depuis moins
  de cinq ans, TVA récupérable sur la construction, différenciation chiffrée comme surcoût et
  argument de prix.
- **README** : la section « ce qu'il fait et ne fait pas » remonte sous les commandes.
- Inspiré du périmètre publié par un outil pour promoteurs (Fonciable, lu le 22/12/2026) ; sources
  publiques réutilisées sous licence ouverte, méthode réécrite pour le marchand de biens.

## 0.11.1 — 17 décembre 2026 — comparables : ventes mixtes et doublons
- **Estimation** (`estimation.md`) : la règle « exactement un logement » laissait passer un acte
  logement + commerce, dont le prix global aurait été divisé par la seule surface du logement.
  Règle réécrite : dédupliquer les lignes d'un même bien avant de compter, un seul bien principal
  du type cherché (dépendances incluses dans le prix, pas dans la surface), tout second bien
  principal écarte l'acte, jamais de ventilation au prorata, ventes mixtes affichées à part,
  motifs d'exclusion distincts, cinq cas de référence sur données fictives.
- **Sources** (`sources.md`) : ordre des traitements fixé, grouper → dédupliquer → qualifier →
  filtrer. Relecture extérieure (assistant tiers d'Alexandre), vérifiée sur le dépôt.

## 0.11.0 — 3 décembre 2026 — la préemption
- **Préemption** (`SKILL.md`, `marchand.md`, `fiche-bien.md`) : contrôlée avant l'offre comme les
  autres risques (zone de préemption, emplacement réservé, OAP, projet communal à confirmer en
  mairie) ; et si la commune préempte, Arpent prépare le dossier chiffré à lui présenter : coût réel
  de libération du sol contre valeur du terrain nu (DVF). L'argument se chiffre au cas par cas ; les
  recours restent au notaire ou à l'avocat. Idée venue du retour d'un marchand de biens, décembre 2026.

## 0.10.0 — 26 novembre 2026 — le radar
- **Nouveau module `/sourcing`** (`references/sourcing.md`) : radar hebdomadaire des biens qui vont
  probablement se vendre avant l'annonce, dans une zone, à partir de signaux publics (procédures
  collectives, successions vacantes vendues par l'État, adjudications, permis dormants, copropriétés
  fragiles, annonces qui durent, vacance). Fiches A/B/C, action proposée, enchaînement
  `/fiche-bien` → `/contrepartie` → `/bilan`. Sans pièce publiée, jamais A.
- Même règle que la contrepartie : le radar part du bien ou de la société, jamais d'une personne ;
  pas d'extraction automatique des portails, pas de données réservées aux collectivités.
- `sources.md` : section « Sourcing » (cessions de l'État, registre des copropriétés, LOVAC, Sitadel).

## 0.9.2 — 24 novembre 2026 — leçons du premier test réel
- **Nantissement des parts d'une SCI** : invisible sur l'état hypothécaire, publié au greffe ; à
  demander en même temps que l'état hypothécaire dès qu'un financement est évoqué. Pour une SCI, un
  A demande désormais les deux pièces. Le test avait montré qu'un état hypothécaire vierge aurait
  conduit à un faux A.
- **Piste étrangère** : une banque étrangère dans les pièces ou un domicile déclaré à l'étranger
  suffit à ouvrir les registres des sociétés du pays.
- **Dettes supérieures au prix maximal** : le dire, la chance d'aboutir dépend alors des créanciers.

## 0.9.1 — 24 novembre 2026
- **Vendeur SCI** : son gérant et ses associés publiés sont la contrepartie économique (ils décident
  de la vente et, dans une société civile, répondent indéfiniment des dettes sociales à proportion
  de leurs parts, C. civ. art. 1857) ; on leur applique la règle du vendeur personne physique et
  l'on note qui détient la majorité. Restent hors champ les coassociés du vendeur dans ses autres
  sociétés. La 0.9.0 excluait, à tort, les associés de la SCI venderesse : relevé avant le premier
  test réel.

## 0.9.0 — 24 novembre 2026 — la position du vendeur
- **Nouveau module `contrepartie.md` et commande `/contrepartie`** : la position du vendeur côté
  acheteur (urgence, solvabilité, leviers), établie par les pièces publiques et non par ce qu'il dit.
  Point d'entrée : le vendeur nommé dans les pièces de la vente ; ses mandats et participations
  publiés (API Recherche d'entreprises, recherche par personne, testée), puis BODACC, comptes RNE par
  SIREN, état hypothécaire, registres européens (Luxembourg, Suisse, Belgique, Royaume-Uni,
  Allemagne ; poursuites suisses sur intérêt rendu vraisemblable, à valider). Homonymie écartée par
  la date ou l'année de naissance et la commune ; une société non attribuée ne compte pas.
- **Question V**, commune aux six fiches de terrain : A aucune contrainte, B indices sans pièce,
  C contrainte établie par pièce, D vente forcée. Sans pièce, jamais C ni D ; non recherchée, « V non
  établie » et l'on négocie comme en A. Hors du tableau à rebours : **le prix d'achat maximal ne
  bouge jamais**, seuls l'offre d'ouverture, le calendrier et les conditions changent. Proposée à la
  fin de `/bilan` et `/actif`, jamais lancée par défaut.
- **Règle 4 réécrite** : « la contrepartie, oui ; la vie privée, jamais ». Hors champ : vie privée,
  personnes non parties à la vente, registres à accès restreint (bénéficiaires effectifs), contact
  sous prétexte, conservation au-delà du dossier. DVF ne sert toujours jamais à identifier qui que
  ce soit. Mis à jour : SKILL.md, `fiche-bien.md`, `actif.md`, `succession.md`, `vendeur.md`,
  `sources.md`, README (FR/EN), PRIVACY.
- **Limites légales de la négociation** (`reglementation.md`, `contrepartie.md`) : lésion des 7/12,
  abus de l'état de dépendance (C. civ. 1143), devoir d'information et dol (1112-1, 1137 : taire son
  estimation n'est pas un dol, affirmer un fait faux l'est), mandataire du vendeur lié à l'acheteur,
  RGPD (intérêt légitime, données minimales). À valider avec l'avocat.
- **Pappers, optionnel et payant** : usages autorisés (par SIREN ou par parcelle, champs explicites)
  et interdits (parcelles par propriétaire personne physique, bénéficiaires effectifs, contrôle
  PPE et sanctions, emails et LinkedIn, adresses des dirigeants). Arpent part des sources gratuites.
- Née d'un cas réel : un vendeur « pas pressé » selon ses propos, que les registres publics
  décrivent autrement.

## 0.8.3 — 20 novembre 2026
- **Pièces visuelles** : toute photo ou plan disponible est exploité, y compris à l'intérieur d'un PDF,
  d'un Word, d'une annonce ou d'une page web (rendre les pages en images si l'outil n'extrait que le
  texte). Observation écrite « vu sur photo (source, date) », valeur d'indication : hypothèse étayée,
  jamais pièce vérifiée ni expertise ; peut dégrader une réponse de fiche, jamais l'améliorer ; ce qui
  n'est pas photographié s'écrit « non vu ». Règle dans `terrain-regles.md`, rappel dans SKILL.md et
  dans les commandes `bilan`, `fiche-bien`, `estimer`, `actif`. Née d'un cas réel : un dossier de
  diagnostic et une expertise en PDF lus sans leurs photos.

## 0.8.2 — 20 novembre 2026
- Aperçu et présentation : Arpent dit d'abord **pour qui** il est — les marchands de biens, et tous
  ceux qui cherchent, achètent et revendent avec la même méthode (investisseurs, agents immobiliers,
  apporteurs d'affaires, ceux qui travaillent avec un marchand de biens). Même phrase dans
  `marketplace.json` (l'aperçu du panneau Cowork), `plugin.json`, le README (FR/EN) et le SKILL.md.

## 0.8.1 — 19 novembre 2026
- Livrables : tout résultat à conserver ou transmettre sort **en Markdown (source, pour l'humain et
  l'IA) et en PDF (envoi)**, Word seulement si un tiers doit modifier ; nommage des fichiers.

## 0.8.0 — 19 novembre 2026 — les six fiches de terrain
- Trois nouvelles fiches dictées par le marchand : `terrain-vehicules.md` (liquidité du modèle,
  historique, état réel, configuration, cessibilité et import, canal, durée, stress test),
  `terrain-oeuvres.md` (marché secondaire pour ce type d'œuvre, représentativité, conservation,
  circulation et biens culturels, canal et net vendeur, solidité du prix, détention, net en scénario
  défavorable), `terrain-bateaux.md` (marché, état au-delà de l'apparence, obsolescence, juridique et
  TVA historique, garde et déplacement, coûts de détention, commercialisation, stress test à six mois).
- `terrain-regles.md`, règles communes aux six classes : une information manquante n'est jamais un A ;
  un défaut chiffrable réduit le prix et modifie frais, imprévus ou délai ; un blocage non résolu
  suspend l'engagement, une baisse de prix ne le supprime pas ; le GO se conditionne à la marge en
  euros, à la liquidité et à la trésorerie. **Quatre verdicts** : GO, À SÉCURISER / RENÉGOCIER,
  **NO GO en l'état** (réexaminable après pièce, expertise ou régularisation), **NO GO définitif**.
  Chaque question doit modifier une variable du tableau à rebours ou produire un blocage, sinon elle
  sort de la fiche.
- Les trois premières fiches et `/bilan`, `/actif` renvoient aux règles communes.

## 0.7.2 — 19 novembre 2026 — fiche de terrain, classe 3 : parts de société et fonds de commerce
- Nouvelle fiche `references/terrain-parts-fonds.md`, dictée par le marchand : fonds ≠ parts (tableau),
  trois valeurs à ne pas confondre (comptable, exploitation, revente), huit questions d'avant-signature
  (périmètre transféré, rentabilité reproductible, trésorerie à financer, continuité dès le lendemain,
  équipe et engagements sociaux, investissements de maintien, garanties mobilisables, sortie et
  durée), et pour chaque réponse défavorable **le levier** : baisse de prix, provision, garantie,
  délai, ou impossible.
- Règle nouvelle, appliquée aussi dans `actif.md` : **le risque inconnu ne se provisionne pas** pour
  faire passer l'opération ; il s'écrit « manquant » et appelle l'audit ou l'abandon. Fin de l'aléa
  forfaitaire « comptes non vus » sur les parts et les fonds.
- `/actif` lit la fiche quand ses réponses sont dans le message.

## 0.7.1 — 19 novembre 2026 — fiche de terrain, classe 2 : commerces et bureaux
- Nouvelle fiche `references/terrain-commerces-bureaux.md`, dictée par le marchand : commerce et
  bureau lus séparément (ce qui fait la valeur, ce qu'on regarde sur place, contraintes propres,
  ce que le public donne), huit questions avec **effets chiffrés** (décotes bornées, délais, imprévus),
  deux valeurs de sortie (utilisateur sur ventes signées / investisseur = revenu net ÷ rendement),
  tableau à rebours à deux colonnes, grille de décision, les trois pièges (décote ≠ opportunité,
  loyer artificiel, transformation spéculative). Pas de score additionné : des paramètres.
- Classe 1 : Q8 se donne en euros (la lettre se déduit du calcul) ; décote Q6 = C bornée à 5–10 %.
- `reglementation.md` : la lésion s'apprécie sur la valeur du bien dans son état, pas rénové (vu
  au test du 19/11).

## 0.7.0 — 19 novembre 2026 — fiche de terrain, classe 1 : habitation
- Nouvelle fiche `references/terrain-habitation.md`, **dictée par le marchand de biens** : huit
  questions (prix de sortie, état et travaux, configuration, obstacles juridiques, occupation,
  défauts à la revente, calendrier jusqu'à l'encaissement, marge et capital), réponses A à D et ce
  que chacune change dans le calcul.
- Quatre étiquettes obligatoires sur chaque ligne d'un bilan : **pièce vérifiée / déclaré /
  hypothèse / manquant**. Une date de visite ne transforme pas une déclaration en fait.
- Tableau à rebours opérationnel (revente HT, TVA traitée à part, scénarios central et prudent,
  capital immobilisé) et **grille de décision** GO / À SÉCURISER-RENÉGOCIER / NO GO : première
  réponse bloquante, jamais de moyenne. La marge se définit en euros ; la cible 5–15 % devient un
  contrôle.
- `/bilan` lit la fiche si elle est dans le message, sinon termine par les questions sans réponse.
- `sources.md` : conseil d'installation de pyarrow quand il manque (vu au test du 19/11).

## 0.6.1 — 19 novembre 2026
- **BDNB testée** : l'API Open ne demande ni compte ni clé (10 000 appels/mois/IP). Géocodage puis
  données par clé BAN ; champs utiles et limites de couverture documentés sur deux adresses réelles.
  La 0.6.0 disait « compte gratuit requis » : c'était faux, corrigé.

## 0.6.0 — 19 novembre 2026 — « le bâti et son environnement »
Issue de la revue de 38 « sites pratiques » d'un architecte : 5 sources publiques retenues, les
autres écartées ou renvoyées au professionnel (`fiche-bien.md`, colonne « où chercher »).
- `/fiche-bien` réorganisé en six thèmes : parcelle et propriété, bâti, contraintes, environnement,
  projets, prix. Verdict en tête ; chaque donnée absente dit où la chercher.
- **Servitudes AC1 / AC4** (abords de monuments, sites patrimoniaux) lues sur l'API Carto GPU —
  testé : le centre du Chesnay-Rocquencourt est dans les abords du Domaine de Versailles.
- **Fibre** (ARCEP, commune et immeuble) — testé : 98 % des locaux éligibles à 78158.
- **Antennes relais** (ANFR, supports avec hauteur et coordonnées) — testé : 30 supports à 78158.
- **Propriétaires personnes morales** (DGFiP, version unifiée parquet) — testé : 972 parcelles à
  78158. Jamais de recherche sur une personne physique (règle 4).
- **BDNB** (bâti : année, matériaux, hauteur) : accès documenté (API, compte gratuit, 10 000
  appels/mois, variable `BDNB_API_KEY`), **appels non testés** faute de compte ; sans accès, repli sur
  les DPE ADEME et « bâti : non documenté ».
- `vendeur.md` : lecture de l'historique d'une annonce (outil du professionnel, prix affichés,
  « déclaré »).

## 0.5.3 — 19 novembre 2026
- Description du plugin dans `marketplace.json` mise à jour (marché, actifs, INPI) : c'est elle que
  l'app Claude affiche dans la liste des plug-ins.

## 0.5.2 — 18 novembre 2026
- README bilingue (français, puis anglais complet) et lien vers la fiche de réutilisation
  data.gouv.fr (9 jeux de données rattachés).

## 0.5.1 — 18 novembre 2026
- Procédure d'activation de la passerelle PI précisée d'après l'email reçu (intitulé, expéditeur,
  page « réinitialisation » qui sert à définir le mot de passe, contact INPI).

## 0.5.0 — 18 novembre 2026
- **Marques, brevets, dessins et modèles : API PI de l'INPI** (`references/sources.md`), testée le
  18/11/2026 : recherche des marques françaises par SIREN du titulaire. Cas vérifié : la holding
  Renault SA n'a aucune marque, Renault s.a.s. en a 1 216. Nouvelle ligne « tue l'opération » dans
  `/actif` : titres exploités mais déposés au nom du dirigeant ou d'une autre entité. Même compte
  INPI, mais passerelle distincte avec son email d'activation ; procédure et pièges (jeton XSRF à
  relire à chaque appel) documentés. Brevets et modèles non testés, dit tel quel.
- Leçons du premier bilan réel avec l'API RNE (garage, Yvelines) : chemin « Mes accès API / SFTP »,
  actes souvent scannés (« à relire à la main »), service public injoignable → « non vérifié ».

## 0.4.0 — 18 novembre 2026
- **Comptes annuels et actes déposés : API RNE de l'INPI** (`references/sources.md`), testée le
  18/11/2026 sur une SARL de 2025 (aucun compte : l'API le dit) et sur un grand groupe (bilans saisis
  2024 et 2025 lus ligne à ligne). Source primaire, gratuite, compte ouvert par chaque utilisateur en
  trois minutes ; **aucun identifiant dans Arpent**, deux variables d'environnement sur la machine.
  Sans accès, Arpent écrit « comptes non consultés » et demande les liasses. Structure des bilans
  saisis et codes de liasse utiles documentés.
- `/actif` et la fiche sociétés renvoient à cette source pour les trois derniers exercices.

## 0.3.1 — 18 novembre 2026
Corrections après le premier test réel de `/actif` (SARL de négoce automobile, Yvelines) :
- Chaque ligne fiscale ou financière du tableau à rebours écrit sa **formule** (base × taux =
  montant) ; la base de la plus-value imposable est écrite en clair. Un montant qui ne se recalcule
  pas à partir du tableau est une erreur.
- Parts de société : le prix des parts additionne actif net corrigé et valeur du fonds **seulement si**
  le fonds n'est pas déjà au bilan (fonds acheté = immobilisation incorporelle à retirer avant).
- `/actif` : le verdict en une ligne vient en premier, comme pour les autres commandes.

## 0.3.0 — 18 novembre 2026
- **Nouveau module `/actif`** (`references/actif.md`) : le marchand de biens, c'est l'intention de
  revendre, pas la nature du bien. Même méthode à rebours que `/bilan`, appliquée aux parts de
  société et fonds de commerce, véhicules de collection, œuvres et objets, bateaux : sources de prix
  **réalisés** (enchères, cessions publiées, jamais des prix demandés), frais et fiscalité par classe
  (régime de la marge, droit de suite, taxe forfaitaire, droits d'enregistrement — tous « à valider »),
  ce qui tue l'opération. Rappel : garder l'actif au lieu de le revendre change le régime.
- Les prix de référence hors immobilier ne sont pas sur data.gouv : Arpent les lit avec l'outil web
  (résultats d'enchères cités avec maison, date et lot) ou écrit « non consulté ».

## 0.2.0 — 17 novembre 2026
- **Nouveau module `/marche`** (`references/marche.md`) : lecture du marché d'un territoire —
  acheteurs / équilibré / vendeurs — à partir du taux des crédits, des volumes, de l'indice de prix
  à qualité constante (Fonciris, sur DVF), des indices Notaires-Insee et de l'accessibilité. Chaque
  chiffre daté, la colonne « ce qui invaliderait la lecture » obligatoire, **jamais de prévision
  chiffrée**. Exemple vérifié sur les Yvelines. Branché sur `/bilan` : la lecture durcit ou
  assouplit l'hypothèse de revente.
- Deux jeux ajoutés à `sources.md` : indice Fonciris (`6ace116d…`) et accessibilité Terralyse
  (`6aa01497…`). Vérifié : les séries de taux et Notaires-Insee ne sont pas sur data.gouv.

## 0.1.1 — 17 novembre 2026
Corrections issues du premier test réel (Le Chesnay-Rocquencourt, 78158) :
- **Emploi** : la grille d'attractivité mesure l'emploi *au lieu de travail* et l'indice de
  concentration de l'emploi, plus seulement les actifs résidents. Deux jeux de données vérifiés
  ajoutés à `sources.md`.
- **Grands équipements** : nouveau critère (centre commercial régional, hôpital, campus…) avec la
  requête Sirene qui fait sortir les grands employeurs d'une commune, et sa limite (effectif de
  l'unité légale, pas de l'établissement).
- **Vendeur** : nouvelle fiche `vendeur.md` — prix affiché ≠ prix de marché, décalage compromis →
  acte, qualification A/B/C, mandat exclusif, bien surexposé.
- **DVF** : procédure d'extraction testée (fichier national par année, filtre par commune), règles
  de nettoyage écrites pour que deux calculs donnent le même chiffre, interdiction de parler de
  « tendance » sous l'écart interquartile.

## 0.1.0 — 17 novembre 2026
Première version : connecteur data.gouv.fr + skill métier (bilan de marchand de biens, estimation
DVF, fiche d'un bien, attractivité d'une commune, construction prête à finir, succession) et
garde-fous réglementaires français. Cinq commandes : `/bilan`, `/estimer`, `/fiche-bien`,
`/ville`, `/succession`.
