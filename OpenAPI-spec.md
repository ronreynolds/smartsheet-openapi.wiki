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