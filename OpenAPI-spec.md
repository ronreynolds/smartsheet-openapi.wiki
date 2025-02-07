# Objective
to make the Smartsheet OpenAPI spec as clean and usable as possible.  unfortunately this is not the OFFICIAL Smartsheet OpenAPI spec (yet?) but i think it's more important that users of the Smartsheet have an alternative that works rather than waiting/hoping for Smartsheet to fix the spec (which was, AFAIK, entirely written to generate the [API documentation at Redocly](https://smartsheet.redoc.ly/)).

# Principals
[this](https://learn.openapis.org/best-practices.html#describing-large-apis) looks like a good source of guiding principals when create/updating an OpenAPI spec. 
* DRY - If the same piece of YAML or JSON appears more than once in the document, it’s time to move it to the `components` section and reference it from other places using `$ref` (See [Reusing Descriptions](https://learn.openapis.org/specification/components). 
  * Not only will the resulting document be smaller but it will also be much easier to maintain).
* Components can be referenced from other documents, so you can even reuse them across different API descriptions!
* Split the description into several documents: Smaller files are easier to navigate, but too many of them are equally taxing. The key lies somewhere in the middle.
  * A good rule of thumb is to use the natural hierarchy present in URLs to build your directory structure. For example, put all routes starting with `/users` (like `/users` and `/users/{id}`) in the same file (think of it as a “sub-API”).
  * Bear in mind that some tools might have issues with large files, whereas some other tools might not handle too many files gracefully. The solution will have to take your toolkit into account.
* Use tags to keep things organized: [Tags](https://spec.openapis.org/oas/v3.1.0#oasTags) have not been described in the Specification chapter, but they can help you arrange your operations and find them faster. 
  * A tag is simply a piece of metadata (a unique name and an optional description) that you can attach to [operations](https://learn.openapis.org/specification/paths). 
  * Tools, specially [GUI editors](https://tools.openapis.org/categories/gui-editors), can then sort all your API’s operation by their tags to help you keep them organized.

# Issues
these pop up during the code-gen build phase that indicate some issues with the spec; not sure which lines are triggering these yet.
note, some of these might just be warnings that indicate minor (and ignorable) issues with the spec but best not to ignore until verified.
```
Failed to get the schema name: null
allOf schema `null` containing multiple types (not model) is not supported at the moment.
allOf schema `null` containing multiple types (not model) is not supported at the moment.
allOf schema `null` containing multiple types (not model) is not supported at the moment.
allOf schema `null` containing multiple types (not model) is not supported at the moment.
allOf schema `null` containing multiple types (not model) is not supported at the moment.
allOf schema `null` containing multiple types (not model) is not supported at the moment.

'oneOf' is intended to include only the additional optional OAS extension discriminator object. For more details, see https://json-schema.org/draft/2019-09/json-schema-core.html#rfc.section.9.2.1.3 and the OAS section on 'Composition and Inheritance'.
'oneOf' is intended to include only the additional optional OAS extension discriminator object. For more details, see https://json-schema.org/draft/2019-09/json-schema-core.html#rfc.section.9.2.1.3 and the OAS section on 'Composition and Inheritance'.
'oneOf' is intended to include only the additional optional OAS extension discriminator object. For more details, see https://json-schema.org/draft/2019-09/json-schema-core.html#rfc.section.9.2.1.3 and the OAS section on 'Composition and Inheritance'.

Failed to obtain schema from cell
Failed to obtain schema from cell
Failed to obtain schema from cell
```

# Changes
in order to have the code-generator generate actual TYPES (`class` or `enum`) all `schema` and `enum` elements embedded in `#/paths/` ~MUST~ SHOULD be moved to the `#/components/schemas/` section of the spec.  will probably also want to move enums out of types so they can be shared across types rather than being generated as inner-enums that are completely unshared across model types.

# Other Resources
* [Nice overview of OpenAPI (3.1)](https://docs.bump.sh/guides/openapi/specification/v3.1/introduction/what-is-openapi/)
* [More interesting OpenAPI pointers](https://www.speakeasy.com/openapi/schemas/enums)
  * in particular this article mentions using a single-value `enum` as a constant (which the Smartsheet spec uses)
* Official OpenAPI specs
  * [v3.0.3](https://swagger.io/specification/v3/) (Swagger)
  * [v3.1.0](https://spec.openapis.org/oas/v3.1.0) (OpenAPIs.org)
  * [v3.1.1](https://swagger.io/specification/) (Swagger; as of 2025-02-07)
