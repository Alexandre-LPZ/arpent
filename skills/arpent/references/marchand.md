# Bilan d'opération — marchand de biens

## Cible de rentabilité
- **Marge nette visée : 5 à 15 %** du prix de revente. **Plancher : 5 %.** En dessous, verdict
  « hors cible », même si l'opération est jouable.
- Tous types d'opérations : appartement ou maison à rénover, immeuble à découper, terrain à diviser,
  construction neuve (voir `construction.md`). Tickets usuels : 0,5 à 2 M€, financement bancaire.

## Méthode à rebours (toujours dans cet ordre)
1. **Prix de revente** : par lots si découpe, à partir des comparables DVF (`estimation.md`), prudent
   (médiane du secteur, pas le meilleur prix).
2. **Moins la TVA sur marge** (si applicable) : TVA due ≈ (prix de vente TTC − prix d'achat) × 20/120.
3. **Moins les travaux** + **10 % d'aléas** minimum (20 % sur de l'ancien lourd).
4. **Moins les frais** : frais d'acquisition (régime marchand, voir ci-dessous), géomètre, architecte,
   diagnostics, frais financiers et de garantie sur la durée de portage, taxe foncière et charges
   pendant le portage, assurances, honoraires de commercialisation.
5. **Moins la marge visée** (5 à 15 %).
6. = **Prix d'achat maximal**. Le comparer au prix demandé : c'est l'écart qui décide.

Présenter le bilan en tableau ligne à ligne, chaque montant avec son origine (devis, estimation,
donnée publique, hypothèse). Une hypothèse s'écrit « hypothèse », jamais comme un fait.

## Les sorties d'une même acquisition (ajouté le 22/12/2026)
Quand le bien a un potentiel résiduel (`terrain-habitation.md`, Q3), un même achat a plusieurs
sorties. On ne choisit pas la plus ambitieuse ni la plus simple : on les chiffre toutes avec le même
bilan à rebours, côte à côte, et le tableau tranche.

| Sortie | Ce qu'on vend | Régime de TVA à poser en premier |
|---|---|---|
| 1. Revendre tel quel après travaux | le bien d'origine | TVA sur marge (règles maison ci-dessous) |
| 2. Diviser, vendre les lots nus | des terrains à bâtir | TVA sur marge si le terrain revendu est celui acheté ; la division change le bien : expert-comptable |
| 3. Diviser, construire prête à finir, vendre achevé | des maisons neuves (`construction.md`) | **TVA sur le prix total** : un immeuble achevé depuis moins de cinq ans se vend avec TVA à 20 % sur le prix, pas sur la marge ; frais d'acquisition réduits pour l'acheteur ; à poser avant toute autre ligne, c'est souvent ce qui inverse l'arbitrage |
| 4. Garder, agrandir ou surélever, vendre l'ensemble | le bien d'origine transformé | TVA sur marge si l'immeuble n'est pas « neuf » au sens fiscal (surélévation importante : expert-comptable) |

Pour chaque sortie, le même tableau : prix de revente (comparables DVF du bon segment : neuf pour la
sortie 3, terrains pour la 2), TVA, travaux ou construction avec aléas, frais, durée d'immobilisation,
capital engagé, marge nette, et **marge nette par mois d'immobilisation**. Puis une ligne « risque
principal » (autorisation refusée, assurabilité, marché du neuf, préemption).

Règles :
- le chiffre qui tranche est la **marge par mois de portage**, pas la marge brute ; construire ajoute
  douze à dix-huit mois (permis, purge des recours, chantier, DAACT) et la sortie 3 doit les payer ;
- une sortie dont une ligne est « non calculable » ou « non vérifiable » n'est pas comparée : elle est
  notée « à instruire », pas chiffrée au doigt mouillé ;
- la sortie 3 porte, en plus, ce que le marchand y gagne hors bilan : la référence (une maison « pas
  comme les autres », solaire, batteries, pilotage intégré) et la crédibilité pour l'opération suivante.
  Ça s'écrit en une ligne sous le tableau, ça ne s'ajoute pas à la marge ;
- le verdict GO / À SÉCURISER / NO GO s'applique à la sortie retenue ; si deux sorties se tiennent à
  moins de 10 % de marge par mois, on retient la plus courte.

## La fiche de terrain (ce que seul le professionnel sait)
Règles communes aux six classes, étiquettes et quatre verdicts (GO / À SÉCURISER / NO GO en l'état /
NO GO définitif) : **`terrain-regles.md`**, à lire avec toute fiche.
Pour une habitation à rénover et revendre, lire **`terrain-habitation.md`** : huit questions
dictées par le marchand (prix de sortie, état, configuration, obstacles, occupation, défauts,
calendrier, marge), chacune avec ses réponses A à D et ce que chacune change dans le calcul ; les
quatre étiquettes (pièce vérifiée / déclaré / hypothèse / manquant) ; le tableau à rebours
opérationnel ; et la **grille de décision** GO / À SÉCURISER / NO GO, qui s'arrête à la première
réponse bloquante et ne fait jamais de moyenne. Si le professionnel n'a pas rempli la fiche, le bilan
se termine par les questions sans réponse et ce qu'une réponse défavorable changerait. Pour un **local commercial ou un bureau**, lire **`terrain-commerces-bureaux.md`** : même
mécanique, deux lectures (commerce / bureau), deux valeurs de sortie (utilisateur / investisseur),
effets chiffrés par réponse, trois pièges. Les autres classes d'actif (`actif.md`) auront leur
fiche ; en attendant, les quatre étiquettes s'appliquent partout.

## Règles maison (fixées par le marchand, à appliquer telles quelles)
- **Division : le vendeur fait la division avant la vente.** Le marchand finance les démarches
  (géomètre, déclaration préalable ou permis d'aménager, permis de construire), puis achète le bien
  déjà divisé, autorisations obtenues. But : sécuriser l'application de la **TVA sur marge**, que
  l'administration conteste quand le bien revendu n'est plus celui acheté. Doctrine BOFiP et
  jurisprudence à vérifier avec l'expert-comptable à chaque opération : elles évoluent.
- **Pas de VEFA** : on construit, puis on vend terminé.

## Frais d'acquisition du marchand
Régime de faveur des droits de mutation en contrepartie d'un engagement de revendre dans un délai
fixé par la loi (CGI, art. 1115). Taux, délai et conséquences d'une revente tardive : **à vérifier sur
le texte en vigueur et avec le notaire** avant chaque bilan.

## Ce qui tue une opération (à contrôler avant l'offre)
- Travaux sous-estimés (structure, réseaux, amiante, plomb, termites)
- PLU ou servitudes qui interdisent la division ou la surélévation (`fiche-bien.md`)
- Risques : inondation, argiles, sols pollués (Géorisques)
- DPE F ou G sur un bien destiné à la location (calendrier d'interdiction, `reglementation.md`)
- Préemption par la commune : zone de préemption, projet communal ou OAP sur le secteur
  (`fiche-bien.md`, et confirmation en mairie avant l'offre) ; si elle préempte, le dossier chiffré
  de `SKILL.md`, section « Préemption »
- Recours des tiers sur un permis (délai de recours à purger avant de compter dessus)
- Durée de portage qui dérape : chaque mois de plus mange la marge
- Marché local qui se retourne : volumes DVF en baisse sur 12 mois
