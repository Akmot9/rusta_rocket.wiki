# Gestion des CORS avec Rocket

Lorsque vous travaillez sur des applications web, il est fréquent de devoir gérer les requêtes CORS (Cross-Origin Resource Sharing). Ce guide vous montrera comment configurer la gestion des CORS dans Rocket.

## Qu'est-ce que CORS ?

CORS est un mécanisme de sécurité qui permet aux serveurs web de contrôler l'accès aux ressources sur un domaine web par des requêtes provenant de domaines extérieurs.

## Ajout d'un fairing pour CORS

Rocket permet d'ajouter des fairings pour effectuer des actions avant ou après le traitement des requêtes. Nous pouvons utiliser cette fonctionnalité pour ajouter des en-têtes CORS aux réponses.

### Créer le fairing

Commencez par créer une structure qui implémente l'interface `Fairing`.

```rust
use rocket::{Request, Response};
use rocket::fairing::{Fairing, Info, Kind};
use rocket::http::Header;

pub struct CORS;

#[rocket::async_trait]
impl Fairing for CORS {
    fn info(&self) -> Info {
        Info {
            name: "Add CORS headers to responses",
            kind: Kind::Response
        }
    }

    async fn on_response<'r>(&self, _request: &'r Request<'_>, response: &mut Response<'r>) {
        response.set_header(Header::new("Access-Control-Allow-Origin", "*"));
        response.set_header(Header::new("Access-Control-Allow-Methods", "POST, GET, PATCH, OPTIONS"));
        response.set_header(Header::new("Access-Control-Allow-Headers", "*"));
        response.set_header(Header::new("Access-Control-Allow-Credentials", "true"));
    }
}
```
## Attacher le fairing
Après avoir défini le fairing, assurez-vous de l'attacher à votre instance Rocket dans la méthode `rocket()`.
```rust 
#[launch]
fn rocket() -> _ {
    rocket::build()
        .attach(CORS)
        .mount("/", routes![/* vos routes ici */])
}
```
Maintenant, chaque réponse de votre application inclura les en-têtes CORS appropriés, permettant l'accès à partir de n'importe quel domaine.
Pour plus d'informations sur les CORS et comment les configurer de manière plus fine, consultez la [documentation CORS MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).

Revenez au [Sommaire](https://chat.openai.com/c/Home) pour explorer d'autres aspects du projet.