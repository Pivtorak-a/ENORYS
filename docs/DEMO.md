# Interactive demonstrations

The browser sandboxes are independent JavaScript reference implementations, not a frontend to the current .NET kernel.

## Local

From the repository root with Node.js 20+ and Python 3:

```sh
npm ci
npm test
python3 -m http.server 8000
```

Open http://localhost:8000/ and explore observation and trust. Other experiments are available at /survival.html, /story.html and /evolution.html.

## Hosted

A static Pages workflow is included. The maintainer must first configure Settings → Pages → Source → GitHub Actions, then run the Deploy browser demos workflow. The expected project URL is https://pivtorak-a.github.io/ENORYS/ after successful deployment. This URL is not a claim that a deployment already exists.

For the actual .NET kernel, see [Quick start](../README.md#quick-start).
