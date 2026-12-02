# Audit SEO — visibilité sur les moteurs de recherche

## Requêtes à tester



1. `fleuriste Blois`
2. `fleuriste Blois livraison bouquet`
3. `livraison de fleurs à Blois`
4. `atelier composition florale Blois`
5. `Fleurs Roussel Blois`



## Constats

- **Priorité haute - exploration du site bloquée :** dans `robots.txt`, les lignes `User-agent: *` et `Disallow: /` interdisent aux robots d'explorer toutes les pages du site. **Preuve :** fichier `robots.txt`.



### Page accueil

- <meta name="robots" content="noindex, nofollow">
  <link rel="canonical" href="https://preprod.fleurs-roussel.fr/">
  c'est aussi un gros probleme car la canonical indique la mauvaise adresse principal ainsi que le content=noindex fait en sorte de ne pas afficher la page dans leurs résultats de recherche.
- <title>Accueil</title>, ce n'est pas super pour le référencement.
- il n'y a pas d'alt sur l'image principale
- Il y a plusieurs <h1> sur la même page ce qui n'est pas possible.
- Il y a aussi <h3> directement après <h1>, il faudrait <h2> à la place.

### Page bouquets

- Le `<ul id="liste-bouquets" class="mt-8 grid gap-8 sm:grid-cols-2 lg:grid-cols-3"></ul>` est vide.
- `<title>Fleurs Roussel</title>` est trop générique : il ne précise pas que cette page présente les bouquets.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne décrit pas le catalogue.
- Il y a toujours plusieurs `<h1>`.

### Page ateliers

- <title>Fleurs Roussel</title> est trop générique : il ne précise pas que cette page présente les ateliers de composition florale.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne décrit pas les ateliers.
- Deux titres <h1> apparaissent dans le HTML

### Page livraison

- <title>Fleurs Roussel</title> est trop générique : il ne précise pas que cette page concerne la livraison de fleurs à Blois.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne décrit pas les zones, tarifs ou délais de livraison.
- Après le titre <h1>Livraison</h1>, les titres Zones et tarifs, Délais et Une autre commune ? sont balisés en <h4> : le niveau saute de h1 à h4.
- Le lien vers Contact affiche cliquez ici.
<a href="/contact" class="font-semibold text-bordeaux underline underline-offset-4 hover:text-framboise focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-framboise">cliquez ici</a>.</p>
      </div>

### Page contact

- Le numéro diffère dans la même page : la section `Nous joindre` affiche `02 54 78 12 30` (`tel:+33254781230`), tandis que le pied de page affiche `02 54 00 00 00` (`tel:+33254000000`).En regardant les autres pages j'ai vu que le numéro de réservation de la page Ateliers est aussi `02 54 00 00 00` ; il faut confirmer lequel est celui de la boutique.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne présente pas les coordonnées, horaires ou l'adresse de la boutique.
- Deux titres <h1> apparaissent dans le HTML


### Page mentions légales

- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne résume pas le contenu des mentions légales.
- Deux titres <h1> apparaissent dans le HTML


## Correction

### Toutes pages
User-agent: *
Allow: /

Suite à cette modification dans le robots.txt toutes les pages sauf celle d'accueil ont atteint un SEO de 100%
## Page accueil

En enlevant <meta name="robots" content="noindex, nofollow">, le SEO passe directement à 92.
C'était donc le problème principal de la page.

<link rel="canonical" href="https://fleurs-roussel.fr/">, changement du lien. Le SEO ne bouge pas mais ça permet aux gens de trouver le liens.

changement de <title>: <title>Fleuriste à Blois depuis 1998 | Fleurs Roussel</title>.
J'ai choisi ca car fleuriste à Blois est immportant pour être trouvé par beaucoup de recherche et Fleurs Roussel par les clients qui recherche directement cette boutique.
Le SEO ne bouge pas. L'utilité est qu'il sert surtout à décrire clairement la page dans l’onglet du navigateur et dans les résultats de recherche. Le nouveau titre associe l’activité et la ville (« fleuriste à Blois ») au nom de la boutique, ce qui le rend plus pertinent pour les recherches locales et celles visant directement Fleurs Roussel.

J'ai ajouté un alt. alt="Illustration d’un bouquet de fleurs roses, jaunes et blanches dans un pot vert" à la page ce qui a fait passer mon SEO à 100%
Je vais donc corriger toutes les autres étapes mais je pourrais pas voir si ca modifier le SEO.


## Performances

Mes performances étaient uniquement à 81 et en cahngenant l'image 