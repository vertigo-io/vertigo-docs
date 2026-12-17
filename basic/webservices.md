# WebServices

Le module Vega de Vertigo permet la création simplifiée de WebServices REST donnant ainsi la possibilité à votre application de s'interconnecter facilement avec les écosystèmes applicatifs en proposant des services numériques sous forme d'API.

Ce module est également adapté à la création d'API REST consommées par les Single Page Applications.

Le format d'échange JSON a été privilégié pour sa popularité, mais également pour sa capacité à être facilement consommable par de nombreuses technologies. L'objectif visé par Vega étant l'ouverture de l'application au monde, autant utiliser le format d'échange le plus largement adopté pour l'ouvrir au plus grand nombre.

## Configuration

Afin d'utiliser les fonctionnalités de Vega il convient d'ajouter à la configuration de l'application ce module.
Pour plus de détails vous pouvez vous rapporter au chapitre dédié à la [configuration](/basic/configuration) de l'application.

Vega propose deux méthodes de fonctionnement :

- sous forme de filtre de servlet, dans le cas où l'application fonctionne dans un conteneur de servlet (par exemple Tomcat)
- sous forme d'un serveur web embarqué (Jetty) dans le cas d'un Jar exécutable



### Cas du filtre de servlet

Voici une configuration YAML typique d'une application utilisant le module Vega et le connecteur vers Javalin

```yaml
modules:
  io.vertigo.connectors.javalin.JavalinFeatures:
    features:
      - standalone:
  io.vertigo.datamodel.DataModelFeatures:
  io.vertigo.vega.VegaFeatures:
    features:
        - webservices:
    featuresConfig:
        - webservices.javalin:
            apiPrefix: /api
        - webservices.security:
        - webservices.swagger:
```

D'autre part voici le filtre à ajouter dans la configuration du conteneur (web.xml) dans ce cas de figure :

```xml
<filter>
		<filter-name>VegaJavalinFilter</filter-name>
		<filter-class>io.vertigo.vega.plugins.webservice.webserver.javalin.VegaJavalinFilter</filter-class>
	</filter>
<filter-mapping>
	<filter-name>VegaJavalinFilter</filter-name>
	<url-pattern>/api/*</url-pattern>
</filter-mapping>
```

!> Ici nous avons choisi d'utiliser un préfixe pour l'ensemble des routes de webservices `/api`. C'est une pratique que nous encourageons car elle permet d'éviter des conflits de nommage.

#### AbstractFilter

Tout filtre dérivant d'`AbstractFilter` supporte deux paramètres de filtrage par URL :

- `url-include-pattern` : restreint le filtre aux URLs correspondant au pattern
- `url-exclude-pattern` : exclut les URLs correspondant au pattern

### Cas du serveur web embarqué

Voici une configuration YAML typique d'une application utilisant le module Vega avec le mode serveur embarqué

```yaml
modules:
  io.vertigo.connectors.javalin.JavalinFeatures:
    features:
      - embeddedServer:
          port: 8080
  io.vertigo.datamodel.DataModelFeatures:
  io.vertigo.vega.VegaFeatures:
    features:
        - webservices:
    featuresConfig:
        - webservices.javalin:
            apiPrefix: /api
        - webservices.security:
        - webservices.swagger:
```



> Pour connaître l'intégralité des fonctionnalités disponibles se rapporter au chapitre dédié à [Vega](/extensions/vega)

## Création d'un WebService

Un webservice est un moyen de mettre à disposition des données ou un service métier via une interface web.

Vega permet d'exposer sur le web une méthode Java et de définir le comportement de ce 'endpoint' via des annotations.

> Dans Vertigo nous privilégions la création de composants de type 'WebServices' qui regroupent dans une même classe les webservices offerts sur un même domaine métier ou fonctionnel.

Dans Vertigo, tout objet qui propose des services est un composant. Un webservice n'échappe pas à la règle, c'est donc un composant, mais avec ses spécificités.  

Ainsi, avant toute chose, la lecture du [chapitre](/basic/composants) dédié au composant est utile.

Un webservice est un composant qui doit implémenter l'interface `io.vertigo.vega.webservice.WebServices`

Ce marqueur en plus de permettre au développeur de différencier les composants selon leurs fonctionnalités et leurs usages, permet au module Vega d'identifier les composants dont les méthodes doivent être analysées pour être converties en WebServices.

Pour créer un webservice commençons par créer le composant qui accueillera les méthodes à publier :

```java

public class HelloWebServices implements WebServices {
	// methods will go there
	
}
```

Ensuite ajoutons la méthode qui va être exposée :

```java
public class HelloWebServices implements WebServices {

	@AnonymousAccessAllowed
	@GET("/hello")
	public String hello() {
		return "hello world";
	}

}
```

La méthode `hello` ne prend aucun argument et retourne une chaîne de caractères. Il s'agit donc d'un exemple minimal en guise de démonstration.

L'annotation `@GET` permet de spécifier

 -  la route qui sera utilisée : ici */hello*
  -  le verbe HTTP qui sera utilisé : ici *GET*

Il existe des annotations similaires pour les différents verbes HTTP : `@POST`, `@PUT`, `@DELETE`, `@PATCH`

