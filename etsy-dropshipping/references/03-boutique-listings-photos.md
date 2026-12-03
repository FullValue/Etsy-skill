# 03 — Créer la boutique, faire les listings et les photos

Sources : modules 4, 5, 6, 7, 10, 11, lives 4 et 5.

## Sommaire
1. Création du compte et de la boutique
2. Nom, logo, bannière
3. Photos : la direction artistique par niche
4. Listing : champ par champ
5. Tags et SEO
6. Profil de livraison
7. Rythme de publication

## 1. Création du compte et de la boutique

**Méthode « 48 h » (live 4, la plus récente) :**
- **Jour 1** : créer seulement le **compte acheteur**. Arriver sur Etsy **depuis une recherche Google**, jamais en tapant etsy.com (par exemple « handmade bathroom decoration » → Images → résultat Etsy). Naviguer, mettre des favoris, éventuellement **acheter un petit produit digital** (≈ 1 à 2 €). Etsy note les comptes « au score » : un comportement normal renforce la confiance.
- **Jour 2** : **Sell on Etsy** → créer la boutique.

**Paramètres :**
| Champ | Valeur |
|---|---|
| Shop language | **Anglais** |
| Shop country | Pays de votre adresse réelle |
| Shop currency | Devise de votre compte bancaire (évite la conversion) |
| Titulaire | **À votre nom** (même avec une société), puis connecter le compte bancaire de la société |
| Frais d'ouverture | ≈ 15 € en France, ≈ 29-30 $ aux États-Unis |
| Abonnement proposé (≈ 10 $/mois sur 6 mois) | **Refuser** |
| 2FA | **Application d'authentification** (Google Authenticator) + **télécharger les codes de secours** |
| Vérification d'identité | Photo + pièce d'identité (obligatoire, à faire soi-même) |
| Photo de profil | Portrait naturel |
| Shop title | ≤ 25 caractères, ce que vous vendez |
| Localisation | Votre ville (par exemple Paris, Île-de-France) |

## 2. Nom, logo, bannière

« Ça ne fait pas vendre, mais il faut paraître pro. » N'y passer qu'une heure.
- **Un projet ChatGPT dédié à Etsy** pour toutes les tâches.
- **Nom** : « I am creating a new Etsy shop selling <niche>. Find me original and atypical shop names. » Une touche française plaît.
- **Logo** : « <Nom> is my shop name. Generate a logo matching the ambient style and visual codes of what I sell. » Il reprend **les codes visuels de la niche**.
- **Bannière** : template Canva « Etsy banner » + le logo + **photos de produits de la niche** + **la couleur de fond du logo**.
- Tout le texte visible côté client est **en anglais**.

## 3. Photos : la direction artistique par niche

**Changement de posture par rapport à Vinted** : sur Etsy, on est **une boutique professionnelle de créateur**. Le style à viser : « **pro, mais créateur** ». On sent qu'un budget a été mis, sans faire grosse marque.

> **Mode halal (`08` §9)** : **visuels pudiques**. Pas de femmes découvertes ou en tenue moulante, ni de mise en avant dans un registre de séduction, ni d'images qui incitent au désir. Pour les vêtements et bijoux : photos à plat, sur cintre ou sur mannequin de vitrine, mises en situation sans modèle. **Vidéos produit sans musique.** Les conseils de la formation sur les mannequins (« montrer le client idéal ») ne s'appliquent que dans ce cadre.

**Règles :**
0. **Le plus important : montrer l'article tel qu'il est.** Le décor met le produit en valeur sans le transformer. Une photo qui « vend du rêve » provoque des retours.
1. **Jamais de fond blanc nu.** Le client achète **une ambiance**. **Même fond sur toutes les photos d'un listing** ; il peut changer d'un listing à l'autre.
2. **Un décor cohérent avec l'univers du produit** : Noël → décor de Noël ; gothique → noir, crânes, croix, corbeaux, bougies, château ; médiéval → mur de château d'époque, forêt.
3. **Montrer le client idéal** (âge, look, style : barbe, chapeau…) et le produit **en action**.
4. **Rester réaliste** : un arrière-plan légèrement flou passe mieux qu'un décor trop parfait.
5. **Faire le travail une fois par niche** : écrire la direction artistique (décors, ambiances, mannequins), puis la donner comme consigne à l'assistant(e).
6. **Quand on reprend un listing concurrent, il faut faire mieux.** Le formateur cite les **photos reprises telles quelles** parmi les causes de bannissement.

**Outils** : ChatGPT ou Gemini (génération du produit dans un décor), **Photoroom Studio** (remplacer le fond), photos du fournisseur retravaillées, Perplexity Pro (testé par un élève pour un listing complet avec photos), **Google Cloud Vertex AI Studio** (modèle d'image Gemini « Nano Banana », avec instructions système et un mode « Comparer » qui fait 2 générations à la fois ; 300 $ de crédits d'essai). Upscale : Topaz déforme parfois les mains et les pieds.

