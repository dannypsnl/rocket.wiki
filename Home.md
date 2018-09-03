Rocket is a lightweight web framework, so it won't going to have a complex interface.
Instead of that, we provide an easy way to access what you want.

The core concept in Rocket is Engine, Handler, Tag.

- Handler:
    A function with a route string & a spec HTTP Method e.g. GET, POST...
    It usually looks like:
    ```go
    newUser = rocket.Post("/user/:name/age/:age", func(u *User) string {
        // do something...
        return "success"
    })
    ```
    Now, the most interesting come, `User` is a type you defined, not me!
    That's tag magic.
- Tag
    At here, you can have a type define like:
    ```go
    type User struct {
        Name string `route:"name"`
        Age  int    `route:"age"`
    }
    ```
- Engine:
    You `Mount` handlers onto Engine, code would like:
    ```go
    rocket.Ignite(":8888").
        Mount("/users", newUser).
        Launch()
    ```
    - `Ignite` expect a port string
    - `Launch` would start the server