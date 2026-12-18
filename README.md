# Appetit resto | Site vitrine

Site responsive en français avec une page d’accueil et trois pages dédiées aux cuisines africaine, européenne et asiatique. Réalisé en HTML, CSS et JavaScript natifs. Aucune dépendance, API, réservation ou commande n’est intégrée.

## Prévisualiser

Ouvrir `index.html` dans un navigateur ou servir le dossier avec un serveur statique, par exemple :

```sh
python -m http.server 8000
```

Puis visiter `http://localhost:8000`.

## Contenus à finaliser avant publication

- Confirmer l’orthographe définitive de « Appetit resto ».
- Fournir l’adresse complète à Cocody et les coordonnées/liens officiels.
- Vérifier que la sélection de mets et les tarifs affichés correspondent à l’offre réelle du restaurant.
- Configurer les destinations réelles de réservation et de commande avant d’activer ces boutons.
- Confirmer les horaires du dimanche si le restaurant souhaite les afficher.
- Ajouter uniquement des actualités et événements réels.
- Remplacer les photographies d’illustration des cartes par des photos autorisées des plats réellement servis et valider leur cadrage.

Les boutons de réservation et de commande sont désactivés et identifiés « bientôt » tant qu’aucune destination n’est définie. Les mets et prix affichés sont ceux de la sélection approuvée pour le site; vérifie qu’ils correspondent bien à l’offre réelle avant publication.

## Photos provisoires et droits

Les trois fichiers locaux ci-dessous sont des photographies Unsplash téléchargées et optimisées pour le site. Elles servent uniquement d’illustrations temporaires et ne représentent ni le lieu ni la carte d’Appetit resto. Les URL CDN identifient chaque image source ; aucun nom de photographe n’est indiqué car il n’a pas pu être vérifié à partir de ces URL directes.

La page officielle de la [licence Unsplash](https://unsplash.com/license) consultée le 17 décembre 2026 indique que les images publiées sur Unsplash peuvent être utilisées gratuitement à des fins commerciales et non commerciales, sans demande d’autorisation ni attribution obligatoire (l’attribution reste appréciée). Revoir les conditions et la provenance de chaque fichier avant toute publication commerciale ; conserver les images originales et leurs informations de source.

| Fichier local | Source de l’image |
| --- | --- |
| `assets/hero-food.jpg` | [Unsplash CDN: photo-1547592180-85f173990554](https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1400&q=78) |
| `assets/gallery-table.jpg` | [Unsplash CDN: photo-1512621776951-a57141f2eefd](https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=900&q=76) |
| `assets/gallery-ingredients.jpg` | [Unsplash CDN: photo-1498837167922-ddd27525d352](https://images.unsplash.com/photo-1498837167922-ddd27525d352?auto=format&fit=crop&w=900&q=76) |

### Photos des cartes

Les photos des cartes sont des illustrations libres d’utilisation, pas des clichés de l’établissement ni une garantie de présentation exacte des plats. Les deux photos Flickr sont créditées sous les images selon leur licence CC BY 2.0. Trois images d’Afrique sont de Keesha’s Kitchen, qui demande un lien de retour vers son site.

| Fichier local | Source et crédit |
| --- | --- |
| `assets/dishes/africain-garba.jpg` | [Keesha’s Kitchen, Unsplash](https://unsplash.com/photos/PqG32DYCTM8) |
| `assets/dishes/africain-poulet-braise.jpg` | [Keesha’s Kitchen, Unsplash](https://unsplash.com/photos/woC24wGXsQ8) |
| `assets/dishes/africain-poisson-braise.jpg` | [Keesha’s Kitchen, Unsplash](https://unsplash.com/photos/KRbF_wsztBE) |
| `assets/dishes/africain-kedjenou.jpg` | [YQm5XguXA4k, Unsplash](https://unsplash.com/photos/a-red-bowl-filled-with-meat-and-vegetables-YQm5XguXA4k) |
| `assets/dishes/africain-sauce-graine.jpg` | [Tosan Dudun, Unsplash](https://unsplash.com/photos/0A03YQqU4CU) |
| `assets/dishes/europeen-carbonara.jpg` | [Unsplash CDN: photo-1546549032-9571cd6b27df](https://images.unsplash.com/photo-1546549032-9571cd6b27df?fit=crop&w=960&q=78&fm=jpg) |
| `assets/dishes/europeen-lasagnes.jpg` | « Green Lasagna Bolognese », [lydiajoy1, Flickr, CC BY 2.0](https://www.flickr.com/photos/51560758@N05/4949365991) |
| `assets/dishes/europeen-poulet-roti.jpg` | [mlQ2_HrjccU, Unsplash](https://unsplash.com/photos/roasted-chicken-with-herbs-and-vegetables-in-a-pan-mlQ2_HrjccU) |
| `assets/dishes/europeen-steak-frites.jpg` | [Unsplash CDN: photo-1600891964092-4316c288032e](https://images.unsplash.com/photo-1600891964092-4316c288032e?fit=crop&w=960&q=78&fm=jpg) |
| `assets/dishes/europeen-filet-poisson.jpg` | [Unsplash CDN: photo-1785800930168-2aab343af264](https://images.unsplash.com/photo-1785800930168-2aab343af264?fit=crop&w=960&q=78&fm=jpg) |
| `assets/dishes/asiatique-nems.jpg` | [Unsplash CDN: photo-1669340781012-ae89fbac9fc3](https://images.unsplash.com/photo-1669340781012-ae89fbac9fc3?fit=crop&w=960&q=78&fm=jpg) |
| `assets/dishes/asiatique-poulet-saute.jpg` | [pvqcYluq7UI, Unsplash](https://unsplash.com/photos/grilled-chicken-leg-with-rice-and-stir-fried-vegetables-pvqcYluq7UI) |
| `assets/dishes/asiatique-nouilles-boeuf.jpg` | [C8PDfB2dhxc, Unsplash](https://unsplash.com/photos/a-plate-of-noodles-with-meat-and-vegetables-C8PDfB2dhxc) |
| `assets/dishes/asiatique-poulet-curry.jpg` | [tsQhEvzU6MQ, Unsplash](https://unsplash.com/photos/a-bowl-of-chicken-curry-next-to-a-bowl-of-rice-tsQhEvzU6MQ) |
| `assets/dishes/asiatique-riz-crevettes.jpg` | « Mmm... shrimp fried rice », [jeffreyw, Flickr, CC BY 2.0](https://www.flickr.com/photos/7927684@N03/8354053447) |

## Fichiers

- `index.html` : page d’accueil et liens vers les cartes par cuisine.
- `mets-africains.html` : catalogue africain avec cinq mets et leurs prix.
- `mets-europeens.html` : catalogue européen avec cinq mets et leurs prix.
- `mets-asiatiques.html` : catalogue asiatique avec cinq mets et leurs prix.
- `style.css` : palette ivoire `#F4F0E7`, vert profond `#193B33`, terre cuite `#A84F32`, mise en page responsive et prise en compte de `prefers-reduced-motion`.
- `app.js` : navigation mobile accessible, révélations discrètes des sections et année du pied de page. Aucun traitement de commande ou réservation.
- `assets/` : photos d’accueil et de cartes listées ci-dessus.
