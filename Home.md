Rocket is a lightweight web framework, so it won't going to have a complex interface.
Instead of that, we provide an easy way to access what you want.

### Quickly list our major module
- rocket: the main module, you have to use this one to create server and route handler
- response: it contains response related codes make generating responses easier
- fairing: call back before `Request` & before `Response` help you record something
- cookie: cookie builder for response

### Operations

```
$ make docs
# generating new content for the official document(if have, makefile would trace files is up to date or not)
```