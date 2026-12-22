# Actif à revendre — le marchand de biens au-delà de l'immobilier

## Le principe (doctrine de la maison, 18/11/2026)
Le marchand de biens, c'est **l'intention de revendre**, pas la nature du bien. Parts de société,
fonds de commerce, voiture de collection, œuvre d'art, bateau, matériel : tout s'achète pour être
revendu, avec la même discipline que pour un immeuble. Deux conséquences :
- **La méthode est la même** : on part du prix de revente et on remonte au prix d'achat maximal
  (`marchand.md`). Ce qui change, ce sont les sources de prix, les frais et les garde-fous.
- **Garder change tout.** Un actif acheté pour être revendu et finalement conservé sort de l'activité
  commerciale et tombe dans un autre régime (immobilisation, plus-value, patrimoine). Avant de garder,
  on le dit à l'expert-comptable : ce n'est jamais neutre.

Règles d'Arpent inchangées : chiffres sourcés et datés, l'humain décide, le droit se valide chez un
professionnel, la contrepartie se vérifie dans les registres publics (`contrepartie.md`), la vie
privée jamais.

## La méthode à rebours, version actif
1. **Prix de revente prudent** : des transactions **réalisées** (résultats d'enchères, cessions
   publiées), jamais des prix demandés. Médiane des ventes comparables ; en dessous de cinq
   comparables, le dire et élargir la fenêtre de temps avant d'élargir la définition du comparable.
2. **Moins la fiscalité de la revente** selon la classe (voir plus bas, chacune « à valider »).
3. **Moins la remise en état** + aléas (10 % minimum ; 20 % quand l'état intérieur n'a pas été vu :
   mécanique, coque, restauration). Pour des **parts ou un fonds**, pas d'aléa forfaitaire sur des
   comptes non vus : un risque **inconnu** ne se provisionne pas pour faire passer l'opération, il
   s'écrit « manquant » et appelle l'audit ou l'abandon (`terrain-parts-fonds.md`).
4. **Moins les frais** : acquisition (droits d'enregistrement ou commission d'enchères, acheteur
   **et** vendeur), expertise et authentification, transport, assurance, stockage ou gardiennage
   pendant le portage, frais de vente (commission, catalogue), frais financiers.
5. **Moins la marge visée** (5 à 15 %, plancher 5 %).
6. = **Prix d'achat maximal**, à comparer au prix demandé.

Présentation : tableau ligne à ligne, origine de chaque montant (résultat d'enchère daté, devis,
hypothèse). Une hypothèse s'écrit « hypothèse ». **Chaque ligne fiscale ou financière écrit sa
formule** dans la colonne origine : « 3 % × (262 000 − 23 000) = 7 170 », « 25 % × plus-value de
98 000 = 24 500 ». Un montant qui ne se recalcule pas à partir du tableau est une erreur, pas une
prudence. La plus-value imposable se calcule sur le prix de revente retenu moins le prix d'achat
maximal moins les frais déductibles du même tableau, et cette base est écrite en clair.

**Cas des parts de société** : prix des parts = actif net corrigé **+** valeur du fonds, à une
condition : que l'actif net corrigé n'inclue pas déjà le fonds. Un fonds créé par la société n'est
pas au bilan (on l'ajoute) ; un fonds acheté y figure en immobilisation incorporelle (on le retire de
l'actif net avant d'ajouter sa valeur de marché, sinon il est compté deux fois). Le dire dans le
bilan.

