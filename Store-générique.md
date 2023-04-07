# Le [code](/Multi-commerces/smui-sveltekit/tree/feature/master/src/lib/apiStore.ts) du store Svelte. 

Voici une explication des différentes parties du code :

L'importation de writable et type Writable depuis 'svelte/store' permet d'utiliser un store Svelte en écriture.
L'importation de axios et type RawAxiosRequestConfig depuis 'axios' permet d'effectuer des requêtes HTTP.
Les interfaces Data<T>, CollectionJsonAPI<T>, SingleJsonAPI<T> et ErrorJsonAPI sont des types utilisés pour typer les données retournées par le serveur.

L'interface _HttpStore<T>_ définit les méthodes du store Svelte qui seront exposées.

La fonction _createHttpStore<T>(baseUrl: string)_: 
HttpStore<T> crée un nouveau store Svelte qui peut être utilisé pour effectuer des requêtes HTTP.

Le store Svelte créé ici est un store qui utilise axios pour effectuer des requêtes HTTP vers une API. 

**Il est défini avec deux méthodes principales :**
1. subscribe: Cette méthode permet de s'abonner à des mises à jour du store. Elle prend une fonction qui sera appelée à chaque mise à jour du store.
2. action: Cette méthode permet d'effectuer une requête HTTP et de mettre à jour le store en conséquence. Elle prend la méthode HTTP à utiliser (get, post, put, patch ou delete), le chemin de l'URL et la configuration de la requête (facultative).

Le store Svelte utilise également writable pour stocker les données retournées par le serveur. La méthode unsubscribe est fournie pour se désabonner du store lorsque cela n'est plus nécessaire.