# PayBridge B2B

**PayBridge B2B** is a gateway that connects a bank to the National Payment Network (NPN) for instant payments between legal entities: payments by QR code and payment link, incoming credits, and refunds.

!!! note "Demo project"
    The product, the company, and the payment network are fictional. This is a technical writer's portfolio: the structure, style, and tools mirror real-world documentation, but all content has been written from scratch.

## English version

This English version contains a selection of pages that show different documentation types. The full documentation is available in Russian; use the language switcher in the header to open it.

<div class="grid cards" markdown>

-   **Developers and integrators**

    ---

    An outgoing payment flow with a sequence diagram and a status model, and the API error reference.

    [Outgoing payment](integration/outgoing.md) · [Error codes](integration/errors.md)

-   **Merchant staff**

    ---

    A step-by-step user guide with annotated screenshots.

    [Issuing an invoice by link](user/payment-link.md)

</div>

## How the documentation is built

The documentation follows the docs-as-code approach and is organized as a monorepo: the Administration, Integration, and Merchant portal sections are separate MkDocs subprojects that can be built and previewed on their own, and the main site combines them with the monorepo plugin. The English version is a separate MkDocs project linked through the language switcher.

- Sources are stored in Git as Markdown, PlantUML diagrams live next to the text, and the API reference is generated from an OpenAPI specification.
- The site is built automatically on every change to the main branch and published to GitHub Pages.
- A Docker image with nginx is available for hosting the site within company infrastructure.
