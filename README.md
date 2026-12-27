# minerva-outlook-addon
A react Microsoft Outlook Add-on to report emails in combination with the minerva cybersecurity suite

## Documentation

Start with the [overview](docs/index.md). All documents follow the [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md).

- [Architecture](docs/architecture.md): system, components, authentication, security
- [User flows](docs/user-flows.md): from opening the add-in to server-side handling, including errors
- [Data model](docs/data-model.md): entities and data objects
- [Server interface](docs/server-interface.md): endpoints and errors, with the [OpenAPI definition](docs/openapi/outlook.openapi.json)
- [Examples](docs/examples.md): example requests, responses and tokens
- [Microsoft applications](docs/entra-applications.md): the two Entra applications and their setup
- [Data retention](docs/data-retention.md): how long data is kept, with the GDPR rules
- [Local setup](docs/local-setup.md): development environment, written for an agent to implement
- [Decisions and open points](docs/decisions.md): what is decided, assumed and still to be verified
- [References](docs/references.md): all external documentation used
- [Decision records](docs/adr/index.md) and [releases](docs/releases/index.md): templates and lists
