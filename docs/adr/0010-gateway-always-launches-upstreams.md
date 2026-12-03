# The Gateway always launches local Upstreams itself

For local Upstreams (stdio or HTTP/SSE) the Gateway always starts the process through a Launcher and never connects to an already-running one. This keeps one owner for each Upstream's lifecycle, environment and injected secrets, which is what makes isolation, health reporting and per-user Sandboxes possible.
