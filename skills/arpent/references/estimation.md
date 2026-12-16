# Estimation et dossier de prix juste

## Méthode par comparables (DVF)
1. Identifier la commune (code Insee) et, si possible, la section cadastrale du bien.
2. Extraire les ventes DVF du même **type** (maison / appartement / terrain), sur **24 mois** par
   défaut, dans la commune puis, si moins de 10 ventes, dans les communes voisines.
3. Calculer le **prix au m²** de chaque vente (valeur foncière / surface réelle bâtie ; terrain : au m²
   de terrain). Écarter les ventes aberrantes (lots multiples, dépendances seules, valeurs nulles).
   Règles de nettoyage, à appliquer telles quelles pour que deux calculs donnent le même chiffre :
   - grouper les lignes par `id_mutation` (une vente = plusieurs lignes : logement, cave, parking) ;
   - garder `nature_mutation = Vente` seulement (écarter VEFA, échange, adjudication, expropriation :
     les dire à part, la VEFA est un autre marché) ;
   - **dédupliquer dans le groupe avant de compter** : un même bien apparaît souvent sur plusieurs
     lignes (une maison sur deux parcelles, un appartement et ses lots) avec la même surface et le
     même type ; compter les **biens principaux distincts** (Appartement, Maison, Local industriel,
     commercial ou assimilé), jamais les lignes ni les numéros de lot ; si le nombre de biens
     distincts ne peut pas être établi avec certitude, classer la mutation « composition
     indéterminée » et ne pas la compter en unitaire ;
   - garder les ventes qui contiennent **un seul bien principal, du type cherché**, éventuellement
     accompagné de dépendances identifiables (cave, parking, garage, cellier) : leur valeur reste
     comprise dans le prix (usage DVF courant, à dire), leur surface ne s'ajoute pas à la surface
     bâtie du logement ; le prix au m² utilise `surface_reelle_bati` du logement, qui n'est pas une
     surface Carrez, à dire aussi ;
   - **écarter toute mutation qui contient un second bien principal**, du même type (deux logements)
     ou d'un autre (logement + commerce) : le prix de l'acte est connu, le prix de chaque partie ne
     l'est pas ; **ne jamais ventiler au prorata des surfaces** ni fabriquer deux comparables. Les
     ventes mixtes restent consultables à part, comme « prix d'acte mixte non ventilé », utile pour
     un immeuble entier ; une valorisation par composante est un scénario distinct, nommé comme tel ;
   - si l'extraction est partielle (pagination, fichier tronqué) et que la composition de l'acte ne
     peut pas être vérifiée, « mutation incomplète » : exclue de l'unitaire, motif affiché ;
   - écarter valeur nulle et surface bâtie < 9 m² ;
   - toujours afficher **combien de ventes ont été écartées et pourquoi**, avec des motifs distincts
     (mixte, plusieurs biens principaux, composition indéterminée, mutation incomplète, nature,
     valeur ou surface). Médiane et quartiles se calculent sur les seules ventes retenues ; si
     l'échantillon devient mince, le dire et élargir selon l'étape 2, sans réintégrer les ventes
     écartées ; un dossier dont toutes les ventes sont écartées n'a pas de médiane.

   Cas de référence, sur données fictives, pour vérifier qu'une instance applique bien la règle :
   | Acte | Résultat |
   |---|---|
   | Maison 100 m² + cave, 300 000 € | une référence à 3 000 €/m², cave incluse dans le prix |
   | Logement 100 m² + commerce 100 m², 420 000 € | aucune référence unitaire, ni logement ni commerce ; 420 000 € affiché à part comme prix d'acte mixte |
   | Deux logements de 60 et 120 m² dans le même acte | aucune référence unitaire |
   | Même maison sur deux lignes (deux parcelles), identique sans ambiguïté | une référence ; ni prix ni surface comptés deux fois |
   | Extrait tronqué, composition non vérifiable | aucune référence unitaire, motif « mutation incomplète » |
   Procédure d'extraction : `sources.md`, section « Extraire les ventes d'une commune ».
4. Donner **médiane, 1er et 3e quartile**, nombre de ventes — jamais une moyenne seule. Sous 30
   ventes, prévenir que la médiane bouge beaucoup d'un semestre à l'autre ; ne pas tirer de
   « tendance » d'une variation de médiane inférieure à l'écart interquartile.
5. Comparer, quand on la trouve, à une source d'un autre type (notaires, portails) en disant sa
   méthode : un **prix moyen** d'annonces ou d'estimations n'est pas une **médiane de ventes signées**.
   Les annonces ne sont jamais des comparables ; et une médiane DVF a plusieurs mois de retard
   (compromis → acte → publication). Voir `vendeur.md`.
6. Ajuster qualitativement (état, étage, DPE, extérieur, vue, nuisances) en le disant ; l'ajustement
   est une **opinion**, la médiane est un **fait**.

## Dossier de prix juste (à archiver dans le dossier de chaque achat)
Document daté, en Markdown, contenant :
- le bien (adresse, type, surface, parcelle) ;
- la liste des comparables DVF utilisés (date, type, surface, prix, prix au m²), sans aucune donnée
  sur les personnes ;
- la médiane et les quartiles ;
- le prix d'achat convenu et **l'écart en % à la médiane**.

But : prouver, si un vendeur ou un héritier conteste plus tard, que le prix était conforme au
marché du moment. Alerte automatique si le prix d'achat est sous **75 %** de la médiane : l'écart
doit alors être expliqué par écrit (travaux, occupation, servitude) — voir la lésion dans
`reglementation.md`.
