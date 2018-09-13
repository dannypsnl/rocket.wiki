A rocket engine is an HTTP request handler. It contains several `rocket.handler` to handle the request to a different path.

We `Mount` handler into a base route, `Mount` allows us to emit more than one handle at once.
Each handler owns a variant route, it can contain something like `:name`, `*path` that is a variant part.

// TODO: I want a lunch, now!