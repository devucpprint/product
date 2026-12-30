# Product Description

This repository supports the work of the Product Team of the Agentic Print Industry Coalition. The team is responsible for defining how print products are described for agentic commerce using the [PTPGE specification](https://ptpge.org/) and how these product descriptions are integrated into the checkout process.

The Product Team is led by the Product ID subcommittee of the Ghent Workgroup.

## PTPGE Specification Ownership and Maintenance

The checkout specification references the [PTPGE specification](https://ptpge.org/) rather than duplicating its content. Changes to terms and product templates are maintained within the PTPGE specification and made available to checkout implementations through these references.

| Component | Responsible organization | Publication and development |
| --- | --- | --- |
| Checkout specification and print product object reference schema | Agentic Print Industry Coalition | Coalition namespace and repositories |
| Product object, vocabulary, and identity method | PTPGE Association | [PTPGE specification](https://ptpge.org/) published under CC BY 4.0 |
| Development of new PTPGE terms, product templates, and methods | Product ID subcommittee of the Ghent Workgroup | Recommendations submitted to the PTPGE Association |

## Technical Framework

The technical framework for this project was established at the coalition's working conference in Munich on November 6–7, 2026, and approved by the Steering Committee on November 10, 2026.

Resolution R1 establishes two complementary specifications with a common contract: a single print product object carried within the checkout line item.

The Product Team is responsible for defining the print product object. The Checkout Team incorporates the product object into the checkout without redefining it.

See the coalition's [Decision Log](https://github.com/devucpprint/.github/blob/main/DECISIONS.md) for the approved resolutions establishing the scope and technical direction of this work.

## Print Product Object

The print product object is defined in the published PTPGE specification as [`product-description/1`](https://ptpge.org/v1/schemas/product-description/1) and consists of three components identified in resolution R1:

1. **Template:** A product template identified by its URI.
2. **Values:** The selected configuration values, each identified by a term URI.
3. **Fingerprint:** A value computed from the template and configuration values using the published `ptpge-cfs/1` method, allowing independent verification.

The print product object is independent of the checkout process. Print service providers, buyers, and agents can create and interpret it with or without a checkout implementation.

## UCP Integration

The default UCP Print Checkout uses a print product object that conforms to the [PTPGE specification](https://ptpge.org/v1/). The checkout schema extends `dev.ucp.shopping.checkout` following UCP's extension model.

The Agentic Print Industry Coalition uses `ucpprint.org` as the working domain for the print specification, including its namespaces and associated schemas, pending formal adoption by UCP.

The integration has two components:

1. **Location:** The current reference implementation carries the print product object within the checkout line item at `line_items[].item.print_product`. The final integration structure will be determined in collaboration with the Checkout Team.
2. **Schema reference:** The checkout schema references the published PTPGE product description schema. It does not define additional terms, product templates, or product description rules.

```json
"print_product": {
  "$ref": "https://ptpge.org/v1/schemas/product-description/1.schema.json"
}
```

The checkout schema references the print product object using its versioned URI (`/1`). Within a version, the print product object is extended without breaking compatibility.

Each business declares the dated release of the PTPGE specification it uses in its UCP profile. The checkout schema is therefore independent of individual specification releases and does not require updating with each release.

Specification releases are tagged in [ptpge/ptpge-specification](https://github.com/ptpge/ptpge-specification/tags).

Implementers may use the services provided by the PTPGE Association or develop independent implementations based on a published release of the PTPGE specification. Both approaches support product configuration validation and fingerprint computation.

The services provided by the PTPGE Association are recommended for most use cases but are not required. Self-contained implementations can interpret product configurations, validate product objects, and verify fingerprints without external service dependencies during a transaction.

### Example

The following example illustrates a checkout line item for 500 A5 brochures with a single fold, printed 4/4. All fields outside `print_product` are standard UCP fields.

```text
"item": {
  "id": "brochure-a5-single-fold-4-4",
  "title": "Brochure A5, single fold, 4/4",
  "price": 378,
  "print_product": {
    "configuration": {
      "product": "https://ptpge.org/v1/ordering/products/brochures",
      "bindings": [ setup model: single fold · format: A5 · orientation: portrait
                    · colour, outside: CMYK · colour, inside: CMYK ]
    },
    "fingerprint": {
      "algorithm": "ptpge-cfs/1",
      "spec": "da650750a6b94bfdda47df9219a7bafcd2e3e4fe19a12c60c82222353748c1db"
    }
  }
},
"quantity": 500
```

> [!NOTE]
> For readability, the configuration bindings are abbreviated in this example. The complete checkout line item example, with each binding expressed as a URI, is provided in [`examples/checkout-line-item-brochure-a5-single-fold-4-4.json`](examples/checkout-line-item-brochure-a5-single-fold-4-4.json). The standalone print product object, independent of the checkout process, is provided in [`examples/print-product-brochure-a5-single-fold-4-4.json`](examples/print-product-brochure-a5-single-fold-4-4.json).

## Validation Status

The examples provided in this repository have been validated by the Product Team. The following checks were completed:

- The standalone print product object ([`examples/print-product-brochure-a5-single-fold-4-4.json`](examples/print-product-brochure-a5-single-fold-4-4.json)) conforms to the published PTPGE product description schema.
- The checkout line item ([`examples/checkout-line-item-brochure-a5-single-fold-4-4.json`](examples/checkout-line-item-brochure-a5-single-fold-4-4.json)) conforms to the reference schema, with the product description schema resolved from its published URI.
- A malformed fingerprint and a product not defined in the vocabulary are both rejected.
- The product configuration meets the completeness requirements of the Brochures product template, as verified using the validator at [mcp.ptpge.org](https://mcp.ptpge.org).

> [!NOTE]
> Validation against the complete UCP checkout schema has not yet been performed. The checkout example represents a single checkout line item rather than a complete checkout.

## Work in Progress

- **Specification release snapshots.** A tagged release of the PTPGE specification is the proposed basis for the dated snapshot specified in resolution R2.
- **Compatibility with existing extensions.** An extension with equivalent content has been published since September 2026 as `org.ptpge.print.identity`, where the product object is carried at `item.ptpge`. The existing extension remains valid, and receivers accept either location. Once the coalition's extension is adopted, the existing extension will identify the coalition's extension as the preferred approach.
- **Mapping to XJDF.** XJDF describes the production job within the print service provider's workflow after the order is placed (resolution R4). Close to 500 terms in the vocabulary already include references to XJDF 2.2. Consolidating these mappings into a single document and developing a worked example of mapping a print product object to an XJDF job ticket are proposed as joint activities with CIP4.

## Open Issues

- **Checkout integration structure.** Determine whether an additional level of indirection is needed when incorporating the print product object into a checkout line item to accommodate print-specific checkout features, such as file upload URLs. This is to be addressed in collaboration with the Checkout Team without redefining the print product object.
- **Cross-domain schema references.** The reference schema points from the coalition's domain to the product description schema at `ptpge.org`. Whether UCP permits schema references across domains remains to be confirmed.
- **Proposed terms.** During the public beta of the PTPGE specification, all terms have the status `proposed`, and their definitions may be refined. Term URIs remain unchanged, and because the fingerprint is computed from these URIs, changes to term definitions do not affect the fingerprint. The scope and requirements of the "v1 freeze" identified in resolution R5 remain to be defined.
- **Complete checkout example.** The current example represents a single checkout line item. A complete checkout example, validated against the UCP checkout schema, remains to be developed in collaboration with the Checkout Team.
- **Independent implementation.** The print product object is currently used in live storefronts based on a single implementation. A second, independent implementation is one of the requirements identified in resolution R5. Contributions toward additional implementations are encouraged.

## Contributing

The technical projects of the Agentic Print Industry Coalition are open to contributions from the broader community. Formal participation in the coalition is not required to contribute.

We welcome developers, technical experts, print service providers, and other interested parties to engage in discussions, report issues, propose enhancements, and contribute to the development of specifications, software, documentation, and supporting resources.

See [Contributing](CONTRIBUTING.md) for general information on participation and contributions.

### Scope of Contributions

This repository supports the application and integration of the PTPGE specification for agentic print procurement. The PTPGE specification itself is published and maintained separately by the PTPGE Association.

The appropriate contribution process depends on the scope of the proposed change:

- **Application and integration of the PTPGE specification:** Contributions related to the reference schema, examples, implementation guidance, and supporting documentation should be directed to this repository.
- **Development of the PTPGE specification:** Contributions related to terms, product templates, translations, and identity methods should be submitted through the [PTPGE contribution process](https://ptpge.org/contribute/) or as an issue in [ptpge/ptpge-specification](https://github.com/ptpge/ptpge-specification). Changes to meaning go to the Product ID subcommittee of the Ghent Workgroup for a recommendation, and the Editor of PTPGE Association decides, with the reason stated.

Adopted changes are published in the next release.

Contributions submitted to the wrong repository will be directed to the appropriate project.

## Out of Scope

- **Checkout process.** Pricing, print file submission, proof approval, and fulfillment are the responsibility of the Checkout Team (resolution R3).
- **XJDF implementation.** XJDF is recommended, but not required, for the handoff to print production after an order is placed (resolution R4). The scope of this repository is limited to developing the mapping between the print product object and XJDF for implementations that use it.

## License

### PTPGE Specification

The [PTPGE specification](https://ptpge.org/) is published by the PTPGE Association under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. This repository refers to it and does not contain it, so the notice below applies to the repository's own files and not to the PTPGE specification.

> [!IMPORTANT]
> **Interim Contribution and Licensing Notice**
>
> The Agentic Print Industry Coalition is an open initiative committed to the collaborative development and open publication of technical specifications, software, documentation, and supporting resources.
>
> While the Agentic Print Industry Coalition has not yet adopted a formal Contributor License Agreement (CLA) or project licensing policy, all contributions to its technical projects should be made with the understanding that these projects are intended to be released under open licensing terms and, where appropriate, contributed to the Universal Commerce Protocol (UCP) under the Apache License, Version 2.0.
>
> Contributors should only submit materials that they have the authority to make available under such terms.
>
> Contributions may be subject to additional licensing and Contributor License Agreement requirements once these policies have been formally adopted.
