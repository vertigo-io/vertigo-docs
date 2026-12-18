# UI

L'extension vertigo-ui permet la création d'écrans riches, de manière simple et sécurisée.

Les principes généraux sont explicités dans [basic/ui](/basic/ui).

Nous présentons ici les éléments plus spécifiques qui aident à la prise en main du module vertigo-ui.

## Controller : SpringMVC

La documentation de SpringMVC sur [docs.spring.io](https://docs.spring.io/spring-framework/reference/web/webmvc.html)

Le fonctionnement principal de SpringMVC est de permettre de mapper simplement des requêtes HTTP vers des méthodes Java.
Pour cela deux mécanismes cohabitent :

- par annotations Java pour décrire le comportement et le mapping mis en place
- par paramétrage dans la configuration Spring de resolvers automatiques spécifiques réalisant la conversion des données entrantes ou sortantes de manière transparente (`ReturnValueHandler` et `ArgumentResolver`)

Pour fluidifier les développements Vertigo-UI utilise et complète ces deux mécanismes de SpringMVC par défaut avec des annotations spécifiques et des resolvers spécifiques.

Ci-dessous les annotations que l'on utilise le plus souvent :

### Annotations SpringMVC

- `@Controller` : Indique que le Bean est un controller. Doit hériter de `AbstractVSpringMvcController`
- `@RequestMapping` : Préfixe des urls de ce Controller. Doit respecter le nommage *moduleApplicatif*/*EntitéMétier*, ce nommage se retrouve partout : Url, packages java, répertoires des vues, déclaration du modèle, etc...
- `@Inject` : Mécanisme d'injection standard. On ne doit injecter dans des controllers que des Services (ou exceptionnellement un autre controller, lorsqu'il y a des éléments du contexte, ou des actions, en commun par exemple pour les bandeaux de page de détail)
- `@GetMapping("myUrl")` : Déclare l'url en GET. Elle représente le point d'entrée sur le controller. Par convention la méthode est nommée `initContext`, prend l'objet [ViewContext](#viewcontext) et les paramètres d'entrée nécessaires (bindé avec @PathVariable ou @RequestParam par exemple)
- `@PostMapping("/_myAction")` : Déclare l'url en POST. Elle représente le point d'action sur le controller. Par convention l'url est préfixée par `_` et la méthode par `do`. La méthode prend les données attendues annotées avec `@ViewAttribute("nomDuParam")`.
- `@DeleteMapping("_myAction")` : Déclare l'url en DELETE.
- `@PathVariable("paramName")` : Mappe une variable avec une portion de l'url du service. Ex: `https://localhost:8080/base/12/mainPicture`, méthode du controller annotée : `@GetMapping("{baseId}/mainPicture")`, le paramètre de la méthode est annoté : `@PathVariable("baseId") final Long baseId`
- `@RequestParam("paramName")` : Mappe une variable avec un paramètre de la request. Ex: `https://localhost:8080/base/myUrl?baseId=12`, méthode du controller annotée : `@GetMapping("myUrl")`, le paramètre de la méthode est annoté : `@RequestParam("baseId") final Long baseId`. Ce cas est finalement rarement mis en place, car on préfère une approche *REST-like* où les identifiants sont dans le path de l'url, ou bien on passe des objets complets (mappés par @ViewAttribute).

### Annotations Vertigo-UI

- `@ViewAttribute("nomDuParam")` : Mappe une variable de type objet, avec les données de formulaire lors d'un POST. Le nom doit correspondre à une clé du contexte (voir `ViewContextKey`). L'objet est récupéré du contexte, mis à jour par les données du POST, validées puis passées à la méthode.
- `@QueryParam("paramName")` : Utiliser dans quelques cas pour indiquer le nom du paramètre de la request. Typiquement pour les opérations sur les fichiers (`VFile` et `FileInfoURI`)
- `@Secured("authname")` : Utiliser sur les controllers ou les méthodes de controller pour vérifier que l'utilisateur a bien ces autorisations. (Utilise la configuration de vertigo-account authorization)

### ArgumentResolver Vertigo-UI

- `ViewContext` : Objet représentant le contexte de la page. Vierge sur un GET, il a vocation à être peuplé, récupéré et mis à jour sur un POST. Il est utilisé pour réaliser l'action.
- `DtListState` : Objet représentant l'état d'affichage d'une page : tri et pagination.
- `UiMessageStack` : Objet contenant la pile des messages de l'action : erreurs de format et de surface (validation des contraintes et du caractère non null), il peut être passé au service et complété avec des messages d'erreur, de warning, d'info ou de succès globaux, par objet ou par champ
- `FileInfoURI` : Permet de recevoir une uri de fichier. Nécessite de nommer le paramètre avec `@QueryParam`. Les URI de fichiers sont protégées dans la page (transformées), lors du retour sur le serveur on fait la traduction inverse. La référence protégée cache l'identifiant réel du stockage, elle ne donne aucun droit sur le fichier : le service qui agit sur un fichier (rattachement à un objet, suppression) vérifie les droits de l'utilisateur.
- `VFile` : Permet de recevoir un fichier. Nécessite de nommer le paramètre avec `@QueryParam`. Le fichier est temporaire et doit être persisté si besoin dans un service.
- `Optional<AutreType>` : Permet de supporter les paramètres optionnels.

### ReturnValueHandler Vertigo-UI

- `void` : Lorsqu'une méthode du controller mappée en POST ou autre ne retourne rien (`void`), la page est rafraîchie en prenant en compte les modifications du contexte effectuées dans la méthode du controller. *(ce n'est évidemment pas vraiment un ReturnValueHandler)*
- `ViewContext` : Retourne spécifiquement un viewContext mis à jour. Ceci est utilisé dans le cas des appels Ajax, qui ne doivent recevoir en retour que des données Json et non la page HTML.
- `FileInfoURI` : Permet d'envoyer une uri fichier. L'uri est protégée (transformée) et n'est pas envoyée en clair.
- `VFile` : Permet d'envoyer un fichier.

### Autres spécificités Vertigo-UI

- `ViewContextKey<AutreType>` : Déclare une entrée typée dans le contexte de la page.
- `UiUtil` : utilitaire exposé au contexte de la page, accessible dans les templates via `model.util` (clé `util` du ViewContext). Il propose des fonctions qui sont utiles pour les composants Vertigo-UI et le rendu des pages. En général, les pages n'ont pas besoin de l'utiliser, mais plus les composants.
- `UiAuthorizationUtil` : Utilitaire passé au moteur de templating `authz`, il propose des fonctions pour simplifier les contrôles de sécurité lors de l'affichage. 3 modes d'utilisation :
     - 1- Avec une chaîne simple :
        `vu:authz="myGlobalAuthz"` ou `vu:authz="mySecuredEntityAuthz$read"`
         => équivalent à `authz.hasAuthorization('myGlobalAuthz')`
         `hasAuthorization` applique automatiquement le préfixe `Atz` aux noms passés : on écrit `myGlobalAuthz` et non `AtzMyGlobalAuthz`.
         Supporte les listes multiples avec `,` pour OR et `!` pour NOT
     - 2- Avec un chemin vers un `UiObject<Entity>` du contexte :
        `vu:authz="model.myEntity$read"` ou `vu:authz="model.list[0]$read"`
        => équivalent à `authz.hasOperation(model.myEntity, 'read')`
        (la première partie est évaluée comme `${model.myEntity}`)
     - 3- Avec une expression évaluée (commence par `${` )
        `vu:authz="${authz.hasAuthorization('myGlobalAuthz') && authz.hasAuthorization('mySecuredEntityAuthz$read')}"`
        => exactement équivalent à `th:if`. Mais gardez `th:if` pour la logique métier et `vu:authz` pour la logique de sécurité

API du **ViewContext**
- `publishRef` : Ajoute au contexte un simple objet sérialisable
- `publishDto` : Ajoute au contexte un objet (DtObject) de formulaire
- `checkDtoErrors` : Vérifie les erreurs de l'objet. Celles-ci sont ajoutées à l'uiMessageStack si nécessaire
- `readDto` : Retourne l'objet métier validé. Lance une exception si erreur.
- `publishDtList` : Ajoute au contexte une liste (DtList)
- `readDtList` : Retourne l'objet métier validé. Lance une exception si erreur.
- `publishDtListModifiable` : Ajoute au contexte une liste modifiable (DtList)
- `checkDtListErrors` : Vérifie les erreurs de la liste. Celles-ci sont ajoutées à l'uiMessageStack si nécessaire
- `readDtListModifiable` : Retourne la liste des objets métier validés. Lance une exception si erreur.
- `publishMdl` : Ajoute au contexte une liste de référence (MDL : Master Data List), en précisant l'entité et le code de la liste.
- `publishFacetedQueryResult` : Ajoute au contexte le résultat d'une recherche avec facette.
- `getUiObject` : Récupère du contexte l'objet venant de l'IHM, tel que reçu sur le serveur. À réserver à quelques cas : utilisé pour faire des contrôles non bloquants par exemple.
- `getUiList` : Récupère du contexte la liste venant de l'IHM, telle que reçue sur le serveur. À réserver à quelques cas.
- `getUiListModifiable` : Récupère du contexte la liste modifiable venant de l'IHM
- `getString` : Récupère une string du contexte
- `getLong` : Récupère un Long du contexte
- `getInteger` : Récupère un Integer du contexte
- `getBoolean` : Récupère un Boolean du contexte
- `getSelectedFacetValues` : Récupère la liste des facettes sélectionnées depuis l'IHM de la recherche à facette.

### Mise à jour du contexte par les requêtes

Le contexte est mis à jour par les envois de formulaire de la page (`vu:button-submit`, appels Ajax des composants), et seulement sur les champs que la page affiche en saisie. Un lien ne modifie pas le contexte : l'identifiant qu'il transmet se lit dans l'url (`@PathVariable`).

`preInitContext`, appelé à la création du contexte pour les données communes aux pages d'un contrôleur, y publie des valeurs simples ou des copies, jamais l'instance partagée (l'utilisateur de la session, un objet d'un cache) : le contexte est un espace de travail modifié par les formulaires.

Les contextes sont stockés dans un `kvStore` qui les sérialise (par exemple `kvStore.berkeley`, `kvStore.speedb`, `kvStore.redis`). Pour les contextes, `kvStore.delayedMemory`, qui garde les objets eux-mêmes sans copie, est réservé aux tests et au développement.

## IHM : Comment lire ?

Comme nous l'avons déjà présenté, l'IHM est la composition de plusieurs briques : VueJS, Quasar, Thymeleaf et Vertigo-UI.
Avant de rentrer dans le détail de chacune de ces briques, voici quelques éléments pour s'y retrouver.

- La page est rendue en deux endroits : sur le serveur par Thymeleaf et les composants Vertigo-UI, et sur le client par VueJS et Quasar.
- le préfixe `th:` indique à Thymeleaf d'interpréter le composant ou l'attribut
- le préfixe `:` indique à VueJS d'interpréter le composant ou l'attribut
- le préfixe `th::` est la composition de `th:` et `:`, Thymeleaf interprétera et laissera le `:` pour VueJS
- le préfixe `layout:` est une extension Thymeleaf qui propose du templating comme *Tiles*.
- les attributs commençant par `v-` sont des directives VueJS
- les tags commençant par `<q-` sont des composants Quasar.  
- les tags commençant par `<vu:` sont des composants Vertigo-UI.  


## Moteur de rendu : VueJS

La documentation de VueJS sur [vuejs.org](https://vuejs.org/guide/)

VueJS 3 propose une approche WebComponent avec une IHM réactive mappée sur un modèle de vue, selon le pattern Observer/Observable.

- **inline** `{{abc}}` : L'utilisation des *moustaches* permet d'ajouter directement la valeur de `abc` dans le DOM. La valeur est *réactive* et encodée en HTML
- **prefix** `:` : Ce préfixe indique que VueJS doit interpréter l'attribut qui suit. Cela permet de faire du VueJS sur des attributs HTML standards ou d'un webComponent (comme src, value ou icon de quasar)
- `v-if="..."` : Donne la condition d'affichage sur un noeud du DOM. La condition peut être une variable du vueData ou une expression à évaluer. Attention, l'élément disparaît du DOM, mais est présent côté client et ne convient pas à la mise en place de la sécurité.
- `v-for="item in items"` : L'élément sur lequel est posé le `v-for` est dupliqué pour chaque élément. La variable de boucle peut être utilisée pour changer le rendu de chaque boucle
- `v-model` : Indique la donnée du vueData bindé sur le composant
- `@click` : Précise une action à réaliser sur l'événement `click` du composant. La variante `@click.native` n'est plus nécessaire avec Vue 3 (les événements sont automatiquement forwardés)
- `v-pre` : Indique à Vue de sauter la compilation de cette portion de DOM. Utilisé automatiquement par `vu:utext` pour protéger contre les injections XSS
- `v-once` : Rend le noeud et ses enfants en une seule passe, les sauts de réactivité ultérieurs sont ignorés

Pour une application Vue pure (SPA) sans rendu serveur Thymeleaf, Vertigo ne fournit pas de mécanisme d'autorisation côté client. Le pattern recommandé consiste à exposer les droits de l'utilisateur via un WebService (autorisations *à priori* et opérations autorisées par entité), puis à évaluer l'affichage en conséquence côté client. Ce contrôle côté client ne sert qu'à l'affichage : le contrôle côté serveur reste obligatoire, c'est lui qui fait foi. Voir la section [Vue SPA](/extensions/account#vue-spa) du module vertigo-account pour le pattern détaillé, et la section [Autres spécificités Vertigo-UI](#autres-spécificités-vertigo-ui) du présent fichier pour le SSR (`vu:authz` / `th:if`).

## Bibliothèque de composants : Quasar

La documentation de Quasar sur [quasar.dev](https://quasar.dev/vue-components/)

!> Vertigo-UI utilise Quasar **2** (Vue 3). La migration Quasar 1 → 2 concernait notamment `q-modal` → `q-dialog` (`QModal` est absent de Quasar 2). Pour l'upload de fichiers, ce n'est pas un changement d'API Quasar : `QUploader` existe bien dans Quasar 2 ; c'est le composant Vertigo-UI qui utilise désormais le composant maison `v-file-upload-quasar` (plutôt que `q-uploader` de Quasar).

Les composants les plus courants sont :

- `q-page`
- `q-layout`
- `q-toolbar`
- `q-btn`
- `q-item`
- `q-dialog` (remplace `q-modal` de Quasar 1)
- `q-icon`
- `q-knob`
- `q-slider`

> **Thèmes** : le thème d'un layout se choisit avec `useDsfr` (défaut `false`, disponible sur `vu:head` et `vu:head-meta`), qui charge le thème DSFR (`vertigo-dsfr.css` + `vertigo-dsfr.umd.js`). Le paramètre `onlyDsfrStyle` (défaut `false`) est exclusif à `vu:head-meta` : il masque tous les CSS 3rd-party non-DSFR (y compris le CSS Quasar) — passé sur `vu:head`, il est sans effet. Le thème DSFR est complété par une famille de composants `vu:dsfr-*` (boutons, collections, inputs, layout, table), décrite dans la partie [Composants Vertigo-UI DSFR](#composants-vertigo-ui-dsfr).

## Moteur de templating : Thymeleaf

Nécessite :
```HTML
<html xmlns:th="http://www.thymeleaf.org">
```
La documentation de Thymeleaf sur [thymeleaf.org](https://www.thymeleaf.org/doc/thymeleaf-spring6) (version 3.1.5, compatible Spring 6)

- **inline** `__${...}__` : Préprocesseur. Indique à Thymeleaf que cette portion doit être prétraitée. C'est utilisé pour des expressions à l'intérieur d'une autre expression plus globale.
- **inline** `|...|` : Literal substitution. Permet d'écrire une chaîne contenant des parties à évaluer, afin de simplifier l'écriture et éviter des concaténations de chaînes.
- **inline html** `[[...]]` : Literal substitution. Permet d'écrire une chaîne contenant du texte dynamique dans le html directement (`[(...)]` pour l'équivalent du `th:utext`). Il faut un `th:inline` dans un des tags parents du contenu.
- **prefix** `th:` : Ce préfixe indique que Thymeleaf doit interpréter l'attribut qui suit. Cela permet de faire du Thymeleaf sur des attributs HTML standards. Sur les tags, cela correspond au namespace des tags spécifiques Thymeleaf.
- `abc?:bcd` : Souvent utilisé pour simplifier l'écriture, équivalent de `abc != null ? abc : bcd`
- `${...}` : Évalue une expression de variable. Ex : `${name}` ou `${user.name}`
- `@{...}` : Reconstruit l'url d'un lien.
- `#{...}` : Référence une ressource i18n.
- `~{abc::bcd}` : Sélectionne un fragment. La syntaxe est `~{ path/to/the/template.html :: fragmentSelector}`. Le sélecteur est soit le nom d'un fragment, soit un sélecteur javascript standard (`#id`, `.class`, ...)
- `th:if` : Donne la condition d'affichage sur un tag (et son body). Le filtre est effectué côté serveur et convient pour la sécurité.
- `th:with="var1=${...}, var2=${...}"` : Déclare des variables locales. La portée est le contenu du tag, même hors du fichier : lorsqu'on inclut d'autres fragments la variable reste accessible.
- `th:attr="var1=${...}, var2=${...}"` : Déclare des variables globales. À utiliser avec attention.
- `th:text` : Évalue le contenu de l'attribut et l'ajoute dans le body du tag.
- `th:each="abc : bcd"` : Permet de créer une boucle sur le tag qui le porte. Boucle sur `bcd`, élément courant dans la variable `abc`.
- `th:include="abc::bcd"` : Composant de base du templating Thymeleaf. Le body du tag du template est recopié dans le tag portant l'attribut, le tag du template est perdu. La syntaxe est la même que pour le sélecteur de fragment `~{abc::bcd}`.
- `th:replace="abc::bcd"` : Composant du templating Thymeleaf. Le tag portant l'attribut est remplacé par celui du template. La syntaxe est la même que pour le sélecteur de fragment `~{abc::bcd}`.
- `th:remove="*mode*"` : Retire des tags du DOM, en fonction du mode. Les modes les plus courants sont :
  - `all` retire le tag et ses enfants
  - `tag` retire le tag et conserve ses enfants
- `th:fragment="fragName"` : Composant de base du templating Thymeleaf. Utilisé pour nommer un template réutilisable.


## Moteur de layout : Thymeleaf Layout

La documentation de Thymeleaf Layout sur [thymeleaf-layout-dialect](https://ultraq.github.io/thymeleaf-layout-dialect/)

Nécessite :
```HTML
<html xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout">
```

- `<head>` :  Les attributs du `<head>` sont automatiquement fusionnés entre la page et son layout. Certains sont surchargés (comme `<title>`), d'autres concaténés (comme les `<script>`).
- `layout:decorate` : Ajouté sur le tag `<html>` du contenu, il permet de préciser quel layout ce contenu utilise (il le *décore*).
- `layout:fragment` : Ajouté sur les tags internes du contenu, il permet d'indiquer dans quel fragment du layout est posé ce contenu spécifique.

> Les layouts peuvent hériter d'autres layouts.

Les layouts permettent de mutualiser toute la partie récurrente des pages : bandeau, menu, footer, ...
Le principe est qu'un layout est une page *à trou*, les trous sont nommés dans le template et peuvent avoir une valeur par défaut. Lorsque l'on écrit une page, on indique que l'on *décore* un layout particulier, et on ne précise que la valeur des *trous*. Le but étant que les éléments écrits dans la page ne sont que les éléments spécifiques à cette page, tout le contenu commun est dans le layout.
Le webapp d'une application Vertigo courante est sur le classpath : les templates — un layout de base (bandeau, menu, footer) que chaque page viendra décorer — sont typiquement dans `src/main/resources/<packageRoot>/webapp/WEB-INF/views/templates`.


## Composants nommés Vertigo-UI

Les composants Vertigo-UI utilisent le templating Thymeleaf, chaque composant est en fait un `th:replace` avec un peu d'intelligence complémentaire.
Le principe (et le code) est repris de [thymeleaf-component-dialect](https://github.com/Serbroda/thymeleaf-component-dialect)

Les composants Vertigo-UI sont des fragments Thymeleaf, ils sont évalués côté serveur et plusieurs d'entre eux encapsulent ainsi un composant VueJS ou quasar.
Vertigo-UI n'a pas vocation à encapsuler ainsi tous les composants d'ihm, la stratégie sur les composants Vertigo-UI est étudiée en fonction des points suivants :

- le composant est un composant de haut-niveau représentant un composant logique. Sous jacent il y aura plusieurs composants d'ihm, un comportement enrichi, des choix ergonomiques adaptés à notre contexte.
- le composant nécessite des interactions particulières avec le contexte. Par exemple pour sélectionner les données à intégrer dans vueData, et parfois pour les encoder de manière spécifique.
- le composant propose une API plus ergonomique, plus adaptée ou moins verbeuse pour le développeur

Les composants nommés de Vertigo-UI simplifient et enrichissent le mécanisme des fragments de Thymeleaf : un fragment s'utilise comme une balise HTML, ses paramètres s'écrivent comme des attributs, et le composant apporte en plus la transmission des attributs VueJS, le contenu, les slots et le choix du mode lecture ou édition.

```HTML
<!-- fragment Thymeleaf de signature text-field(object, field, label, required) -->
<th:block th:replace="~{components/inputs :: text-field(object='movie', field='title', label='Titre du film', required=true)}"/>
<!-- composant Vertigo-UI -->
<vu:text-field object="movie" field="title" label="Titre du film" required/>
```

| | Fragment Thymeleaf | Composant Vertigo-UI |
|---|---|---|
| Appel | une expression `~{fichier :: fragment(...)}` | une balise `<vu:fragment .../>` |
| Texte | un littéral : `label='Titre du film'` | directement : `label="Titre du film"` |
| Expression, objet | `items=${movies}` | `items="${movies}"` : le composant reconnaît l'expression et en reçoit la valeur (une liste reste une liste) |
| Paramètre non donné | à écrire (tous les paramètres de la signature sont attendus) | facultatif (`null`) ; un attribut sans valeur (`required`) vaut `true` |
| Attributs supplémentaires (VueJS, classes) | à prévoir comme paramètres | recopiés sur la balise interne (`*_attrs`), un préfixe (`label_`, `input_`) choisit laquelle |
| Contenu | un fragment passé en paramètre (`~{::#bloc}`) | le corps de la balise (`vu:content`) et des slots nommés (`vu:slot`) |
| Lecture ou édition | un appel par mode | le composant choisit son fragment (`vu:selector`) |
| `th:if`, `th:each`, `th:with` | sur la balise d'appel | sur la balise du composant |

Sur un composant, un paramètre s'écrit sans `th:` : le composant reconnaît une expression à sa forme (voir [Valeur d'un paramètre : texte ou expression](#valeur-dun-paramètre-texte-ou-expression)) et en reçoit la valeur.

Nécessite :
```HTML
<html xmlns:vu="http://www.morphbit.com/thymeleaf/component">
```

Les composants Vertigo-UI DSFR (`vu:dsfr-*`) sont la déclinaison de ces composants pour le thème DSFR : voir [Composants Vertigo-UI DSFR](#composants-vertigo-ui-dsfr).

### Paramètres de composant
- `abc_slot` : Permet de récupérer un `vu:slot` dans le body du tag appelant et de le placer dans le composant (Ex: `vu:table`)
- `abc_attrs` : Agrégation de tous les paramètres préfixés par `abc_` passés lors de l'appel du composant. Ex: sur `vu:table` on peut passer l'attribut `tr_class`, le paramètre `class` (avec sa valeur) sera récupéré dans le composant par le paramètre `tr_attrs` pour le placer sur le tag `tr` interne. *Évite de prévoir tous les cas lors de la conception du composant.*
- `other_attrs` : Agrégation de tous les paramètres non identifiés comme paramètre du composant, et permet de déterminer où ils doivent être placés. (Ex: dans le composant `vu:text-field`, les attributs non identifiés comme paramètre sont placés sur le `q-input` interne, par exemple `<vu:text-field round>` donnera `<q-input round>`)
- `contentTags` : Paramètre particulier récupérant les tags dans le body du composant lors de l'appel, sous forme de liste de `contentItem`. Ce cas est assez rare, habituellement on utilise plutôt `<vu:content>` qui place tout le body. `contentItem` permet de tester les tags pour faire un traitement spécifique (Ex: `grid` place les tags dans des blocs et `vu:grid-cell` possède un comportement particulier)

### Valeur d'un paramètre : texte ou expression
Un paramètre de composant s'écrit sans préfixe `th:` : Vertigo-UI regarde sa valeur pour savoir s'il la passe comme une expression Thymeleaf, comme le ferait l'attribut `th:` correspondant (`label="${user.name}"` comme `th:label="${user.name}"`), ou comme un texte.
- **Expression** : la valeur contient `${`, `#{` ou `@{` (`${user.name}`, `!${flag}`, `#{welcome.message}`, `'/search?q=' + @{/x}`), ou commence par `*{`, `~{`, une substitution `|...|` ou un littéral `'...'`.
- **Texte** : dans tous les autres cas, y compris avec un `$`, `#` ou `@` qui n'ouvre pas d'expression (`href="#anchor"`, `label="contact@mail.fr"`, `100$`). `true`, `false` et les nombres écrits sous leur forme usuelle (`12`, `-5`, `0.5`) restent des valeurs Thymeleaf ; un nombre avec un 0 en tête (`0102030405`) reste un texte, tel qu'il est écrit.

Une expression suit la syntaxe Thymeleaf, sans extension : `label="Bonjour ${user.name}"` n'est pas plus lisible par Thymeleaf que `th:label="Bonjour ${user.name}"`, un texte mêlé d'expressions s'écrit avec une substitution `label="|Bonjour ${user.name}|"`.
`*{` et `~{` ne sont reconnus qu'en début de valeur : une négation se place dans l'expression de sélection (`disabled="*{!#lists.isEmpty(items)}"`).

Un lien avec des parties variables s'écrit avec les paramètres de lien de Thymeleaf, qui les encodent : `url="@{/movies/{id}(id=${movie.movId})}"`.

Les attributs non déclarés, regroupés dans les paramètres `*_attrs`, sont recopiés sur la balise interne : leur valeur, souvent du JavaScript pour VueJS (`@click="..."`), est un texte, sauf si elle commence par `${`, `#{`, `@{`, `*{`, `~{` ou une substitution `|...|` (`@click="|openModal(${movie.movId})|"`) : aucun JavaScript ne commence ainsi, alors qu'un texte `'...'` et un gabarit `` `...${...}...` `` restent du JavaScript. Un attribut qui vaut `true` ou `false` est écrit avec `:` pour que VueJS l'évalue, comme un paramètre : `stack-label="false"` donne `:stack-label="false"` (sans `:`, le texte `"false"` vaudrait vrai pour VueJS). Un attribut écrit avec `:` (`:stack-label="vueData.stacked"`, ou `true` / `false`) remplace l'attribut de même nom posé en dur par le composant, et `stack-label="${null}"` le retire ; `class` et `style` s'ajoutent à ceux du composant. Ce que le composant calcule avec un `th:` ne se surcharge pas ainsi : il le propose alors en paramètre (`title` / `v-title`).
Le préprocesseur `__${...}__` de Thymeleaf s'applique à toutes ces valeurs, texte compris.
Un texte s'affiche tel qu'il est écrit, `\` comprise (`C:\dir\`, `@click="confirm('l\'effacer ?')"`) ; seul `\_\_` garde son sens Thymeleaf et affiche `__`.

Un attribut écrit avec `th:` (`th:label="${...}"`) est évalué par Thymeleaf avant le composant : le composant reçoit la valeur calculée par Thymeleaf, comme un texte, et la passe telle quelle ; seuls `true`, `false` et les nombres gardent leur type. Il en va de même des valeurs qu'un composant transmet à un composant interne (`label_attrs`) et des attributs posés sur `vu:content`. `th:` sert donc aux expressions sans marque (`th:x="#strings.toUpperCase(...)"`) et aux comportements propres à Thymeleaf (attributs booléens, `th:attr`, `th:classappend`) ; pour une expression simple, l'écriture sans `th:` passe la vraie valeur au composant (`list="${movies}"`, `url="@{/commons/upload}"`).
Un littéral texte contenant une expression (`th:url="'@{/commons/upload}'"`) donne ce texte, pas le lien : en mode dev (`THYMELEAF_DEV_MODE`), la page échoue avec l'écriture à utiliser (`url="@{/commons/upload}"`), pour un paramètre, ou pour un attribut non déclaré dont le texte commence par une expression. Une valeur donnée par la page et transmise par un composant l'emporte sur celle que le composant écrit sur la même balise.

### Composants Vertigo-UI : layout
- `vu:page` : Composant obligatoire encadrant la zone sur laquelle VueJS est actif.
  - `content` : Le body du tag est conservé
  - `vuiSsr` : **boolean** (défaut `false`), déprécié : la pré-compilation côté serveur des templates Vue qu'il demandait ne fonctionne pas avec Vue 3, ce paramètre n'a pas d'effet sur lequel s'appuyer. Les templates Vue des pages sont compilés dans le navigateur (voir [Compilation des templates VueJS](#compilation-des-templates-vuejs))
- `vu:head` : Pose le tag head et les méta du head html
  - `title`* : Titre de la page
  - `content` : Le body du tag est conservé
  - `vueJsVersion` : Version du VueJS chargé (défaut : la version la plus récente embarquée)
  - `axiosVersion` : Version de la librairie JS Axios chargée (défaut : la version la plus récente embarquée)
  - `vuejsDevMode` : **boolean** (défaut `false`) : passe VueJS en mode dev — charge les builds non minifiés (`vue.global.js` au lieu de `vue.global.prod.js`, et `quasar.umd.js` au lieu de `quasar.umd.prod.js`) *(nous avons noté des bugs sur VueJS dans quelques cas qui n'apparaissent qu'en devMode)*
  - `vuiDevMode` : **boolean** (défaut `false`) : active le mode développeur pour les composants Vertigo-UI (il faut un serveur de dev Vite — `npm run dev`, port 3000 — qui distribue les modules source transformés à la volée)
  - `vuiSsr` : **boolean** (défaut `false`), déprécié, sans effet sur lequel s'appuyer (voir `vu:page`)
  - `vertigoUiVersion` : Version de Vertigo-UI, utilisée en cache-buster `?v=` sur les assets locaux (vertigo-ui.css, vertigo-ui.umd.js, vertigo-ui-mpa, wysiwyg, DSFR) (défaut : la version de Vertigo-UI)
  - `useQuasar` : **boolean** (défaut `true`) : charge Quasar (CSS, script UMD, locale)
  - `quasarVersion` : Version du Quasar chargé (défaut : la version la plus récente embarquée)
  - `robotoVersion` : Version de la police Roboto chargée (défaut : la version la plus récente embarquée ; la valeur `null` ne charge pas Roboto)
  - `fontAwesomeVersion` : Version de Font Awesome chargée (défaut : la version la plus récente embarquée ; la valeur `null` ne charge pas Font Awesome)
  - `useDsfr` : **boolean** (défaut `false`) : charge le thème DSFR (`vertigo-dsfr.css` + `vertigo-dsfr.umd.js`, servis depuis `3rdParty/dsfr/vue-dsfr@<version>/` : le dossier porte la version de vue-dsfr compilée avec les composants DSFR de Vertigo)
  - `vueDsfrVersion` : Version de vue-dsfr du thème DSFR chargé (défaut : la version la plus récente embarquée)
  - `useWysiwyg` : **boolean** : charge les assets de l'éditeur Vertigo-Wysiwyg (tiptap) — `vertigo-wysiwyg.css` + `vertigo-wysiwyg.umd.js` ; non chargé si non précisé
  - `additional_defer_libs_slot` : Slot pour injecter des scripts supplémentaires (deferred), posés après Quasar et avant l'UMD Vertigo-UI
- `vu:head-meta` : Composant obligatoire posant les éléments **méta** du head (script js, css, ...)
  - `vueJsVersion` : Version du VueJS chargé (défaut : la version la plus récente embarquée)
  - `axiosVersion` : Version de la librairie JS Axios chargée (défaut : la version la plus récente embarquée)
  - `vuejsDevMode` : **boolean** (défaut `false`) : passe VueJS en mode dev — charge les builds non minifiés (`vue.global.js` au lieu de `vue.global.prod.js`, et `quasar.umd.js` au lieu de `quasar.umd.prod.js`) *(nous avons noté des bugs sur VueJS dans quelques cas qui n'apparaissent qu'en devMode)*
  - `vuiDevMode` : **boolean** (défaut `false`) : active le mode développeur pour les composants Vertigo-UI (il faut un serveur de dev Vite — `npm run dev`, port 3000 — qui distribue les modules source transformés à la volée)
  - `vuiSsr` : **boolean** (défaut `false`), déprécié, sans effet sur lequel s'appuyer (voir `vu:page`)
  - `vertigoUiVersion` : Version de Vertigo-UI, utilisée en cache-buster `?v=` sur les assets locaux (vertigo-ui.css, vertigo-ui.umd.js, vertigo-ui-mpa, wysiwyg, DSFR) (défaut : la version de Vertigo-UI)
  - `useQuasar` : **boolean** (défaut `true`) : charge Quasar (CSS, script UMD, locale)
  - `quasarVersion` : Version du Quasar chargé (défaut : la version la plus récente embarquée)
  - `onlyDsfrStyle` : **boolean** (défaut `false`) : masque tous les CSS 3rd-party non-DSFR (Roboto, Material Icons, Font Awesome, Ionicons, Material Design Icons, Animate.css) ainsi que le CSS Quasar (les scripts JS Quasar restent chargés)
  - `robotoVersion` : Version de la police Roboto chargée (défaut : la version la plus récente embarquée ; la valeur `null` ne charge pas Roboto) — non chargé si `onlyDsfrStyle`
  - `fontAwesomeVersion` : Version de Font Awesome chargée (défaut : la version la plus récente embarquée ; la valeur `null` ne charge pas Font Awesome) — non chargé si `onlyDsfrStyle`
  - `useDsfr` : **boolean** (défaut `false`) : charge le thème DSFR (`vertigo-dsfr.css` + `vertigo-dsfr.umd.js`, servis depuis `3rdParty/dsfr/vue-dsfr@<version>/` : le dossier porte la version de vue-dsfr compilée avec les composants DSFR de Vertigo)
  - `vueDsfrVersion` : Version de vue-dsfr du thème DSFR chargé (défaut : la version la plus récente embarquée)
  - `useWysiwyg` : **boolean** : charge les assets de l'éditeur Vertigo-Wysiwyg (tiptap) — `vertigo-wysiwyg.css` + `vertigo-wysiwyg.umd.js` ; non chargé si non précisé
  - `additional_defer_libs_slot` : Slot pour injecter des scripts supplémentaires (deferred), posés après Quasar et avant l'UMD Vertigo-UI
  > Vertigo-UI embarque la version par défaut de Vue, Quasar, axios, vue-dsfr, Roboto et Font Awesome, et des versions précédentes pour faciliter la transition (voir le `CHANGES.md` de vertigo-libs ; celles de vue-dsfr sont compilées avec les mêmes composants DSFR de Vertigo). Une version précédente permet de décaler la montée de version d'une application, les autres valeurs de `vueJsVersion`, `quasarVersion`, `axiosVersion`, `vueDsfrVersion`, `robotoVersion` et `fontAwesomeVersion` ne correspondent à aucun fichier embarqué.
  <!-- source : head.html:1-89 — params exhaustifs extraits du fragment -->
- `vu:form` : Pose un formulaire et référence le contexte de page associé
  - `content` : Le body du tag est conservé
  - `other_attrs` : Liste des attributs à ajouter sur le formulaire (tag `<form>`)
- `vu:block` : Composant de block (visible graphiquement), représenté sous forme de card
  - `title` : Titre du block
  - `subtitle` : Sous titre du block
  - `icon` : Icône du block
  - `withFab` **boolean** : Ajoute la classe `withFab` si nécessaire
  - `actions_slot` : Slot pour positionner des actions sur le block *(remplace l'icône)*
  - `header_attrs` : Liste des attributs à ajouter sur le header du block (tag `<div>`)
  - `content_attrs` : Liste des attributs à ajouter sur le corps du block (tag `<div class="q-card-section">`)
  - `card_attrs` : Liste des attributs à ajouter sur le parent du block (tag `<div class="q-card">`)
  - `content` : Le body du tag est conservé
- `vu:grid` : Déclare une mise en page de grille
  - `cols` : Nombre de colonnes. Par défaut : 2
  - `dense` : Applique un mode *dense* réduisant la taille des gutters
  - `contentTags` : Le contenu du tag est conservé. Chaque élément est posé dans un `<div>` avec la largeur attendue. (on force une seule colonne sous le breakpoint **xs**)
- `vu:grid-cell` : Déclare une cellule spécifique d'une **grid**
  - `col` : Nombre de colonnes de la cellule
  - `class` : Classe CSS de la cellule  
  - `div_attrs` : Liste des attributs à ajouter sur le corps de la cellule (tag `<div>`)
  - `content` : Le body du tag est conservé  
- `vu:messages` : Composant ajoutant la liste des messages globaux issus d'un traitement qui ont été ajoutés dans le contexte (**uiMessageStack** avec Errors, Warnings, Info et Success)  
- `vu:modal` : Pose le conteneur de modal, pouvant être utilisé ensuite dans l'écran.
  - `componentId` : Nom du composant, utilisé pour cibler la modale en Js
  - `title` : Titre de la modale
  - `closeLabel` : Libellé de la fermeture de la modale
  - `srcUrl` : Url de la modale (optionnelle, habituellement passée par le script d'ouverture)  
  - `iframe_attrs` : Liste des attributs à ajouter sur l'iframe
  - `modal_attrs` : Liste des attributs à ajouter sur la modale (tag `<q-dialog>`)

!> `componentStates` est réinitialisé à chaque requête (`new ComponentStates()` dans `prepareContext`/`preInitContext`). Les états des composants ne persistent plus entre requêtes : `opened = false` dans un callback AJAX fonctionne car tout reste côté client.

Exemple d'utilisation d'une modale :
```HTML
  <q-btn round icon="edit" label="View detail" th:@click="|openModal('dossierDetailModal', '@{/projet/dossier/}' + props.row.dossierId , {'successCallback' : 'onDossierSuccess' })|"></q-btn>

  <vu:modal componentId="dossierDetailModal" title="Dossier" iframe_width="800" iframe_height="400"  />
      
  <script type="text/javascript">
    function onDossierSuccess() {
      VUiPage.$data.componentStates.dossierDetailModal.opened = false;
      VUiPage.httpPostAjax("[[@{/projet/dossier/_reloadDossiers}]]", {});
    }
  </script>
```

- `vu:content` : Tag utilisé dans les composants pour marquer l'insertion du `content` (ie : le body du tag lors de l'utilisation de ce composant). Le body peut être utilisé pour définir le rendu par défaut.
- `vu:content-item` : Tag utilisé dans les composants pour marquer l'insertion du `contentItem`. Utilisé dans les cas particuliers où les composants placés dans le corps d'un autre composant doivent être interprétés séparément. Le cas d'exemple est le composant `grid`. Pour être utilisé correctement, il faut que le composant parent ait un attribut contentTags, pose une boucle dessus avec pour nom d'item `contentItem`. (cf. [grid](https://raw.githubusercontent.com/vertigo-io/vertigo-libs/master/vertigo-ui/src/main/resources/io/vertigo/ui/components/quasar/layout/grid.html) )
- `vu:slot` *tag* : Composant permettant de passer le contenu d'un slot au composant parent. Les slots du composant parent sont référencés par le suffixe `_slot`.
  - `name` : Nom du slot
  - `content` : Le body du tag est passé au composant parent et sera inséré soit avec l'attribut `vu:slot` soit le tag `<vu:content-slot />`  
- `vu:slot` *attribute* : Attribut utilisé dans les composants pour marquer l'insertion du slot. Le tag est conservé. Équivalent d'un `th:include="${my_slot}"`.
  - `value` : Nom du slot (Ex: `vu:slot="top_left_slot"`)
- `vu:content-slot` : Tag utilisé dans les composants pour marquer l'insertion du `slot`. Ce tag est remplacé par le slot. Le body peut être utilisé pour définir le rendu par défaut.
  - `name` : Nom du slot

### Composants Vertigo-UI : utils

Ces composants sont des composants techniques.
Les composants `include-data-*` ont tous le même rôle : ils indiquent au serveur de transférer une donnée du contexte serveur (`CTX`) dans le contexte Vue (objet `vueData`).
Cette stratégie permet d'assurer que seules les données utiles sont poussées côté client. La plupart du temps ils ne sont pas utilisés directement, car ils sont posés par les composants `inputs` qui en ont besoin.
Ils restent utiles pour ajouter précisément des données dans le `vueData`, pour des composants vue spécifiques par exemple.

- `vu:include-data` : Inclut le champ d'un objet
  - `object` : Nom de l'objet du contexte
  - `field` : Nom du champ
  - `modifiable` : Indique que le champ est modifiable côté client et peut être renvoyé au serveur
  - `modifiableAllLines` : Indique que toutes les lignes sont modifiables
- `vu:include-data-primitive` : Inclut une donnée primitive du contexte
  - `key` : Clé de la donnée
  - `modifiable` : Indique que le champ est modifiable côté client et peut être renvoyé au serveur
- `vu:include-data-map` : Inclut le champ d'un objet et applique une dénormalisation sur sa valeur (traduit un id en libellé par exemple)
  - `object` : Nom de l'objet du contexte
  - `field` : Nom du champ
  - `list` : Liste du mapping à appliquer
  - `listKey` : Champ clé de la liste du mapping
  - `listDisplay` : Champ libellé de la liste du mapping
- `vu:include-data-protected` : Inclut le champ d'un objet. La valeur posée côté client est protégée (non en clair et non modifiable), la valeur réelle reste côté serveur. Ce système est utilisé pour les identifiants de fichier par exemple.
  - `object` : Nom de l'objet du contexte
  - `field` : Nom du champ
- `vu:utext` : Tag.processor appliquant `th:utext` **et** `v-pre` automatiquement. Permet d'afficher du HTML dynamique au contenu non-trusté en protégeant contre les injections XSS VueJS. Le `v-pre` empêche VueJS de compiler le contenu injecté.
  - `content` : Contenu HTML traité par le tag processor
- `vu:vue-data` : Pose les données de vue pour VueJS. **Ne doit pas être utilisé directement**, il est posé par `vu:page`


### Composants Vertigo-UI : inputs

Ces composants sont les composants principaux de construction des formulaires des applications.
Pour simplifier l'écriture des écrans, la plupart gèrent le `viewMode` afin de proposer un rendu dépendant du mode **Edit** ou du mode **ReadOnly**.
Les composants en **Edit** gèrent également nativement les messages d'erreurs issus des contrôles de validation.

- `vu:label` : Composant label
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `other_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
- `vu:text-field` : Composant champ de texte
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `suffix` : Surcharge du suffixe
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-input>`)
- `vu:text-area` : Composant zone de texte
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-input>`)
- `vu:autocomplete` : Composant d'auto-complétion : choix dans une liste à partir du libellé, qui affecte la valeur au champ
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `list`* : Nom de la liste du contexte
  - `valueField` : Nom du champ de la liste utilisée comme valeur, à affecter dans l'objet
  - `labelField` : Nom du champ de la liste utilisée comme label
  - `componentId` : id du composant VueJS
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-select>`)
- `vu:checkbox` : Composant case à cocher
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-checkbox>`)  
- `vu:checkbox-inline` : Case à cocher avec son libellé à côté, sur toute la largeur (« J'accepte les conditions… »), comme pour un recueil de consentement ; `vu:checkbox` place le libellé dans la colonne des libellés du formulaire. En lecture, la case est désactivée (l'accord donné reste visible) et sa valeur n'est pas envoyée. `vu:checkbox-inline-edit` reste modifiable même dans une page en lecture (un consentement à donner sur une page récapitulative) ; `vu:checkbox-confirm`, déprécié (il n'affichait aucune confirmation), en est l'ancien nom
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `required` : Surcharge du caractère obligatoire
  - `label_attrs` : Liste des attributs à ajouter sur le cadre du champ (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur la case (tag `<q-checkbox>`)
- `vu:select` : Composant de sélection par une combobox
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `list`* : Nom de la liste du contexte
  - `valueField` : Nom du champ de la liste utilisée comme valeur, à affecter dans l'objet
  - `labelField` : Nom du champ de la liste utilisée comme label
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-select>`)
- `vu:select-multiple` : Composant de sélection multiple par une combobox
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `list`* : Nom de la liste du contexte
  - `valueField` : Nom du champ de la liste utilisée comme valeur, à affecter dans l'objet
  - `labelField` : Nom du champ de la liste utilisée comme label
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-select>`)
- `vu:radio` : Composant de sélection par une liste de boutons radio
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `list`* : Nom de la liste du contexte
  - `valueField` : Nom du champ de la liste utilisée comme valeur, à affecter dans l'objet
  - `labelField` : Nom du champ de la liste utilisée comme label
  - `layout` : Mise en forme du radio : `horizontal` ou `vertical`
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-radio>`)
- `vu:date` : Composant de sélection de date
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `format` : Format d'affichage de la date (par défaut `DD/MM/YYYY`). La valeur est toujours stockée et échangée en ISO `YYYY-MM-DD`.
  - `date_attrs` : Liste des attributs à ajouter sur la date (tag `<q-date>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-input>`)
- `vu:datetime` : Composant de sélection de date/time
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `format` : Format d'affichage de la date/heure (par défaut `DD/MM/YYYY HH:mm`). La valeur est toujours stockée et échangée en ISO `YYYY-MM-DDTHH:mm`.
  - `date_attrs` : Liste des attributs à ajouter sur la date (tag `<q-date>`)
  - `time_attrs` : Liste des attributs à ajouter sur l'heure (tag `<q-time>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-input>`)
- `vu:knob` : Composant graphique de modification de valeur numérique
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `min` : Valeur minimum
  - `max` : Valeur maximum
  - `step` : Pas des modifications de la valeur
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-knob>`)
- `vu:slider` : Composant graphique de modification de valeur numérique
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `min` : Valeur minimum
  - `max` : Valeur maximum
  - `step` : Pas des modifications de la valeur
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-slider>`)
- `vu:chips-autocomplete` : Composant d'ajout d'une liste de tags par auto-complétion
  - `object`* : Nom de l'objet du contexte
  - `field`* : Nom du champ
  - `label` : Surcharge du label
  - `list`* : Nom de la liste du contexte
  - `valueField` : Nom du champ de la liste utilisé comme valeur, à affecter dans l'objet, et affiché dans les tags (par défaut le champ d'affichage de la liste)
  - `minQueryLength` : Nombre de caractères saisis avant d'interroger le WebService (par défaut `2`, avec `staticData="false"`)
  - `componentId` : id du composant VueJS
  - `staticData` : `true` par défaut : la liste du contexte est envoyée dans la page et filtrée dans le navigateur ; `false` : les valeurs sont cherchées pendant la saisie par le WebService `@{/autocomplete/_searchFullText}`
  - `filterFunction` : Fonction JavaScript qui filtre les éléments de la liste proposés (avec les données statiques)
  - `required` : Surcharge du caractère obligatoire
  - `label_attrs` : Liste des attributs à ajouter sur le label (tag `<q-field>`)
  - `input_attrs` : Liste des attributs à ajouter sur le champ de saisie (tag `<q-select>`)
- `vu:fileupload` : Composant d'ajout de fichier (contrairement aux autres composants de saisie, l'id du fichier n'est pas stocké dans un objet métier)
  - `url`* : Url du WebService d'upload
  - `key`* : Clé du contexte réceptionnant les fichiers
  - `multiple` : Indique si on autorise plusieurs fichiers
  - `maxFileSize` : Taille maximum par fichier en MB (ex: `5`)
  - `maxTotalSize` : Taille maximum totale de tous les fichiers
  - `maxFiles` : Nombre maximum de fichiers autorisés
  - `accept` : Filtre MIME des fichiers acceptés (ex: `"image/*,.pdf"`)
  - `uploader_attrs` : Liste des attributs à ajouter sur le composant upload (tag `v-file-upload-quasar`)
- `vu:fileupload-dropzone` : Zone de dépôt de fichiers par glisser-déposer
  - `fileComponentId`* : Identifiant obligatoire liant la zone de dépôt au composant d'upload correspondant
- `vu:v-fileupload` : Composant d'ajout de fichiers (composant Vue `v-file-upload`), présenté comme un champ avec son libellé (pendant Quasar de `vu:dsfr-v-fileupload`)
  - `url`* : Url du WebService d'upload
  - `downloadUrl` : Url de téléchargement d'un fichier, suivie de son identifiant (défaut : `url` + `/download/`)
  - `object` + `field` : Champ d'un objet du contexte recevant les fichiers ; le libellé est celui du champ
  - `key` : Clé du contexte recevant les fichiers (liste de fichiers sans objet) ; `label` est alors obligatoire en édition
  - `label` : Libellé (surcharge celui du champ)
  - `required` : Surcharge du caractère obligatoire
  - `multiple` : Indique si on autorise plusieurs fichiers
  - `label_attrs` : Liste des attributs à ajouter sur le cadre du champ (tag `<q-field>`)
  - `uploader_attrs` : Liste des attributs à ajouter sur le composant upload (tag `v-file-upload`)
- `vu:v-fileupload-simple` (par `key`) et `vu:v-fileupload-simple-object` (par `object` + `field`) : variantes compactes de `vu:v-fileupload`, mêmes paramètres

> Pour adapter leur rendu ces composants utilisent des mécanismes particuliers.
> Globalement un composant **Vertigo-UI : inputs** s'écrit ainsi :

```XML
<th:block th:fragment="label-edit(object,field, label, other_attrs)" vu:alias="label" vu:selector="${viewMode=='edit'}" >
  <vu:content/>
</th:block> 

<th:block th:fragment="label-read(object, field, label, other_attrs)" vu:alias="label" vu:selector="${viewMode=='read'}" >
  <vu:content/>
</th:block> 
```

> - Le `th:fragment` nomme le composant particulier et ses paramètres.
> - le `vu:alias` nomme l'alias du composant, c'est souvent ce nom qui est utilisé dans les pages
> - le `vu:selector` est une expression qui est évaluée dans le contexte du composant et permet de sélectionner le fragment à utiliser lorsque l'on utilise l'alias
> - les fragments `-edit`/`-read` (ex. `vu:select-edit`, `vu:select-read`, `vu:text-field-read`) peuvent être appelés directement pour forcer le mode de rendu sans dépendre de `viewMode`


### Composants Vertigo-UI : collections
- `vu:cards` : Génère une liste de card. Lors du rendu d'une card, vous pouvez utiliser l'attribut VueJS `item` pour récupérer l'objet courant.
  - `list`* : Nom de la liste du contexte
  - `componentId`* : Identifiant du composant (état de la pagination côté client)
  - `rowsPerPage` : Nombre d'éléments par page (défaut `15`)
  - `showMore` : **boolean** (défaut `false`) : un bouton « voir plus » ajoute les éléments suivants ; sinon une pagination (`q-pagination`) passe d'une page à l'autre
  - `showMoreLabel` : Libellé du bouton « voir plus » (défaut `Show more`)
  - `selectable` : **boolean** (défaut `false`) : éléments sélectionnables
  - `rowKey` : Champ identifiant un élément (défaut : l'identifiant de la liste)
  - `sortUrl` : Url de tri côté serveur
  - `cardClass` : Classes du bloc de chaque card (ex. `col-4`, `col-lg-3 col-md-6 col-xs-12`)
  - `pagination_attrs` : Liste des attributs à ajouter sur la pagination (tag `<q-pagination>`), ex. `pagination_color="secondary"`
  - `qcard_attrs` : Liste des attributs à ajouter sur chaque card (tag `<q-card>`)
- `vu:collection` : Base de `vu:list` et `vu:cards` : pose l'état de la liste côté client et, sous le contenu, le bouton « voir plus » ou la pagination. Mêmes paramètres `list`, `componentId`, `rowsPerPage`, `showMore`, `showMoreLabel`, `selectable`, `sortUrl` et `pagination_attrs`
- `vu:field-read`
- `vu:list` : Génère une liste (`q-list`) ; chaque élément est un `q-item`, l'objet courant est `item`.
  - Mêmes paramètres que `vu:cards` (`list`*, `componentId`*, `rowsPerPage`, `showMore`, `showMoreLabel`, `selectable`, `rowKey`, `sortUrl`, `pagination_attrs`)
  - `separator` : **boolean** : un séparateur entre les éléments
  - `listClass` : classes ajoutées sur la liste (tag `<q-list>`)
  - `item_attrs` : Liste des attributs à ajouter sur chaque élément (tag `<q-item>`)

> `vu:list` et `vu:cards` affichent des données de la liste côté client : la page inclut les champs affichés avec `vu:include-data` (ex. `<vu:include-data object="movies" field="title"/>`).
- `vu:search`
- `vu:facets`


### Composants Vertigo-UI : tables
- `vu:table` : Génère un tableau. Lors du rendu d'une ligne, vous pouvez utiliser l'attribut VueJS `props.row` pour récupérer l'objet courant.
  - list
  - componentId
  - selectable
  - rowKey
  - rowsPerPage
  - sortUrl
  - navOnRow
  - color
  - tableClass
  - autoColClass
  - top_right_slot
  - top_left_slot
  - actions_slot
  - tr_attrs
  - other_attrs
- `vu:column`
  - list
  - field
  - name
  - label
  - align
  - sortable
  - class
  - td_attrs

### Composants Vertigo-UI : buttons
- `vu:button` : Pose un bouton d'action (tag `<q-btn>`), dont le comportement (ex. `@click`) est porté par les attributs passés — complément de `vu:button-link` (url) et `vu:button-submit` (formulaire)
   - label : libellé du bouton
   - icon : icône du bouton
   - color : couleur du bouton (par défaut `primary`)
   - text-color : couleur du texte du bouton
   - title : libellé pour l'accessibilité
   - v-title : libellé pour l'accessibilité (variante réactive VueJS)
   - other_attrs : tous autres attributs. Posés sur le `<q-btn>`
- `vu:button-confirm` : Pose un bouton d'action avec une popin de confirmation (tag `<q-btn>` ouvrant un `q-dialog`)
   - actions_slot : slot des boutons d'annulation et de confirmation
   - key : clé d'instance de la popin (suffixe du ref interne, défaut `props?.rowIndex`)
   - label : libellé du bouton
   - icon : icône du bouton
   - color : couleur du bouton (par défaut `primary`)
   - text-color : couleur du texte du bouton
   - title : libellé pour l'accessibilité
   - v-title : libellé pour l'accessibilité (variante réactive VueJS)
   - confirmMessage : message de confirmation
   - labelOk : libellé du bouton OK (par défaut Oui)
   - labelCancel : libellé du bouton annuler (par défaut Non)
   - ok_attrs : tous autres attributs. Posés sur le bouton OK de la confirmation
   - other_attrs : tous autres attributs. Posés sur le `<q-btn>` (pas sur le bouton interne de confirmation)
- `vu:button-link` : Pose un bouton de type lien (tag `<q-btn type="a">`)
   - label : libellé du bouton
   - icon : icône du bouton
   - url : url du lien
   - title : libellé pour l'accessibilité
   - disabled : **boolean** si le bouton est désactivé
   - other_attrs : tous autres attributs. Posés sur le `<q-btn>`
- `vu:button-link-confirm` : Pose un bouton de type lien avec une popin de confirmation (tag `<q-btn type="a">`)
   - actions_slot : slot des boutons d'annulation et de confirmation
   - label : libellé du bouton
   - icon : icône du bouton
   - url : url du lien
   - title : libellé pour l'accessibilité
   - disabled : **boolean** si le bouton est désactivé
   - confirmMessage : Message de confirmation
   - labelOk : libellé du bouton OK (par défaut Oui)
   - labelCancel : libellé du bouton annuler (par défaut Non)
   - other_attrs : tous autres attributs. Posés sur le `<q-btn>` (pas sur le bouton interne de confirmation)
- `vu:button-submit` : Pose un bouton de type submit (tag `<q-btn type="submit">`)
   - label : libellé du bouton
   - icon : icône du bouton
   - action : nom de l'action associée
   - title : libellé pour l'accessibilité
   - other_attrs : tous autres attributs. Posés sur le `<q-btn>`

- `vu:button-submit-confirm` : Pose un bouton de type submit (tag `<q-btn type="submit">`)
   - actions_slot : slot des boutons d'annulation et de confirmation
   - label : libellé du bouton
   - icon : icône du bouton
   - action* : nom de l'action associée
   - title : libellé pour l'accessibilité
   - formId* : identifiant du formulaire (nécessaire car la popin est hors du formulaire)
   - confirmMessage : Message de confirmation
   - labelOk : libellé du bouton OK (par défaut Oui)
   - labelCancel : libellé du bouton annuler (par défaut Non)
   - other_attrs : tous autres attributs. Posés sur le `<q-btn>` (pas sur le bouton interne de confirmation)

- `vu:buttons-group` : Regroupe les boutons d'action d'une page : selon la place disponible, les premiers sont affichés en ligne, les suivants dans un menu ouvert par un bouton « … »
   - xs, sm, md, lg, xl : nombre de boutons affichés en ligne pour chaque taille d'écran Quasar (xs < 600px, sm < 1024px, md < 1440px, lg < 1920px, xl) ; tous par défaut, une taille non précisée suit la suivante (ex. `sm="0" md="2"` : aucun bouton en ligne en xs et sm, 2 en md, tous en lg et xl)
   - moreLabel : libellé du bouton « … » (accessibilité)
   - color, textColor : couleurs du bouton « … »
   - btn_attrs : liste des attributs à ajouter sur le bouton « … » (tag `<q-btn>`)
   - les boutons du groupe sont des composants `vu:` (`vu:button`, `vu:button-link`…) : ils reçoivent les classes de visibilité par taille d'écran. Un bouton écrit directement (`<q-btn>`) ne les reçoit pas : il reste affiché en ligne à toutes les tailles, et il est répété dans le menu « … » quand son rang l'y place

## Composants Vertigo-UI DSFR

Les composants `vu:dsfr-*` rendent les composants du DSFR : ceux de vue-dsfr et les composants DSFR de Vertigo (voir [Écosystème UI](/extensions/ui-ecosystem)). Ils s'utilisent avec le thème DSFR, chargé par le paramètre `useDsfr` de `vu:head` / `vu:head-meta`, et suivent les mêmes conventions que les composants Vertigo-UI : paramètres, slots, attributs `*_attrs`, fragments `-edit` / `-read` des champs de saisie.

Une page DSFR utilise aussi les composants Vertigo-UI qui ne dépendent pas du thème : `vu:page`, `vu:head`, `vu:head-meta`, `vu:form`, `vu:content`, `vu:slot`, `vu:content-slot`, `vu:include-data` (et ses variantes), `vu:utext`, `vu:search`, `vu:field-read`.

Composants disponibles :
- layout : `vu:dsfr-accordion`, `vu:dsfr-accordions-group`, `vu:dsfr-block`, `vu:dsfr-breadcrumb`, `vu:dsfr-breadcrumb-el`, `vu:dsfr-card`, `vu:dsfr-dialog`, `vu:dsfr-grid`, `vu:dsfr-grid-cell`, `vu:dsfr-grid-break`, `vu:dsfr-header`, `vu:dsfr-header-nav-item`, `vu:dsfr-header-nav-item-menu`, `vu:dsfr-header-quick-link`, `vu:dsfr-header-skip-link`, `vu:dsfr-messages`, `vu:dsfr-modal`, `vu:dsfr-tab`, `vu:dsfr-tab-list`, `vu:dsfr-tabnav`, `vu:dsfr-tabnav-list`
- inputs : `vu:dsfr-label`, `vu:dsfr-text-field`, `vu:dsfr-text-area`, `vu:dsfr-autocomplete`, `vu:dsfr-checkbox`, `vu:dsfr-checkbox-multiple`, `vu:dsfr-select`, `vu:dsfr-select-multiple`, `vu:dsfr-radio`, `vu:dsfr-date`, `vu:dsfr-datetime`, `vu:dsfr-slider`, `vu:dsfr-geolocation`, `vu:dsfr-v-fileupload`, `vu:dsfr-v-fileupload-dropzone`
- collections : `vu:dsfr-facets`
- tables : `vu:dsfr-table`, `vu:dsfr-column`, `vu:dsfr-column-header`
- boutons et menus : `vu:dsfr-button`, `vu:dsfr-button-link`, `vu:dsfr-button-submit`, `vu:dsfr-button-submit-confirm`, `vu:dsfr-action`, `vu:dsfr-action-group`, `vu:dsfr-list-actions-item`, `vu:dsfr-menu`, `vu:dsfr-menu-link`, `vu:dsfr-header-menu`

### Composants Vertigo-UI DSFR : tables
- `vu:dsfr-table` : Génère un tableau DSFR (composant Vue `dsfr-custom-data-table`). Lors du rendu d'une cellule, l'attribut VueJS `cell` donne l'objet de la ligne courante.
  - list : clé de la liste dans le contexte de vue
  - componentId : identifiant de l'état du composant (obligatoire)
  - title : titre du tableau (`title` ou `v-title` obligatoire)
  - v-title : titre du tableau (variante réactive VueJS)
  - subtitle : sous-titre affiché sous le titre
  - v-subtitle : sous-titre (variante réactive VueJS)
  - dontUseHeading : **boolean** le titre n'est pas un titre de section (`h1` à `h6` selon l'imbrication des blocs)
  - noHeader : **boolean** masque l'en-tête (titre, sous-titre, `top_left_slot` et `top_right_slot`)
  - selectable : **boolean** lignes sélectionnables (défaut `false`)
  - pagination : **boolean** pagination (défaut `true`)
  - rowKey : champ identifiant des lignes (défaut : l'id de la liste)
  - rowsPerPage : nombre de lignes par page (défaut `10`)
  - sortUrl : url du tri côté serveur (exclusif avec `sortBy`)
  - sortBy : champ de tri initial, côté client
  - descending : **boolean** tri initial décroissant (avec `sortBy`)
  - noResultLabel : libellé d'une liste vide (défaut `Aucun résultat`)
  - top_left_slot : slot au-dessus du tableau, à gauche
  - top_right_slot : slot au-dessus du tableau, à droite
  - actions_slot : slot des actions de chaque ligne, dans une dernière colonne
  - header_slot : slot du contenu des cellules d'en-tête
  - display_actions_slot : slot des actions qui modifient l'affichage du tableau (choix des colonnes...), placé dans le pied, à côté du nombre de lignes par page ; affiché aussi sans pagination
  - table_slot : contenu passé tel quel au composant Vue (ses slots `<template #...>`)
  - table_attrs : tous les autres attributs. Posés sur le `<dsfr-custom-data-table>`

  > Le pied du tableau suit le tableau du DSFR : une zone de début (nombre de lignes, nombre de lignes par page, actions d'affichage) et une zone centrale (numéro de page, pagination).
- `vu:dsfr-column`
  - list
  - field
  - name
  - hide-label
  - label
  - align
  - sortable
  - sortField
  - datetimeFormat
  - class
  - td_attrs

## Composants VueJS Vertigo-UI

- `vueData`
- `v-notifications`
- `v-comments`
- `v-scroll-spy`
- `v-json-editor`
- `v-chatbot`

## Pour les experts

### Managers & Configuration

Le module vertigo-ui ne dispose pas de `XxxFeatures.java` dédié. Les composants UI sont activés par la classe de Features applicative, qui étend la classe abstraite `DefaultUiModuleFeatures`. L'activation UI (ajout du `VSpringMvcConfigDefinitionProvider` avec les paramètres `name`, `packages` et `componentDirs`, dont les valeurs sont dérivées du package racine du module applicatif (aucun paramètre à fournir manuellement)) est déclenchée par l'appel `addUi()`, effectué par le `buildFeatures()` **hérité** de `DefaultUiModuleFeatures` : en forme minimale, la classe applicative ne surcharge pas `buildFeatures()` ; si elle doit y ajouter ses propres providers, la surcharge DOIT commencer par `super.buildFeatures()` (sinon aucun DAO/Service/WebService du module n'est enregistré). En effet, `DefaultUiModuleFeatures` hérite de `ModuleDiscoveryFeatures` : ce `buildFeatures()` hérité enregistre aussi automatiquement les composants du package du module (voir [Configuration](/basic/configuration#configuration-par-features-api-java)).

### ViewContext

`ViewContext` est l'objet central de la couche UI, représentant le contexte d'une page. Il permet de publier et lire des objets, listes et primitives entre le contrôleur et la vue.

| Méthode | Description |
|---|---|
| `publishDto` | Publie un objet formulaire (DtObject) dans le contexte |
| `readDto` | Lit et valide l'objet formulaire (lève `ValidationUserException` en cas d'erreur de validation) |
| `publishDtList` | Publie une liste (DtList) dans le contexte |
| `publishDtListModifiable` | Publie une liste modifiable |
| `publishMdl` | Publie une liste de référence (Master Data List) |
| `publishFacetedQueryResult` | Publie le résultat d'une recherche à facettes |
| `getUiObject` / `getUiList` | Récupère les données telles que reçues depuis l'IHM |
| `ViewContextMap` | Map typée pour accéder aux éléments du contexte via `ViewContextKey` |
| `ViewContextUpdateSecurity` | Contrôle la sécurité des mises à jour du contexte |

### Spring MVC

| Composant | Description |
|---|---|
| `VSpringWebConfig` | Configuration Spring MVC de base |
| `VSpringMvcConfigDefinition` | Définition de la configuration MVC |
| `AbstractVSpringMvcController` | Controller parent à étendre |
| `VSpringMvcControllerAdvice` | Gestion globale des exceptions et données partagées |
| `VSpringMvcExceptionHandler` | Gestionnaire d'exceptions centralisé |
| `VSpringMvcUiMessageStack` | Pile de messages UI pour le **rendu** des erreurs |
| `VRequestToViewNameTranslator` | Traduction des requêtes vers les noms de vues |
| `VertigoLocaleResolver` | Résolution de la locale par utilisateur |

#### Argument Resolvers

| Resolver | Type Supporté |
|---|---|
| `ViewContextReturnValueAndArgumentResolver` | `ViewContext` (lecture et retour) |
| `ViewAttributeMethodArgumentResolver` | Objets annotés `@ViewAttribute` |
| `UiMessageStackMethodArgumentResolver` | `UiMessageStack` |
| `UserSessionMethodArgumentResolver` | Session utilisateur |
| `DtListStateMethodArgumentResolver` | `DtListState` (tri, pagination) |
| `VFileMethodArgumentResolver` | `VFile` (avec `@QueryParam`) |
| `FileInfoURIConverter` | `FileInfoURI` (conversion URI protégée) |
| `VegaJsonHttpMessageConverter` | Conversion JSON Vega |

#### Return Value Handlers

| Handler | Type Retour |
|---|---|
| `VFileReturnValueHandler` | `VFile` |
| `UiFileInfoReturnValueHandler` | `UiFileInfo` |
| `FileInfoURIConverterValueHandler` | `FileInfoURI` |

#### Interceptors

| Interceptor | Priorité | Description |
|---|---|---|
| `VSpringMvcAuthorizationInterceptor` | — | Vérification `@Secured` sur les contrôleurs |
| `VSpringMvcViewContextInterceptor` | — | Initialisation du ViewContext |
| `VSpringMvcErrorInterceptor` | — | Interception et rendu des erreurs |
| `RateLimitingHandlerInterceptor` | — | Limitation de débit sur les requêtes MVC |
| `VAnnotationHandlerInterceptorImpl` | — | Interception basée sur `@VControllerInterceptor` |
| `VControllerInterceptorEngine` | — | Moteur d'exécution des intercepteurs |

### Thymeleaf

| Composant | Description |
|---|---|
| `VUiStandardDialect` | Dialecte Thymeleaf personnalisé (`vu:`) |
| `VuiResourceTemplateResolver` | Résolution de templates depuis classpath/webapp |
| `VSpringTemplateEngine` | Moteur de template Spring-thymeleaf configuré |

#### Composants `vu:` (dialecte Thymeleaf)

| Composant | Classe |
|---|---|
| `vu:named` | `NamedComponentDefinition`, `NamedComponentParser`, `NamedComponentElementProcessor` |
| `vu:content` | `ContentComponentProcessor` |
| `vu:content-item` | `ContentItemComponentProcessor` |
| `vu:content-slot` | `ContentSlotComponentProcessor` |
| `vu:slot` | `SlotComponentProcessor`, `SlotAttributeTagProcessor` |
| `vu:authz` | `AuthzAttributeTagProcessor` |
| `vu:once` | `OnceAttributeTagProcessor` |
| `vu:text` | `VuiTextTagProcessor` |
| Utilitaires | `FragmentUtil`, `ResourcePathFinder` |

!> **`vu:authz` en mode développement** : avec la variable de contexte `authz-dev`, les éléments non autorisés ne sont pas supprimés, ils sont affichés en état verrouillé. Cela permet de visualiser les autorisations (quels éléments sont masqués et pourquoi) et de tester la sécurité côté serveur en conditions de développement.

!> **Mode développement des gabarits** : le paramètre `THYMELEAF_DEV_MODE` (`true` par défaut) relit les gabarits à chaque requête (pas de cache : une modification est visible sans redémarrer) et journalise une fois, en WARN, chaque élément `vu:` sans composant (composant retiré ou renommé, faute de frappe : l'élément est sinon écrit tel quel et ignoré par le navigateur). Un WARN au démarrage rappelle ce mode : **en production, mettez `THYMELEAF_DEV_MODE=false`** (variable d'environnement, propriété système ou fichier de paramètres). Un projet peut aussi surcharger `VSpringWebConfig.isDevMode()`.

### UI Data Wrappers

| Classe | Description |
|---|---|
| `UiListUnmodifiable` | Liste en lecture seule |
| `BasicUiListModifiable` | Liste modifiable côté client |
| `UiMdList` | Liste de Master Data (référence) |
| `MapUiObject` | Objet UI sous forme de Map |
| `UiFileInfo` / `UiFileInfoList` | Informations fichier sécurisées |
| `ClusterUiList` | Liste pour l'affichage cluster |
| `UiSelectedFacetValues` | Facettes sélectionnées dans une recherche |
| `ComponentRef` / `ComponentStates` | Référence et état des composants Vue |
| `FormMode` | Mode de formulaire (edit/read) |
| `AjaxResponseBuilder` | Construction de réponses AJAX |
| `ProtectedValueUtil` / `FileInfoURIAdapter` | Encodage de valeurs protégées |

### Quasar Tree

| Classe | Description |
|---|---|
| `Tree` | Représentation d'un arbre |
| `TreeNode` / `TreeNodeData` | Nœud de l'arbre |
| `TreeBuilder` | Construction fluide d'arbres |
| `LevelContext` / `ListContext` | Contexte de rendu par niveau |

### Jetty Boot

| Classe | Description |
|---|---|
| `JettyBoot` | Démarrage du serveur Jetty embarqué |
| `JettyBootParams` | Paramètres de configuration de Jetty |
| `JettyBootParamsBuilder` | Construction des paramètres |
| `withSessionTimeoutMinutes` | Configure `setMaxInactiveInterval` sur la session HTTP (convertit minutes → secondes) |
| `KVSessionDataStoreFactory` | Fabricant de stockage de sessions Jetty |
| `KVSessionDataStore` | Stockage des sessions Jetty via KVStore |

### Compilation des templates VueJS

Les pages Vertigo-UI compilent leurs templates Vue dans le navigateur, à l'affichage de la page : c'est pourquoi la CSP d'une application Vertigo-UI, écrite par le projet (`cspPattern` du `ContentSecurityPolicyFilter`), doit autoriser `'unsafe-eval'` dans `script-src`.

Les classes `VuejsSsrFilter`, `VuejsSsrServletResponseWrapper` et `VuejsSsrResponseStream`, qui pré-compilaient ces templates côté serveur (paramètre `vuiSsr`), ne fonctionnent pas avec Vue 3 et sont dépréciées.

| Classe | Description |
|---|---|
| `VuejsSsrFilter` | Filtre Servlet de pré-compilation des templates VueJS côté serveur (déprécié) |
| `VuejsSsrServletResponseWrapper` | Wrapper de la réponse HTTP de ce filtre (déprécié) |
| `VuejsSsrResponseStream` | Flux de sortie de ce filtre (déprécié) |
| `UnAutoCloseTagsFilter` | Filtre pour corriger les tags ouverts en double |

### Exceptions

| Exception | Description |
|---|---|
| `ExpiredViewContextException` | Lancée quand le ViewContext est expiré |

### Configuration YAML

`DefaultUiModuleFeatures` est une classe abstraite : c'est la classe de base que le module applicatif étend pour activer les composants UI. L'activation de l'UI ne passe par aucune clé YAML : cf. la section « Managers & Configuration » ci-dessus (première section de la partie « Pour les experts ») pour le mécanisme (`DefaultUiModuleFeatures`, `addUi()`, avertissement `super.buildFeatures()`).

```java
package io.mars.basemanagement;

import io.vertigo.ui.impl.springmvc.config.DefaultUiModuleFeatures;

public class BasemanagementFeatures extends DefaultUiModuleFeatures<BasemanagementFeatures> {

    public BasemanagementFeatures() {
        super("basemanagement");
    }
}
```

Le module applicatif est ensuite simplement déclaré dans la configuration YAML (aucune feature `ui` à activer) :

```yaml
modules:
  io.mars.basemanagement.BasemanagementFeatures:
    features:
      - auth:
```
