# Audit SEO — visibilité sur les moteurs de recherche

## Requêtes à tester



1. `fleuriste Blois`
2. `fleuriste Blois livraison bouquet`
3. `livraison de fleurs à Blois`
4. `atelier composition florale Blois`
5. `Fleurs Roussel Blois`



## Constats


### Page accueil

- <meta name="robots" content="noindex, nofollow">
  <link rel="canonical" href="https://preprod.fleurs-roussel.fr/">
  c'est aussi un gros probleme car la canonical indique la mauvaise adresse principal ainsi que le content=noindex fait en sorte de ne pas afficher la page dans leurs résultats de recherche.
- <title>Accueil</title>, ce n'est pas super pour le référencement.
- il n'y a pas d'alt sur l'image principale
- Il y a plusieurs <h1> sur la même page ce qui n'est pas possible.
- Il y a aussi <h3> directement après <h1>, il faudrait <h2> à la place.

### Page bouquets

- Le <ul id="liste-bouquets" class="mt-8 grid gap-8 sm:grid-cols-2 lg:grid-cols-3"></ul> est vide. Il se ferme tout seul après
- <title>Fleurs Roussel</title> est trop générique : il ne précise pas que cette page présente les bouquets.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne décrit pas le catalogue.
- Il y a toujours plusieurs <h1>
- Les images n'ont pas de alt et la class= apparait apres

### Page ateliers

- <title>Fleurs Roussel</title> est trop générique : il ne précise pas que cette page présente les ateliers de composition florale.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne décrit pas les ateliers.
- Deux titres <h1> apparaissent dans le HTML

### Page livraison

- <title>Fleurs Roussel</title> est trop générique : il ne précise pas que cette page concerne la livraison de fleurs à Blois.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne décrit pas les zones, tarifs ou délais de livraison.
- Après le titre <h1>Livraison</h1>, les titres Zones et tarifs, Délais et Une autre commune ? sont balisés en <h4> : le niveau saute de h1 à h4.
- Le lien vers Contact affiche cliquer ici.
<a href="/contact" class="font-semibold text-bordeaux underline underline-offset-4 hover:text-framboise focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-framboise">cliquez ici</a>.</p>
      </div>

### Page contact

- Le numéro diffère dans la même page : la section `Nous joindre` affiche `02 54 78 12 30` (`tel:+33254781230`), tandis que le pied de page affiche `02 54 00 00 00` (`tel:+33254000000`).En regardant les autres pages j'ai vu que le numéro de réservation de la page Ateliers est aussi `02 54 00 00 00` ; il faut confirmer lequel est celui de la boutique.
- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne présente pas les coordonnées, horaires ou l'adresse de la boutique.

### Page mentions légales

- La meta description est générique : `Bienvenue sur le site de Fleurs Roussel.` Elle ne résume pas le contenu des mentions légales.