## Par classe d'actif — sources, frais, ce qui tue l'opération
### Parts de société, fonds de commerce
Fiche de terrain du professionnel : **`terrain-parts-fonds.md`** (fonds ≠ parts, huit questions
d'avant-signature, levier de correction pour chaque réponse défavorable, tableau et grille).

| | |
|---|---|
| Sources de prix et d'état | comptes déposés (3 derniers exercices) : **API RNE de l'INPI** si l'utilisateur a son accès (procédure et codes de liasse dans `sources.md`), sinon demandés à l'humain ; actes déposés (statuts, PV, clauses d'agrément) par la même API ; titres de propriété industrielle au nom de la société : API PI de l'INPI (`sources.md`) ; BODACC (cessions de fonds, modifications de capital, procédures collectives) ; Sirene (établissements, effectifs par tranche) ; baux et contrats fournis par le vendeur |
| Lecture du bilan, par le Pilote | trésorerie réelle, dettes fournisseurs et fiscales, BFR, concentration des clients, engagements hors bilan, comptes courants d'associés, bail commercial (durée restante, loyer, destination) |
| Frais | droits d'enregistrement sur cession de parts ou de fonds (barèmes différents selon la nature de la société et le bien : **à valider avec le notaire ou l'avocat**) ; audit, avocat pour la garantie d'actif et de passif |
| Garde-fous | **garantie d'actif et de passif** rédigée par un avocat, jamais par Arpent ; une société à prépondérance immobilière est fiscalement traitée autrement qu'une société commerciale (**à valider**) ; le régime marchand de biens des immeubles (CGI 1115, TVA sur marge) ne se transpose pas automatiquement aux parts (**à valider**) |
| Tue l'opération | dette fiscale ou sociale non provisionnée ; bail qui expire sans droit au renouvellement ; un client > 40 % du chiffre ; procédure collective en cours (BODACC) ; dirigeant indispensable qui part ; **marque, brevet ou modèle exploités mais déposés au nom du dirigeant ou d'une autre société du groupe** (à vérifier par SIREN avec l'API PI, `sources.md`) : on achète alors des parts sans ce qui fait leur valeur |

### Véhicules de collection
Fiche de terrain : **`terrain-vehicules.md`** (liquidité, historique, état, configuration, cessibilité, canal, durée, stress test).

| | |
|---|---|
| Sources de prix | **résultats** de ventes aux enchères (Artcurial, Aguttes, Bonhams, RM Sotheby's, Osenat : résultats publiés) ; cotes spécialisées (à citer comme cote, pas comme vente) ; annonces = prix demandés, pas des comparables |
| État | expertise indépendante (carrosserie, mécanique, numéros concordants), historique d'entretien, carte grise « véhicule de collection » (conditions d'ancienneté et d'origine : **à vérifier sur le texte en vigueur**), contrôle technique |
| Frais | commission d'enchères acheteur (souvent 15 à 25 % TTC, à lire dans les conditions de la vente) et vendeur ; transport, assurance, gardiennage ; remise en état |
| Fiscalité | revente par un professionnel : régime de la **marge sur biens d'occasion** (CGI, art. 297 A) ou TVA sur le prix selon la provenance (**à valider avec l'expert-comptable**) ; véhicule importé : droits et TVA à l'import |
| Tue l'opération | provenance incertaine (gage, vol, document manquant) ; numéros non concordants ; restauration lourde non chiffrée ; marché de niche sans comparables récents |

### Œuvres d'art et objets de collection
Fiche de terrain : **`terrain-oeuvres.md`** (marché secondaire, représentativité, conservation, circulation, canal, solidité du prix, détention, net en scénario défavorable).

| | |
|---|---|
| Sources de prix | résultats d'enchères (Drouot, Artcurial, Christie's, Sotheby's ; bases Artprice/Artnet, payantes) ; une estimation de catalogue n'est pas un résultat |
| État | **provenance** documentée, certificat d'authenticité ou avis d'expert reconnu, état de conservation (restaurations), catalogue raisonné si l'artiste en a un |
| Frais | commission acheteur et vendeur, **droit de suite** dû à l'artiste ou à ses ayants droit sur les reventes par un professionnel (CPI, art. L122-8, barème dégressif : **à valider**), transport, assurance, stockage |
| Fiscalité | régime de la marge (CGI 297 A) ou TVA sur le prix ; **taxe forfaitaire sur les métaux précieux, bijoux, objets d'art et de collection** (CGI, art. 150 VI et s.) selon la qualité du vendeur ; exportation hors UE : certificat et licence pour les biens culturels (**à valider**) |
| Tue l'opération | authenticité non établie ; bien culturel soumis à restriction de sortie ; litige de provenance (spoliation) ; œuvre invendue récemment aux enchères (« ravalée ») |

### Bateaux
Fiche de terrain : **`terrain-bateaux.md`** (marché, état au-delà de l'apparence, obsolescence, situation juridique et TVA, garde et déplacement, coûts de détention, commercialisation, stress test à six mois).

| | |
|---|---|
| Sources de prix | ventes réalisées par courtiers et enchères (Domaines, ventes judiciaires) ; annonces = prix demandés |
| État | expertise maritime (coque, osmose, moteur, gréement), acte de francisation ou immatriculation, hypothèque maritime, place de port transférable ou non |
| Frais | expertise, remorquage, hivernage, place de port pendant le portage, remise en état, commission du courtier |
| Fiscalité | marge ou TVA sur le prix ; droit annuel de francisation et de navigation pendant le portage (**à valider**) |
| Tue l'opération | hypothèque non levée ; osmose ; moteur en fin de vie ; place de port non cessible |

## Ce qu'Arpent peut faire avec les données publiques
- **Sociétés** : identité, dirigeants publiés, établissements, effectifs (API Recherche d'entreprises) ;
  annonces légales (API BODACC) ; comptes annuels et actes déposés (API RNE de l'INPI, avec le compte
  de l'utilisateur ; sans accès, « comptes non consultés » et demande à l'humain). Voir `sources.md`.
- **Tout le reste** (voitures, œuvres, bateaux) : les prix de référence ne sont **pas** sur data.gouv.
  Arpent lit les résultats d'enchères avec l'outil web, cite la maison, la date et le lot ; sans outil
  web, il demande à l'humain les résultats et écrit « non consulté ».

## Jamais
- Un prix demandé comme comparable.
- Une opération sur un actif dont la provenance n'est pas établie.
- Une fiscalité affirmée sans la mention « à valider » : les régimes de la marge, du droit de suite
  et des taxes forfaitaires ont des conditions et des seuils qui changent.
- Une recherche sur la vie privée d'un vendeur, ou sur une personne qui n'est pas partie à la vente.

## Piste à creuser (notée le 22/12/2026, non développée)
Radar des sociétés à reprendre, dans l'esprit d'un investisseur américain cité par Alexandre : sociétés
encore rentables dont le chiffre d'affaires et le résultat déclinent depuis deux ou trois exercices, sur
un marché qui, lui, tient. Comprendre pourquoi elles déclinent avant de regarder le prix. Sources
publiques déjà dans `sources.md` : comptes annuels (API RNE, INPI), Recherche d'entreprises, BODACC.
À écrire comme une commande à part quand Alexandre le décide.

