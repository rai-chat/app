# Rai Chat

Multi-model AI conversation interface with built-in privacy guardrails and
regulatory compliance.

## Development

Built with [Deno Fresh 2](https://fresh.deno.dev/) and
[Preact](https://preactjs.com/).

```sh
deno task dev
```

## Structure

```
├── deno.json              Workspace root
├── routes/                Fresh routes
├── islands/               Interactive Preact islands (chat, model selector)
├── components/            Shared components
├── conversation/          Message handling and history
├── models/                Provider routing and selection
├── shield/                Guardrail integration and trigger feedback
└── static/                Static assets
```

## Governance

Governed by the [Omnifi Foundation](https://omnifi.coop).
[Responsible Engineering Ab](https://responsible.engineering) is a contributing
organisation.

## License

LGPL-3.0-or-later — see LICENSE.txt for details.