**Boutique de vêtements** : se positionner en **marque indépendante** (logo, direction artistique forte), pas en friperie.

**Vidéo** : Etsy indique que **les listings avec vidéo font 2 fois plus de commandes**. Sources : fiche fournisseur, TikTok, montage, IA vidéo (Veo, Vidu, Kling). En print-on-demand, une vidéo générique par type de produit suffit.

**Alt text** : un texte alternatif par photo, généré par ChatGPT (prompt dans `templates.md`), en anglais, 500 caractères max. Il améliore le référencement.

## 4. Listing : champ par champ

| Champ | Valeur conseillée par la formation |
|---|---|
| Catégorie | Celle du produit (exemple : *Suncatchers*) |
| Type | Physical item |
| *Who made it?* / *What is it?* / *When?* | La formation coche « I did », « A finished product », année en cours, « assembled from purchased parts ». ⚠️ Voir `07-conformite-risques.md` : déclarer « I did » pour un produit acheté tel quel est une fausse déclaration au regard des règles d'Etsy. |
| Titre | SEO, inspiré du titre d'un best-seller (prompt dans `templates.md`) |
| Description | **Commencer par le bloc « caractéristiques contractuelles »** (`08-conformite-halal.md` §4 : caractéristiques, prix payé en totalité, terme de livraison, photos illustratives), puis la structure du modèle de la formation (`templates.md`). Dimensions et matière **conformes au fournisseur** |
| Photos | **Au moins 5** (idéalement jusqu'à 10), avec décor de la niche, plus une vidéo. **1re photo** assez zoomée pour qu'on voie tout de suite le produit ; pour un bijou ou un vêtement, photo portée en premier |
| Prix | Voir `04-prix-promotions.md` |
| **Quantité** | La formation met toujours moins de 5 pour afficher « peu de stock ». **En mode halal : non**, car c'est un faux signal de rareté (voir `08`). Mettre une quantité neutre |
| Variantes | Size, Color… avec un prix par variante si le coût varie |
| Attributs | Selon la catégorie (couleur, dimensions…). En cas de doute, copier le concurrent ou demander à ChatGPT |
| Matériaux | Ceux du concurrent + ceux qui sont pertinents (SEO) |
| Tags | 13, voir la section 5 |
| Shop section | Une section par type de produit |
| Feature listing | Oui |
| **Renewal** | **Automatique** (0,20 $ par listing, republié après chaque vente) |
| Retours et échanges | **14 jours** |
| Personnalisation | Ne pas toucher (sauf produit personnalisé) |

## 5. Tags et SEO

- **Les tags sont « vraiment importants ».** Les matériaux aussi comptent pour le SEO.
- **EverBee → Product analysis** : coller l'URL du best-seller concurrent → voir ses ventes du mois, **ses tags et leur score**, puis reprendre les meilleurs.
- **EverBee → recherche par mot-clé de la niche → tri par ventes** : récupérer les tags à fort score des best-sellers.
- Repérer l'angle qui domine les ventes (exemple : suncatchers « animaux ») et créer des produits et des tags dans cet angle.
- But : **un listing plus performant que le meilleur concurrent**.

## 6. Profil de livraison (créé une fois, réutilisé partout)

| Champ | Valeur |
|---|---|
| Ship from | Votre pays et votre code postal |
| Processing time | **1 à 3 jours** |
| Destinations | **États-Unis, Canada, Australie, Royaume-Uni, France, Espagne + Union européenne**. Pas « Everywhere » |
| Service | **Other**, **5 à 11 jours** |
| Prix | **Free shipping** |
| Shipping upgrade | Custom « **Shipping insurance** », 5 à 12 jours, **3,90 $** (texte dans `templates.md`) |

**Fixer les prix sur la base du coût de livraison vers les États-Unis** (le plus cher, surtout avec les droits de douane). Les autres pays rapportent alors davantage.

## 7. Rythme de publication

| Période | Rythme par boutique |
|---|---|
| Mois 1 | **1 à 2 listings par jour**. Etsy est habitué à des créateurs qui publient lentement : un rythme « bourrin » paraît suspect |
| Après 30 jours | 3 à 5 par jour |
| Boutique rodée, avec assistant | **4 à 5 par jour** ; un élève fait ≈ 10 par boutique et par jour avec une assistante pour 2 boutiques |

- **Préparer des brouillons (drafts)** et les publier au rythme voulu.
- **La régularité prime** : 1 par jour = 30 par mois.
- **Le volume se fait en multipliant les boutiques**, pas en surchargeant une seule.
- **Pas de 2e boutique avant des ventes sur la 1re** (comprendre d'abord le fonctionnement).
- Pas besoin d'analyser les statistiques au début : **continuer à publier**.
