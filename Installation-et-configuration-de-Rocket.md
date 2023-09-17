# Installation et configuration de Rocket

Rocket est un framework web écrit en Rust qui facilite la création d'applications web performantes et sécurisées. Dans cette section, nous allons aborder les étapes nécessaires pour installer et configurer Rocket pour votre projet Rusta Rocket.

## Installation de Rust et de Cargo

Si vous ne l'avez pas encore fait, commencez par installer Rust et Cargo, le gestionnaire de paquets de Rust. Consultez la section [Prérequis](./Prérequis) pour les instructions d'installation.

## Créer un nouveau projet Rust

Ouvrez votre terminal et exécutez la commande suivante pour créer un nouveau projet Rust:

```bash
cargo new my_rocket_app
```
Naviguez dans le répertoire du projet nouvellement créé :
```bash
cm my_rocket_app
```

## Ajout de Rocket comme dépendance
Ouvrez le fichier Cargo.toml avec un éditeur de texte et ajoutez Rocket comme dépendance :
```toml
[dependencies]
rocket = { version = "=0.5.0-rc.3", features = ["secrets", "tls", "json"] }
```
## Votre premier endpoint
Ouvrez le fichier `src/main.rs` et modifiez-le pour ajouter un endpoint simple :
```rust
use rocket::{get, routes, launch};

#[get("/")]
fn index() -> &'static str {
    "Hello, world!"
}

#[launch]
fn rocket() -> _ {
    rocket::build()
        .mount("/", routes![index])
}
```
## Executer l'application
Retournez dans le terminal et exécutez:
```bash
cargo run
```
Votre application Rocket devrait maintenant être en cours d'exécution sur `http://127.0.0.1:8000/`.