> Pour en savoir plus sur les routes et les verbes vous pouvez vous référer à des bonnes pratiques que nous proposons [ici](https://github.com/vertigo-io/vertigo-core/wiki/routes).

Par souci de simplicité et de concision il est possible d'ajouter un préfixe à toutes les routes des méthodes d'une même classe en utilisant l'annotation `@PathPrefix` sur la classe.

!> Ici l'annotation `@AnonymousAccessAllowed` permet l'accès du webservice sans authentification. Des endpoints publics légitimes (services exposés au grand public, accès par token) peuvent l'utiliser volontairement : l'employer alors **avec prudence**, en restant conscient de l'exposition du webservice.

## Utilisation de paramètres

Afin d'aller plus loin dans la création d'un WebService, il est évidemment possible de complexifier les signatures de méthode et ainsi prendre en entrée des paramètres et retourner des objets et des collections d'objets.

Concernant les paramètres d'entrée et de sortie ils peuvent être de différentes natures

- Des primitives Java

- Des objets

- Des collections d'objets


Concernant les paramètres d'entrée il est possible de les récupérer depuis :

- l'URL : via l'annotation `@PathParam`
- les paramètres d'URL : via l'annotation `@QueryParam`
- le corps de la requête (au format JSON) : via l'annotation `@InnerBodyParam`
- un header : via l'annotation `@HeaderParam`

Concernant les paramètres de retour ces derniers seront automatiquement sérialisés (convertis) en format JSON.

Ainsi il est possible d'écrire par exemple les webservices suivants :

```java
@PUT("/movies/{id}")
public Movie updateMovie(final @PathParam("id") long id, final Movie movie) {
    movieServices.saveMovie(movie);
	return movieServices.getMovie(id);
}
```

```java
@POST("/movies/_search")
public FacetedQueryResult search(
    @InnerBodyParam("criteria") final String criteria,
	@InnerBodyParam("facets") final SelectedFacetValues selectedFacetValues,
	@InnerBodyParam("group") final Optional<String> clusteringFacetName,
    final DtListState dtListState) {
		return movieServices.searchMovies(criteria, selectedFacetValues, dtListState,
				clusteringFacetName);
}
```



Un DtObject reçu en JSON est contrôlé comme une saisie d'écran : formats des SmartTypes et validateurs, sinon réponse 422. `@IncludedFields` ou `@ExcludedFields` sur le paramètre limitent les champs que l'appelant peut modifier : un autre champ modifié est rejeté par une `VSecurityException` (réponse 403). Sur la méthode, ils filtrent les champs renvoyés. Voir les exemples de [Vega](/extensions/vega) et [Un même objet, de la base à l'écran](/basic/ui#meme-objet).
<!-- source : vertigo-vega DtObjectJsonConverter.java, UiObjectUtil.java (checkUnauthorizedFieldModifications : VSecurityException), ValidatorWebServiceHandlerPlugin.java (ValidationUserException), ExceptionWebServiceHandlerPlugin.java (422, 403), DefaultJsonSerializer.java (champs de la réponse filtrés) -->

## Sécurisation du WebService

Il est absolument indispensable de sécuriser les appels de webservices.

Afin de répondre à cet enjeu de sécurité de nombreux mécanismes sont disponibles dans Vega.

Par défaut l'ensemble des WebServices est accessible uniquement à un utilisateur authentifié. Il s'agit du premier niveau de sécurisation. Évidemment celui-ci est **nécessaire** mais **non suffisant**.

!> **Ne jamais déclarer `ComponentCmdWebServices` en production** : ce webservice d'introspection expose `GET /vertigo/components`, qui retourne le NodeConfig complet **avec les paramètres** (mots de passe LDAP, secrets de connexion...), le tout en `@AnonymousAccessAllowed`. Il n'est activé par **aucune** feature : il n'est présent que s'il a été déclaré explicitement dans la configuration — vérifier qu'il ne l'est pas sur les environnements de production. De même, réserver les features `webservices.swagger` et `webservices.catalog` aux environnements de développement/recette si elles ne sont pas indispensables : elles divulguent la surface complète de l'API.

Pour aller plus loin il est possible d'utiliser les fonctionnalités issues du module Vertigo-Account qui propose un modèle de sécurité qu'il est possible d'appliquer aux WebServices.

Il est ainsi possible de vérifier lors d'un appel de WebService :

- Que l'utilisateur authentifié possède un droit parmi les droits nécessaires pour être autorisé à l'appeler
- Que les entités (objets métiers au sens Vertigo) sont manipulables par l'utilisateur authentifié

```java
@Secured("Contact$read")
@GET("/{conId}")
public Contact read(@PathParam("conId") final long conId) {
	final Contact contact = contactDao.get(conId);
	return contact;
}
```

> Ici on vérifie que l'utilisateur connecté possède le droit **Contact$read** donc la capacité à lire des contacts

> L'annotation `@Secured` applique automatiquement le préfixe `Atz` au droit vérifié : le nom réellement contrôlé est donc `AtzContact$read`. La valeur indiquée est le nom d'autorisation d'opération `EntitéCamelCase$operation`, l'opération étant telle que déclarée dans la configuration de sécurité (typiquement en minuscule : `read`, `write`, `delete`...).
> <!-- source : AuthorizationAspect.java:L57-78, Authorization.java:L98 -->

```java
@PUT("/contactView")
public ContactView updateContactView(
    @SecuredOperation("write") final ContactView contactView) {
		return contactView;
}
```

> Ici on vérifie que l'utilisateur connecté possède l'autorisation d'écriture sur l'entité ContactView : le nom de l'opération est `write`, tel que déclaré dans la configuration de sécurité. Ce contrôle de sécurité dépend à la fois des attributs de l'utilisateur et du Contact. Il s'agit donc d'un contrôle de sécurité très fin.

> L'annotation `@SecuredOperation` porte le nom de l'opération **sans préfixe** : il s'agit d'un `OperationName` et non d'un nom d'autorisation `Atz...`. Le paramètre annoté doit être une entité (Entity).
> <!-- source : AuthorizationAspect.java:L66-78 -->

### `@SessionLess`

L'annotation `@SessionLess` (`io.vertigo.vega.webservice.stereotype.SessionLess`) s'applique à une **méthode** de webservice et ne porte aucun membre.
<!-- source : SessionLess.java:L32-35 -->

Son effet : **aucune session HTTP n'est créée ni liée** pour ce webservice. La session Vertigo est tout de même créée pour la sécurité, mais sans liaison au `HttpSession` ; si une `HttpSession` existe déjà, elle est réutilisée. Elle est conçue pour les services anonymes ou à faible consommation de ressources.
<!-- source : SessionLess.java:L27-30 -->

Concrètement, le scanner pose `needSession = false` sur le webservice et, à l'exécution, le handler de session `SessionWebServiceHandlerPlugin` (stack index 60) ne s'applique plus à ce webservice.
<!-- source : AnnotationsWebServiceScannerUtil.java:L141-142 -->
<!-- source : SessionWebServiceHandlerPlugin.java:L64 -->

> `@SessionLess` est **incompatible avec `@ServerSideSave`** : l'assertion « Session mandatory for serverSideState » est levée.
> <!-- source : WebServiceDefinition.java:L121-122 -->

## CORS (Cross-Origin Resource Sharing)

Le plugin `CorsAllowerWebServiceHandlerPlugin` permet de gérer les requêtes cross-origin. Il s'active via la fonctionnalité `webservices.cors`.

Les paramètres de configuration sont :

- `originCORSFilter` (obligatoire) : filtre les origines autorisées
- `methodCORSFilter` (optionnel) : filtre les méthodes HTTP autorisées, par défaut `GET, POST, DELETE, PUT, OPTIONS`

La validation des URIs est stricte : seules les URI complètes sans path ni query string sont acceptées.

## OIDC (OpenID Connect)

Vega supporte l'authentification OIDC via les interfaces et classes suivantes :

- `AppLoginHandler<T>` : interface de gestion de connexion applicative
- `OIDCAppLoginHandler` : marqueur pour un handler de connexion OIDC
- `WebAuthenticationPlugin<T>` : plugin d'authentification web générique
- `OIDCWebAuthenticationPlugin` : plugin d'authentification OIDC avec les paramètres :
   - `scopes` : les scopes OIDC à demander
   - `urlPrefix` : préfixe d'URL
   - `urlHandlerPrefix` : préfixe d'URL pour les handlers
   - `externalUrl` : URL externe de l'application
   - `connectorName` : nom du connecteur OIDC

### Brancher le handler de login applicatif (feature `authentication`)

En 4.4, le `SecurityFilter` injecte un `Optional<WebAuthenticationManager>` : si la feature `authentication` est active, la chaîne de sécurité (page de login, connexion, déconnexion) est pilotée par ce composant ; sinon le comportement classique s'applique, **401** si l'utilisateur n'est pas authentifié. L'ancien mécanisme — un init-param web.xml `delegate-authentication-handler-component` lu par le filtre `LegacySecurityFilter` de la 3.x — a disparu avec ce filtre dès 4.0 (suppression au commit `65db5ab049`, contenu dans le tag `vertigo-4.0.0`) ; l'interface `DelegateAuthenticationFilterHandler`, devenue obsolète et sans usage, subsiste en tant que trace dans le code. Le remplacement est la feature `authentication` + `appLoginHandler`.
<!-- source : SecurityFilter.java:L59-60, L96-121 -->

La feature `authentication` (méthode `withWebAuthentication(Param...)`) active le composant `WebAuthenticationManager` (implémentation `WebAuthenticationManagerImpl`) et expose le paramètre :
<!-- source : VegaFeatures.java:L194-199 -->

- `appLoginHandler` (String) : nom du composant applicatif à résoudre en `AppLoginHandler` via `Node.getNode().getComponentSpace().resolve(appLoginHandler, AppLoginHandler.class)`
<!-- source : WebAuthenticationManagerImpl.java:L63, L172, L183 -->

`AppLoginHandler<T>` est une **interface générique** :
<!-- source : AppLoginHandler.java:L28-62 -->

- `String doLogin(HttpServletRequest, Map<String, Object> claims, T rawResult, Optional<String> requestedUrl)` : à implémenter — retourne la page de redirection après un login réussi
- `default Optional<String> doLogout(HttpServletRequest)` : page de redirection après déconnexion (vide par défaut)
- `default void loginFailed(HttpServletRequest, HttpServletResponse)` : appelé en cas d'échec du login — renvoie par défaut **403**

C'est ce composant qui pilote la page de login applicative : les connexions OIDC, SAML et locale passent par lui.

Exemple de configuration :

```yaml
modules:
  io.vertigo.vega.VegaFeatures:
    features:
        - webservices:
        - authentication:
            appLoginHandler: monComposantLogin
```

## SAML2

Vega délègue l'authentification à un fournisseur d'identité (IdP) SAML 2.0 avec la feature `authentication.saml2` (plugin `SAML2WebAuthenticationPlugin`). La configuration est portée par le connecteur `vertigo-saml2-connector` : celle de l'application (le fournisseur de service, ou SP), ses clés, et la description de l'IdP. Un utilisateur authentifié est ensuite confié au handler de login applicatif (voir [Brancher le handler de login applicatif](/basic/webservices#brancher-le-handler-de-login-applicatif-feature-authentication)).

```yaml
modules:
  io.vertigo.connectors.saml2.SAML2Features:
    features:
      - saml:
          clientName: https://mon-app.example.fr/contexte
          externalUrl: ${externalUrl}
      - saml.certif.keystore:
          file: ${samlKeystoreFile}
          password: ${samlKeystorePassword}
          aliases: sp
      - saml.ip.metadata:
          metadataFile: ${samlIdpMetadataFile}
  io.vertigo.vega.VegaFeatures:
    features:
      - webservices:
      - authentication:
          appLoginHandler: monComposantLogin
      - authentication.saml2:
```

### Les routes

Le plugin publie trois routes sous `urlHandlerPrefix` (`/saml/` par défaut) :
- `callback` : l'IdP y poste sa réponse ;
- `logout` : la déconnexion ;
- `metadata` : les métadonnées SP de l'application, à fournir à l'IdP (son entityID `clientName`, l'url de callback, ses clés de signature et de chiffrement).

Paramètres du plugin : `urlHandlerPrefix`, `urlPrefix` (`/` par défaut : le plugin traite les requêtes dont le chemin commence par ce préfixe ; avec plusieurs plugins d'authentification, SAML2 et OIDC par exemple, leurs préfixes doivent être distincts) et `connectorName` (`main` par défaut, pour choisir parmi plusieurs connecteurs SAML).

### Feature `saml` : la configuration commune

| Paramètre | Défaut | Rôle |
|---|---|---|
| `clientName` | obligatoire | entityID de l'application, aussi l'audience attendue dans les assertions |
| `externalUrl` | aucun | url publique de l'application, contexte compris, absolue et sans `/` final : l'url de callback vaut `externalUrl` + `urlHandlerPrefix` + `callback`. Sans elle, l'url est déduite de la requête (le schéma lu dans `X-Forwarded-Proto`, l'hôte et le port de la requête), ce qui peut être faux derrière un reverse proxy (hôte ou port internes) |
| `cryptAssertion` | `true` | exige une assertion chiffrée ; `false` accepte aussi une assertion en clair |
| `clockSkewSeconds` | `180` | écart d'horloge toléré avec l'IdP, de 0 à 600 secondes |
| `checkAudience` | `true` | contrôle que l'audience de l'assertion est `clientName` |
| `checkDestination` | `true` | contrôle que la réponse et la confirmation de l'assertion visent l'url de callback |
| `checkInResponseTo` | `false` | contrôle que la réponse répond à une requête de la session de l'utilisateur |
| `signatureType` | `RSA-SHA256` | algorithme de signature des requêtes envoyées à l'IdP (`RSA-SHA1`, `RSA-SHA384`, `RSA-SHA512`) |
| `extractPublicKeyFromCertificate` | `false` | les métadonnées SP publient le certificat quand la clé est donnée par un certificat (`saml.certif.file`, `saml.certif.string`), sinon la clé publique ; `true` : toujours la clé publique seule |
| `name` | `main` | nom du connecteur |

`externalUrl`, `clockSkewSeconds` et `signatureType` sont contrôlés au démarrage.

`checkInResponseTo` suppose que le cookie de session arrive au callback, qui est un POST venant d'un autre site (l'IdP) : il faut un cookie `SameSite=None`, alors envoyé avec toute requête venant d'un autre site. Les formulaires doivent garder leur protection CSRF. Une connexion initiée par l'IdP, sans requête de l'application, est alors refusée.

### Les clés de l'application : une feature au choix

| Feature | Paramètres |
|---|---|
| `saml.certif.keystore` | `file`, `password`, `aliases`, `keystoreType` (`pkcs12` par défaut) |
| `saml.certif.file` | `myPublicKeyFile`, `myPrivateKeyFile`, et pour préparer un renouvellement `myNextPublicKeyFile`, `myNextPrivateKeyFile` |
| `saml.certif.string` | `publicKey`, `privateKey`, et pour préparer un renouvellement `nextPublicKey`, `nextPrivateKey` |

### L'IdP : une feature au choix

| Feature | Paramètres |
|---|---|
| `saml.ip.metadata` | `metadataFile` (un fichier, ou une url), `nextMetadataFile`, `nextCertFile`, `simpleLogoutUrl` |
| `saml.ip.file` | `loginUrl`, `logoutUrl`, `publicKeyFile`, `nextPublicKeyFile` |
| `saml.ip.string` | `loginUrl`, `logoutUrl`, `publicKey`, `nextPublicKey` |
| `saml.ip.keystore` | `loginUrl`, `logoutUrl`, `keystoreFile`, `keystorePassword`, `aliases`, `keystoreType` (`pkcs12` par défaut) |

Avec `saml.ip.metadata`, les urls de login et de logout (points d'accès HTTP-POST) et les certificats de signature de l'IdP sont lus dans ses métadonnées ; `simpleLogoutUrl` remplace l'url de logout lue. Le fichier doit décrire un seul IdP SAML 2.0 avec son certificat de signature (un fichier de fédération est accepté s'il ne décrit qu'un IdP) et `nextCertFile` est le chemin d'un fichier de certificat : les deux sont contrôlés au démarrage. Une url de métadonnées est en `https` en production ; `http` n'est acceptable que sur un réseau de confiance (un environnement de test).

Les paramètres `next*` déclarent le certificat suivant de l'IdP, ou la clé suivante de l'application, pour préparer un renouvellement sans coupure. Avec un keystore, `aliases` est une liste séparée par `;` : le premier alias est la clé courante, les suivants préparent le renouvellement.

### Les contrôles de la réponse

La réponse de l'IdP est contrôlée comme le demande le profil SAML 2.0 Web Browser SSO : signature vérifiée avec les certificats de l'IdP, statut, destination, chiffrement de l'assertion, audience, période de validité, confirmation de type bearer, et une assertion n'est acceptée qu'une fois. Une réponse refusée fait échouer la connexion, avec dans les logs un message qui nomme le paramètre en cause :

| Message | Cause et correction |
|---|---|
| `SAML response is not signed.` ou `SAML signature check fail.` | la réponse elle-même doit être signée par l'IdP (une signature de l'assertion seule ne suffit pas), avec un certificat déclaré pour l'IdP : faire signer la réponse, vérifier le certificat de l'IdP ou son renouvellement |
| `SAML assertion is not encrypted : ...` | l'IdP envoie une assertion en clair : le faire chiffrer avec le certificat des métadonnées SP, ou `cryptAssertion=false` |
| `SAML response destination '...' is not the callback url '...' (param checkDestination)` | l'url où poste l'IdP n'est pas celle que calcule l'application, souvent derrière un reverse proxy : renseigner `externalUrl` |
| `SAML assertion audience is not '...' (param checkAudience)` | l'IdP donne une autre audience que `clientName` : corriger l'application déclarée dans l'IdP, ou `checkAudience=false` |
| `... not yet valid` ou `... expired` (param `clockSkewSeconds`) | les horloges de l'IdP et de l'application diffèrent de plus de `clockSkewSeconds` : les synchroniser, ou augmenter `clockSkewSeconds` |
| `SAML assertion already used` | la même réponse est postée une seconde fois (retour arrière ou rafraîchissement sur le callback) : une nouvelle connexion suffit |
| `SAML assertion has no valid bearer subject confirmation : ...` | la confirmation de l'assertion n'est pas de type bearer, ne vise pas l'url de callback ou n'a pas d'expiration (avec `checkInResponseTo`, ou ne répond pas à une requête de la session) : corriger l'application déclarée dans l'IdP |

Les réponses d'un IdP ne se testent qu'avec cet IdP : avant une mise en production, vérifier ces points avec l'exploitant de l'IdP de production.

## SwaggerApi

L'API ainsi créée avec ce module est exposée au format standard Swagger **2.0**. Vertigo inclut la mise à disposition de l'API via l'UI standard de Swagger.
Il suffit d'ajouter la façade webservice : `io.vertigo.vega.impl.webservice.catalog.SwaggerWebServices`

![](./images/swaggerUi.png)

L'objet `SwaggerApi` est représenté comme un `LinkedHashMap<String, Object>`.

Règles de construction des noms de définition Swagger :

- Le caractère `$` dans le nom de la définition du webservice (`webServiceDefinition.getName()`) sert de séparateur pour structurer les définitions imbriquées
- Les séquences de tirets bas multiples sont réduites à un seul `_` (ex: `__` → `_`)
- Il n'y a **pas** de remplacement automatique de `$` par `_`

Le JSON des facettes `FacetedQueryResult` expose l'attribut `isMultiSelectable` sur chaque facette. `FacetedQueryResultJsonSerializerV5` est le sérialiseur **par défaut**.

## LogExceptionsHandlerPlugin

Le plugin `LogExceptionsHandlerPlugin` est activé par défaut, sans paramètre de configuration. Il est toujours actif et génère un log d'erreur (status, verbe, path, path params) pour toute réponse HTTP avec un code entre 500 et 599.

## Rate Limiting

Le rate limiting permet de limiter le nombre d'appels autorisés sur une fenêtre de temps glissante.

Les adresses localhost (`127.0.0.1`, `[0:0:0:0:0:0:0:1]`) figurent dans l'ensemble `USER_EXCLUDED_IPS` : elles sont ignorées lorsqu'elles sont lues dans les headers (`X-Forwarded-For` / en-tête custom) — protection contre le spoofing. Il ne s'agit **pas** d'une exemption du rate limiting.
<!-- source : UserIpUtil.java:L37 — USER_EXCLUDED_IPS, utilisé uniquement dans obtainUserIpFromHeader (RateLimitingManager et handler des web services) -->

Deux features distinctes sont disponibles :

- `webservices.rateLimiting` : active le handler `RateLimitingWebServiceHandlerPlugin` (stack index 100, compteur en mémoire) avec les paramètres `windowSeconds` (défaut `300`), `limitValue` (défaut `150`) et `useHeaderUserIp` (nom d'un en-tête posé par le CDN, type `True-Client-Ip`, où lire l'adresse d'un utilisateur anonyme)
- `rateLimiting` : active le composant `RateLimitingManager` (implémentation `RateLimitingManagerImpl`) avec les paramètres du tableau ci-dessous
<!-- source : RateLimitingWebServiceHandlerPlugin.java:L53, L55-56, L83-95 -->
<!-- source : VegaFeatures.java:L89-94 -->

### Paramètres de la feature `rateLimiting`

| Paramètre | Type | Défaut |
|---|---|---|
| `windowSeconds` | `Optional<Integer>` | `300` |
| `maxRequests` | `Optional<Long>` | `150` |
| `maxDayRequests` | `Optional<Long>` | — (doit être ≥ `maxRequests`) |
| `errorCode` | `Optional<Integer>` | `429` |
| `overRateLimitMode` | `Optional<String>` | `reject` (valeurs : `nothing` / `logOnly` / `reject` / `banish`) |
| `insertHeaders` | `Optional<Boolean>` | `true` (pose les headers `X-Rate-Limit-Limit` / `X-Rate-Limit-Remaining` / `X-Rate-Limit-Reset`) |
| `useForwardedFor` | `Optional<Boolean>` | `false` (la première adresse de l'en-tête : le premier proxy géré par l'équipe applicative doit l'écraser ; derrière un CDN qui y ajoute, préférer `useHeaderUserIp` avec l'en-tête posé par le CDN) |
| `useHeaderUserIp` | `Optional<String>` | — (nom d'un en-tête custom, type `True-Client-Ip`) |
| `useUserIp` | `Optional<Boolean>` | `true` (sinon `sessionId`, sinon `anonymous` : tous les anonymes partagent alors un compteur) |
| `logEveryXRequests` | `Optional<Integer>` | `100` |
| `banishSeconds` | `Optional<Long>` | `1800` |
| `banishRepeaterMult` | `Optional<Double>` | `2` |
| `maxBanishSeconds` | `Optional<Long>` | `604800` |
| `banishMessage` | `Optional<String>` | calculé (« N requests/min… ») |
| `whiteListUsers` | `Optional<String>` | — (IPs séparées par `,` ou `;`, max 100 000) |

<!-- source : RateLimitingManagerImpl.java:L130-184 -->

Une adresse IPv6 est comptée par son préfixe /64 : `getBanishments` la liste et `cancelBanishment` la prend sous cette forme (`2001:db8:1:2:0:0:0:0/64`). La liste blanche compare les adresses exactes.

Le backend de stockage de la feature `rateLimiting` est fourni par l'une des features stores associées : `rateLimiting.redis` (Redis, compatible cluster) ou `rateLimiting.mem` (mémoire locale ; son paramètre `windowSeconds`, défaut `300`, vaut au plus celui de la feature `rateLimiting`) — cf. section *RateLimiting* de la partie *Pour les experts*.
<!-- source : VegaFeatures.java:L96-108 -->

## Pour les experts

### Plugins de sécurité

| Plugin | Feature | Stack Index | Description |
|---|---|---|---|
| `AccessTokenWebServiceHandlerPlugin` | `webservices.token` | 90 | Génération et vérification de tokens jetables pour actions sensibles |
| `ApiKeyWebServiceHandlerPlugin` | `webservices.auth.apiKey` | 45 | Authentification par clé API. Paramètres : `apiKey` (String), `headerName` (Optional<String>) |

### Services système

| Service | Feature | Route | Description |
|---|---|---|---|
| `HealthcheckWebServices` | `webservices.healthcheck` | Auto-généré | Endpoint de supervision de la plateforme (URL à filtrer par le réseau) ; un contrôle qui n'est pas vert garde son statut, avec le message `KO`, son détail est dans les logs |
| `CatalogWebServices` | `webservices.catalog` | Auto-généré | Catalogue des webservices (métadonnées, définitions) |

### WebServiceClient (Proxy)

La feature `webservices.proxyclient` active l'`AmplifierMethod` `WebServiceClientAmplifierMethod` qui génère dynamiquement des proxies Java à partir d'une `WebServiceDefinition`. Le proxy utilise un `HttpRequestBuilder` interne pour construire les requêtes HTTP (méthode, URL, headers, body JSON) et un `JsonEngine` (implémentation par défaut `GoogleJsonEngine`/Gson, injectée) pour la lecture/écriture JSON.

Les valeurs des `@PathParam` et `@QueryParam` sont encodées selon la RFC 3986 (UTF-8, encodage `%XX`) : l'espace devient `%20` et les caractères qui ont un sens dans une URL (`+`, `&`, `=`, `/`, `?`...) sont encodés, ils sont donc transmis comme des données. Cet encodage est compris par tous les serveurs : les serveurs Java (Vertigo, servlet, Spring) comme les API REST qui décodent strictement l'URL, et pour lesquelles un `+` reste un plus.

!> Les valeurs se passent **en clair** au proxy : une valeur déjà encodée serait encodée une seconde fois (`%20` devient `%2520`) et le serveur recevrait le texte `%20`.

Un `@PathParam` `null`, vide, `.` ou `..` est refusé avant l'envoi : un segment de chemin vide ou relatif désignerait une autre ressource.

### HandlerChain — Architecture interne

Vega traite chaque requête HTTP via une chaîne de plugins (`WebServiceHandlerPlugin`) triés par `getStackIndex()`. La `HandlerChain` itère sur les handlers actifs et appelle `accept(WebServiceDefinition)` pour déterminer si un handler s'applique à ce webservice. Le premier qui accepte exécute `handle()` et passe au suivant via `chain.handle()`. Si le dernier handler ne produit pas de body, une `IllegalStateException` est levée.

Le nombre maximum de handlers dans une chaîne est 50 (détection de boucle infinie via `MAX_NB_HANDLERS`).

#### Ordre des handlers

| Index | Handler | Activé par |
|---|---|---|
| 5 | `LogExceptionsHandlerPlugin` | Toujours actif |
| 10 | `ExceptionWebServiceHandlerPlugin` | Toujours actif |
| 20 | `CorsAllowerWebServiceHandlerPlugin` | `webservices.cors` |
| 30 | `AnalyticsWebServiceHandlerPlugin` | Toujours actif |
| 40 | `JsonConverterWebServiceHandlerPlugin` | Toujours actif |
| 45 | `ApiKeyWebServiceHandlerPlugin` | `webservices.auth.apiKey` |
| 50 | `SessionInvalidateWebServiceHandlerPlugin` | `webservices.security` |
| 60 | `SessionWebServiceHandlerPlugin` | `webservices.security` |
| 70 | `SecurityWebServiceHandlerPlugin` | `webservices.security` |
| 80 | `ServerSideStateWebServiceHandlerPlugin` | `webservices.token` |
| 90 | `AccessTokenWebServiceHandlerPlugin` | `webservices.token` |
| 100 | `RateLimitingWebServiceHandlerPlugin` | `webservices.rateLimiting` |
| 110 | `ValidatorWebServiceHandlerPlugin` | Toujours actif |
| **120** | `RestfulServiceWebServiceHandlerPlugin` | Toujours actif ← **toujours dernier** |

Un handler personnalisé doit avoir un `getStackIndex()` entre 0 et 119. Le dernier (`RestfulServiceWebServiceHandlerPlugin`, index 120) est celui qui exécute la méthode Java cible et retourne le body.

### Servlet Filters vs HandlerChain

Les Servlet Filters s'exécutent **avant** la HandlerChain et opèrent au niveau Servlet Spec (pas Vega). Ils ne filtrent pas par `WebServiceDefinition` mais par URL pattern (`url-include-pattern` / `url-exclude-pattern` via `AbstractFilter`).

| Filter | Rôle |
|---|---|
| `SetCharsetEncodingFilter` | Force le charset de la **requête** (`request.setCharacterEncoding`), défini par l'init-param obligatoire `charset` |
| `CompressionFilter` | Compresse la réponse en **gzip** (selon `Accept-Encoding`), selon le seuil `compressionThreshold` et l'user-agent |
| `CacheControlFilter` | Pose les headers `Cache-Control` (private, max-age, no-cache) |
| `SecurityFilter` | Filtre de session/authentification : lie la `UserSession` de l'application en attribut de la session J2EE (`io.vertigo.Session`), renvoie **401** si l'utilisateur n'est pas authentifié ; init-param `url-no-authentification` (URLs exemptées d'authentification). Ne pose **aucun** header HTTP |
| `ContentSecurityPolicyFilter` | Gère les headers CSP |
| `HeaderControlFilter` | Contrôle des headers d'entrée/sortie |
| `AuthorizationWebFilter` | Filtre de routes par autorisation : chaque init-param est **nommé** d'après le(s) nom(s) d'autorisation préfixé(s) `Atz` (séparés par `;` = OR) et sa **valeur** est le(s) pattern(s) d'URL ; init-params réservés : `errorCode` (Integer, défaut 403), `url-include-pattern` / `url-exclude-pattern` ; ne lit pas `@Secured` |
| `RateLimitingFilter` | Rate limiting au niveau Servlet (séparé du handler) |
| `AnalyticsFilter` | Collecte métriques au niveau Servlet |

!> **`SetCharsetEncodingFilter` doit être déclaré en premier**, avant tout filtre susceptible de lire les paramètres de la requête — sa propre javadoc l'indique : « Doit être le premier filter pour être efficace ». La spec Servlet impose en effet d'appeler `setCharacterEncoding` **avant** la première lecture des paramètres, sinon l'appel est sans effet. Symptôme typique d'un mauvais ordre : accents corrompus dans les critères de recherche saisis par l'utilisateur.

> **Détail — `AuthorizationWebFilter`** : la déclaration du filtre repose sur la sémantique **nom / valeur** des init-params — le **nom** d'un init-param est un nom d'autorisation, sa **valeur** est un pattern d'URL :
> <!-- source : AuthorizationWebFilter.java:L56-165 -->
>
> - **Nom** : le nom — ou les noms séparés par `;` (**OR**) — de l'autorisation contrôlée, **obligatoirement préfixé `Atz`** (une assertion est levée si le préfixe est absent)
> - **Valeur** : le pattern — ou les patterns séparés par `;` (**OR**) — d'URL contrôlé(s) ; conversion : `.` échappée, `*` en fin de pattern → `.*`, `*` en milieu de pattern → `[^/]*`
> - Init-params **réservés** : `errorCode` (Integer, défaut **403**), `url-include-pattern` / `url-exclude-pattern` (hérités de `AbstractFilter`)
> <!-- source : AuthorizationWebFilter.java:L87-97 -->
> <!-- source : AbstractFilter.java:L84-94 -->
>
> Le filtre lit la `UserSession` de la session HTTP (attribut `io.vertigo.Session`) puis les `UserAuthorizations` (attribut `vertigo.account.authorizations`) ; en l'absence de session ou de droits, il émet `sendError(errorCode)` + `VSecurityException`. Ce filtre ne lit **pas** l'annotation `@Secured`.

Exemple de déclaration (noms d'autorisation et URLs fictifs) :

```xml
<init-param>
	<param-name>AtzVoirSwagger</param-name>
	<param-value>/api/swagger*;/api/catalog*</param-value>
</init-param>
```

> Le paramètre `devMode.authzLogOnly` **n'est pas un init-param** du filtre : c'est un paramètre du `ParamManager` (résolu dans le component space) qui, en mode de développement, fait logguer les refus d'autorisation au lieu de renvoyer l'erreur HTTP.
> <!-- source : AuthorizationWebFilter.java:L58, L158-164 -->

### Cycle de vie

1. **DefinitionSpace** : `AnnotationsWebServiceScannerPlugin` scanne les composants implémentant `WebServices`, extrait les méthodes annotées (`@GET`, `@POST`, ...) et génère les `WebServiceDefinition`
2. **ComponentSpace** : `WebServiceManager` assemble les `WebServiceDefinition` et trie les `WebServiceHandlerPlugin` par `getStackIndex()`
3. **Runtime** : Requête HTTP → Servlet Filter chain → HandlerChain → méthode Java cible → réponse JSON

### Authentication Plugins

| Plugin | Feature | Description |
|---|---|---|
| `LocalWebAuthenticationPlugin` | `authentication.local` | Authentification locale via formulaire |
| `OIDCWebAuthenticationPlugin` | `authentication.oidc` | OpenID Connect |
| `SAML2WebAuthenticationPlugin` | `authentication.saml2` | SAML 2.0 |
| `AzureAdWebAuthenticationPlugin` | `authentication.aad` | Azure Active Directory |

### RateLimiting

Deux mécanismes indépendants limitent le débit des appels :

| Mécanisme | Feature | Ce qu'il limite | Compteur |
|---|---|---|---|
| `RateLimitingWebServiceHandlerPlugin` (handler, stack index 100) | `webservices.rateLimiting` (`windowSeconds`, défaut `300` ; `limitValue`, défaut `150` ; `useHeaderUserIp`) | tous les webservices Vega | en mémoire, propre à chaque nœud ; par session d'un utilisateur authentifié, à défaut par adresse du client (`getRemoteAddr()`) : derrière un proxy, l'application doit voir l'adresse du client (par exemple `RemoteIpValve` sous Tomcat), sinon les anonymes partagent un compteur ; derrière un CDN qui pose l'adresse du client dans un en-tête (type `True-Client-Ip`), `useHeaderUserIp` donne cet en-tête, lu seulement si l'application n'est joignable qu'au travers du CDN ; fenêtre fixe, remise à zéro toutes les `windowSeconds` |
| `RateLimitingManager` (`RateLimitingManagerImpl`) | `rateLimiting`, avec un stockage : `rateLimiting.mem` (mémoire locale, non partagée) ou `rateLimiting.redis` (Redis, partagé entre les nœuds) | ce qui l'appelle : le filtre servlet `RateLimitingFilter`, l'intercepteur `RateLimitingHandlerInterceptor` des controllers Vertigo-UI, ou le code applicatif | selon le stockage ; paramètres : voir *Paramètres de la feature `rateLimiting`* |

Le handler n'utilise pas le `RateLimitingManager` : les paramètres de la feature `rateLimiting` et le stockage Redis ne s'appliquent pas aux webservices limités par `webservices.rateLimiting`. Le handler renvoie les en-têtes `X-Rate-Limit-Limit`, `X-Rate-Limit-Remaining` et `X-Rate-Limit-Reset`, et rejette l'appel au-delà de la limite (`TooManyRequestException`).

Les adresses localhost (`127.0.0.1`, `[0:0:0:0:0:0:0:1]`) sont ignorées comme **source d'IP utilisateur issue des headers** (`X-Forwarded-For` / en-tête custom) — protection contre le spoofing ; elles ne sont **pas** exemptées du rate limiting.
<!-- source : UserIpUtil.java:L37 — USER_EXCLUDED_IPS, utilisé uniquement dans obtainUserIpFromHeader (RateLimitingManager et handler des web services) -->

### Debug

- Activer le logging du `WebServiceManager` pour tracer le chargement des webservices et l'assemblage de la HandlerChain
- Le `LogExceptionsHandlerPlugin` logge automatiquement toutes les réponses 5xx (status, verbe, path, path params)
- Le `AnalyticsWebServiceHandlerPlugin` expose les métriques de performance (temps d'exécution par webservice)
- Pour déboguer l'ordre des handlers, vérifier que chaque `accept()` retourne `true` uniquement pour les webservices ciblés