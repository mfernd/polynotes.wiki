# Technical choices

## Frontend

- Language: **Typescript**  
It was in the requirements of the POC of the project, but I am already doing all my projects
in Typescript to sleep better at night and to predict more easily the types of my variables, functions, etc.
(I don't think there are any cons, only pros: efficiency, stability, predictability, IDE support...)

- Framework: **React** (v18)

- Router: **React Router** (v6)

- State management: **Redux Toolkit** (v8)  
I used it to share states between multiple React components

- Forms: **React Hook Form**

- Icons: **React Icons**

- CSS Framework: mainly **custom-made** & **GEIST UI**  
To simplify the styles writing of my components, I used Emotion, which is a CSS-in-JS library
that provides 

- Build tool: **ViteJS**

## Backend

- Languages: **Rust**

- HTTP framework: **Axum** (built on top of Tokio, Tower, and Hyper)
  - pros:
    - highly modular & accessible framework
    - lot of plugins/extensions
    - supported & maintained by the Tokio team
    - an easy error handling model
    - inheriting all the ecosystem of Tower
  - cons: maybe a lot of base code to start writing peacefully
  - alternative (high-level frameworks): Actix, Poem, Rocket, Salvo

<br>

Main crates used:

- Database driver: Official **MongoDB** driver (with `bson` crate)
  - pros:
    - made by the official Mongo team
    - integrations with `serde` & `chrono`
    - greatly flexible with the `bson` macro (can reduce structs for serializing to database)
  - cons:
    - maybe a bit slow (?)
    - an increase in the number of structs to serialize/deserialize from the database

- Serialization & Deserialization: **`serde`** & **`validator`** (for validation macros) 
  - pros: macros, performance, modularity with other crates
  - cons: not seen

- SMTP client: **`lettre`**
  - pros:
    - easy email builders
    - nicely customizable: protocols, pools, sync/async...
  - cons: it's maybe missing an email templating functionality

- Cookies management: **`tower-cookies`**
  - pros:
    - middleware that can work with Axum (thanks to Tower)
    - easy retrieval of cookies in route handler parameters (with the middleware)
  - cons: not seen (the only problems comes from configuration problem in the client)

- JWT: **`jsonwebtoken`**
  - pros:
    - automatically detects during decoding step if the jwt is expired (`exp` field)
    - all official encoding algorithms available
  - cons: not seen

- Date & time: **`chrono`**  
The most popular crate to manipulate date & time.
  - pros:
    - more frequently maintained than the crate `time`
    - compatibility with `serde` & `bson`
  - cons: not seen

- Hashing: **`rust-argon2`**  
I have chosen the `argon2` algorithm to hash the password instead of `bcrypt`,
because it's more and more popular and I've already used it in a previous project.
It's two known hashing algorithms, I didn't find any remarkable difference in my level of requirement.
(I have read somewhere that `bcrypt` was more CPU intensive and `argon2` more memory intensive, but not more than that.)