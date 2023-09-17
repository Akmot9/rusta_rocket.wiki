# Réponses au format JSON avec Rocket

Rocket facilite l'envoi de réponses au format JSON grâce à ses fonctionnalités intégrées. Dans ce guide, nous allons explorer comment configurer une route pour retourner une réponse JSON.

## Ajout de la dépendance `rocket_contrib`

Pour utiliser les fonctionnalités JSON de Rocket, vous devez ajouter `serde` à votre fichier `Cargo.toml`.

```toml
[dependencies]
rocket = { version = "=0.5.0-rc.3", features = ["secrets", "tls", "json"] }
serde = { version = "1.0.188", features = ["derive"] }
```
## Définir une structure pour les données JSON
Vous pouvez définir une structure qui représente les données que vous souhaitez envoyer en tant que réponse JSON.
```rust 
#[derive(Serialize)]
struct Message {
    message: String,
    statu: u16
}
```
Notez l'utilisation de #[derive(Serialize)]; cela indique que cette structure peut être convertie en JSON.

## Créer une route qui retourne du JSON
Voici comment vous pouvez définir une route qui retourne un objet JSON :
```rust
#[get("/oui/<name>")]
fn world(name: &str) -> Json<Message> {
    let message_answer = Message {
        message: format!("Hello, {}!", name),
        statu: Status::Ok.code
    };
    Json(message_answer)
}
```