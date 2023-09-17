Below is a simple tutorial that explains how to set up a Rocket web application that returns an HTTP response with a 200 OK status. The tutorial uses your existing code as a starting point.

```rust
use rocket::{get, routes, launch};
use rocket::http::Status;

#[launch]
fn rocket() -> _ {
    rocket::build()
        .attach(CORS)
        .mount("/stat", routes![stat])
}

#[get("/ok")]
fn stat() -> Status {
    Status::Ok
}
```

Run the server: in your terminal, navigate to your projerct directory and run: 
```bash
cargo run
```

Test the Route: Open a web browser and go to http://localhost:8000/stat/ok or use a tool like curl in the terminal:
```bash
curl -I http://localhost:8000/stat/ok
```
You should see `HTTP/1.1 200 OK` in the response headers, indicating a 200 OK status.