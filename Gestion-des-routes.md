# Gestion des routes avec Rocket

La gestion des routes est un aspect clé de toute application web. Rocket rend cette tâche facile et intuitive en Rust. Dans ce guide, nous explorerons comment définir et gérer les routes dans votre application Rocket.

## Définir une route simple

Pour définir une route simple, utilisez le macro `#[get]` suivi de l'URL de la route. Par exemple :

```rust
#[get("/")]
fn index() -> &'static str {
    "Hello, world!"
}
```
## Ajouter des paramètres à une route
Rocket vous permet également d'utiliser des paramètres dans vos routes. Par exemple, pour saluer un utilisateur par son nom :
```rust
#[get("/hello/<name>")]
fn hello_name(name: &str) -> String {
    format!("Hello, {}!", name)
}
```
## Monter les routes:
```rust
#[launch]
fn rocket() -> rocket::Rocket {
    rocket::ignite().mount("/", routes![index, hello_name])
}
```