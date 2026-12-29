# MapML inline content: MapMLEncoder, and the Java changes of GEOS-12360

## Part 1. MapMLEncoder and inline content

Inline content is the text/mapml `Mapml` document, written by the same encoder and `Wrapper`, with the root written as a `<map-layer>` instead of `<mapml->`.

### The encoder before this work

`MapMLEncoder` marshals a JAXB `Mapml` object. JAXB doesn't write the output directly; it calls a StAX `XMLStreamWriter`. The `Wrapper` class sits between JAXB and the real writer (Woodstox) and already did three things:

- **Forced the default namespace:** every element and namespace declaration goes out with prefix `""`, so you never see `ns2:map-extent`.
- **Avoided self-closing tags:** every `writeEmptyElement` becomes a start tag plus an end tag, e.g. `<map-input …></map-input>` rather than `<map-input …/>`. That's what makes the XML safe for the HTML parser.
- **Pretty-printed:** it indents the output when the global "Verbose XML output" setting is on.

### What was added for inline content

**A new method:** `encodeAsLayer(Mapml, Map<String,String> attributes, boolean prettyPrint)` returns a string of markup. It sets up the same `Wrapper` and marshaller as `encode()`, switches the wrapper into a new "layer mode" with `setLayer("map-layer", attributes)`, and marshals into a `StringWriter`.

**Before marshalling, it removes three things from the document:**

- `<map-base>`, which doesn't apply inside a layer; the URLs are absolute anyway.
- `<map-meta charset>` and `<map-meta http-equiv>`, which describe a document, not a layer.

This changes the `Mapml` object passed in. That's safe because the object is built fresh for each request.

**Layer mode in `Wrapper`** uses a few fields: `layerName`, `layerAttributes`, a stack called `written`, a flag called `skipAttributes`, and the set `UNWRAPPED` (`map-head`, `map-body`). All three `writeStartElement` variants first call `startLayerElement()`:

1. **The root element (`mapml-`):** it's written as `<map-layer>` with the caller's attributes. `skipAttributes` is then set, so the root's own attributes and namespace declaration are discarded.
2. **`map-head` and `map-body`, directly under the root:** no tags are written and the indent depth isn't increased. Their children therefore become direct children of `<map-layer>`.
3. **Everything else:** written as usual.

For each element it pushes `true` or `false` onto `written`, recording whether its tags were written. `writeEndElement()` pops that value and skips the end tag if the start tag was skipped. `skipAttributes` is cleared at the next element or text.

**Why rename the root instead of dropping it:** Woodstox checks the output's structure and refuses a second root element. Without `<mapml->`, the head and body children would all be top-level elements. Keeping one root and renaming it keeps the output well-formed. It also needs no post-processing of the string.

### How it's called

**WMS GetMap:**

1. `MapMLHTMLOutputFormat.produceMap` works out the options (request, then the layer's stored value, then the global default).
2. It builds a `MapMLDocumentBuilder` with those options and calls `getMapMLHTMLDocument(encoder, verbose)`. `verbose` is the same global setting text/mapml uses.
3. For `mapmlcontent:inline`, after `initialize()` the builder calls `prepareDocument()`, the same code that produces the text/mapml response. It then calls:

```java
encoder.encodeAsLayer(mapml, MapMLHTMLOutput.layerAttributes(layerLabel, lang), prettyPrint)
```

`layerAttributes` gives `label`, `lang` (only when the layer has language alternates) and `checked=""`, in that order. The resulting string goes to `HTMLOutputBuilder.setInlineLayer()`. `MapMLHTMLOutput.toHTML()` then writes it inside `<mapml-viewer>` in place of the `<map-layer src>`. Any language-alternate layers are still added as remote `<map-layer src>` elements.

**WFS GetFeature:**

1. `MapMLHTMLGetFeatureOutputFormat.write` calls `MapMLGetFeatureOutputFormat.getMapMLDocument(...)`. That method was pulled out of `write()` so both output formats build the document the same way.
2. It then calls `encodeAsLayer(mapml, layerAttributes(layerInfo.getTitle()), verbose)`.

### Namespaces: XML versus HTML

**In the XML (text/mapml):** `package-info.java` puts every MapML element in `http://www.w3.org/1999/xhtml`, as the default namespace with prefix `""`. JAXB writes the namespace declaration once, on the root:

```xml
<mapml- xmlns="http://www.w3.org/1999/xhtml">
```

The children are in the same namespace and inherit that declaration, so they don't repeat it. The writer only writes the declarations it is explicitly asked to write, and `Wrapper` forces prefix `""`. The XML parser therefore puts every element in the XHTML namespace.

**In inline HTML:** that root declaration is the only one JAXB writes for MapML elements, and layer mode discards it along with the root. The children are still written as being in the XHTML namespace, but nothing declares it, so no `xmlns` appears on `<map-layer>` or anything inside it.

None is needed. The HTML parser puts every element it creates, custom elements included, into the HTML namespace, and that namespace's URI is `http://www.w3.org/1999/xhtml`. So both parsers produce elements in the same namespace, and MapML.js gets an equivalent DOM either way.

**One exception: feature property tables.** In feature output, `<map-properties>` contains HTML built as a string, starting with `<table xmlns="http://www.w3.org/1999/xhtml">`. JAXB copies that string's markup into the output, and because it comes after the root, layer mode doesn't remove its declaration. An inline WFS response from a running GeoServer shows it:

```html
<map-layer label="USA Population" checked="">…<map-properties><table xmlns="http://www.w3.org/1999/xhtml">
```

It's harmless. HTML allows `xmlns` on an HTML element only with exactly this value, and the parser ignores it. But the WMS test's "no `xmlns`" assertion only covers image content with no features, so it doesn't cover this case. If inline output should have no `xmlns` at all, layer mode could also drop declarations of the XHTML namespace when it's the default namespace. That would be a small change in `writeDefaultNamespace` and `writeNamespace`.

**Escaping is the same in both:** the writer escapes `&`, `<` and `"` in attributes and `&`, `<` and `>` in text. That is valid HTML, and the HTML parser decodes it the same way the XML parser does.

## Part 2. The Java changes in GEOS-12360 (commit 6da5181eb6)

All files are under `src/extension/mapml/src/main/java/org/geoserver/` unless shown otherwise. Each entry ends with the test changes that go with it. Changes made after this commit are not included: removing the unused no-argument `getMapMLHTMLDocument()`, and the `buildGetMap` width/height fix with its tests.

### mapml/MapMLConstants.java

Adds the two `FORMAT_OPTIONS` names, `mapmlviewer` and `mapmlcontent`, and their metadata keys, `mapml.viewer` and `mapml.content`. The metadata keys are used both for a layer's or layer group's stored value and for the global defaults. It also adds the Wicket ids `viewer` and `content`.

*Tests:* none of their own; the tests below use the constants.

### mapml/MapMLHTMLOptions.java (new)

Holds the five HTML preview options: viewer, content, use tiles, use features and use multi-extents. `Viewer` and `Content` are enums, and each `Viewer` knows its script path under `viewer/widget/`.

- **`resolve()`:** takes each option from the request's `FORMAT_OPTIONS`, else the layer's metadata, else the global metadata, else the built-in default. Option names and values are matched without regard to case, and an invalid value is logged and skipped.
- **Helpers:**
  - `getLayerMetadata()` returns the metadata of a single named layer or layer group, or null when several are requested.
  - `getGlobalMetadata()` returns the global settings' metadata.
  - `seedFromGlobal()` copies the global defaults into a layer's metadata wherever it has no value of its own.
  - `areMapMLFormatOptions()` reports whether every option name is a MapML one.
  - `toFormatOptions()` writes all five options as a `FORMAT_OPTIONS` value.

*Tests:* new `MapMLHTMLOptionsTest`:

- `testRequestThenLayerThenGlobalThenBuiltIn` checks the order of precedence.
- `testInvalidValuesFallBack` checks that invalid values are skipped.
- `testSeedFromGlobalKeepsLayerValues` checks that seeding doesn't overwrite a layer's own values.
- `testAreMapMLFormatOptions` checks the name check.

### mapml/MapMLEncoder.java

Adds `encodeAsLayer` and the `Wrapper`'s layer mode (see Part 1).

*Tests:* `MapMLHTMLOptionsTest.testEncodeAsLayer` builds a small `Mapml`. It checks that the output has no `/>`, `xmlns`, `map-head`, `map-body`, `map-base` or charset meta. It also checks that Jsoup's HTML parser nests the elements correctly: `map-title` and `map-meta` directly in the layer, `map-input` empty, and the `map-link` `tref` decoded.

### mapml/MapMLDocumentBuilder.java

- **New constructor:** a 4-argument constructor takes the resolved `MapMLHTMLOptions`. When given, they replace the request's use tiles, use features and multi-extent values. That has to happen in the constructor, because those values decide how layer groups are expanded. The old 3-argument constructor passes `null`.
- **`transparent`:** for HTML requests it now defaults to `true`, as the remote `src` always did, so inline image links aren't opaque.
- **`getMapMLHTMLDocument(encoder, prettyPrint)`:** sets the viewer. For inline content it calls `prepareDocument()` and `encoder.encodeAsLayer(...)`. The no-argument version stays and delegates with `null` and `false`.
- **Language alternates:** for a single layer whose name ends in a language tag, `getLanguages()` (using `MapMLLanguageAlternates`) gives the layer's `lang` and its alternates. Each alternate gets a `buildGetMap` URL with its own default style and is added as a remote alternate layer.

*Tests:* `MapMLWMSTest` adds:

- **Helpers:** `htmlPath`, `viewerScript` and `links`.
- **`testHTMLViewer`:** each viewer value, case-insensitive, and an invalid value falling back to Leaflet.
- **`testHTMLOptionsDefaultToLayerThenGlobal`:** the layer's stored value, the request overriding it, and a multi-layer request using the global default.
- **`testHTMLInlineContent`:** a multi-extent request. The inline layer has no `src`, no `xmlns` and no wrapper elements. Its `map-extent`, `map-input`, `map-link` and `map-meta` match those of the remote document.

The alternates are covered by the new `MapMLLanguageAlternatesTest` (see `MapMLLanguageAlternates.java`).

### mapml/MapMLLanguageAlternates.java (new)

Finds the parallel versions of a layer or layer group whose name ends in a BCP 47 tag. For example, `Lakes-fr` has `Lakes-en`, `Lakes-fr-CA` and `Lakes-zh-Hant`.

- **Where it looks:** only in the same workspace (global groups for a global group), and only at enabled, advertised layers and groups.
- **Tag case:** tags are normalized: `fr-ca` becomes `fr-CA`, and `zh-hant` becomes `zh-Hant`.
- **Names with several splits:** a name like `roads-fr-CA` can split into a base name and a tag in more than one way. The shortest base name that has alternates wins.
- **What isn't an alternate:** the un-suffixed layer, and a second layer in the same language.

*Tests:* new `MapMLLanguageAlternatesTest`. It sets up `Lakes-en/-fr/-fr-CA/-zh-Hant`, plus three layers that must not be picked up: a disabled `-de`, `Lakes-legacy`, and `-es` in another workspace.

- `testAlternatesOfLocalizedLayer` checks the `srclang` and label order, that each alternate uses its own default style but the current filter and `format_options`, and that each alternate's `src` actually returns its layer.
- `testAlternatesInWorkspaceService` checks the workspace-scoped `cite/wms` URLs.
- `testLanguageTagOfSeveralSubtags` checks that `Lakes-fr-CA` is read as `Lakes` plus `fr-CA`.
- `testNoAlternates` covers the cases with no alternates.
- `testInlineLayerHasLang` checks that the inline layer gets `lang` rather than `srclang`, while its alternates stay remote.
- `testLanguageTag` unit-tests the tag normalization.

### mapml/MapMLHTMLOutput.java

- **Viewer script:** loads `viewer/widget/` plus the viewer's script path, instead of always `mapml.js`.
- **Inline content:** writes the inline `<map-layer>` markup instead of the remote one when it's given.
- **Alternates:** the remote `<map-layer>` gets a `srclang` when there are alternates, and each alternate is added as a remote `<map-layer srclang>`. The new `AlternateLayer` record and `appendRemoteLayer()` support this.
- **`layerAttributes(label[, lang])`:** builds the attributes of the inline layer.
- **CSS fix:** a stray `n` had turned the rule into `nmap-layer { display: none; }`. It's fixed.

*Tests:* covered by the `MapMLWMSTest` and `MapMLLanguageAlternatesTest` tests above. The CSS fix has no test of its own.

### mapml/MapMLHTMLOutputFormat.java

- **Constructor:** now takes the `MapMLEncoder`; `applicationContext.xml` passes it as the second constructor argument.
- **`produceMap`:** resolves the options from the request's `FORMAT_OPTIONS`, the single requested layer's metadata and the global metadata. It then calls the 4-argument builder and `getMapMLHTMLDocument(encoder, verbose)`.

*Tests:* the `MapMLWMSTest` HTML tests above.

### mapml/MapMLGetFeatureOutputFormat.java

The document building moved out of `write()` into a package-private `getMapMLDocument(response, operation, base, path, query)`. The base URL, path and query, used for the alternate-projection links, are now arguments rather than fields, so the HTML format can supply its own. `write()` now just calls it and encodes the result.

*Tests:* no changes; the existing `MapMLGetFeatureOutputFormatTest` covers the text/mapml output, and the inline WFS test below also exercises the new method.

### mapml/MapMLHTMLGetFeatureOutputFormat.java

- **Wiring:** the `MapMLEncoder` and the `MapMLGetFeatureOutputFormat` are `@Autowired`.
- **Options:** resolved from the WFS request's `FORMAT_OPTIONS` (through `GetFeatureRequest.adapt`), the feature type's layer metadata and the global metadata.
- **Inline content:** builds the document with `getMapMLDocument(...)`, using the request's query with the output format set to MAPML, and calls `encodeAsLayer`.

*Tests:* `MapMLHTMLGetFeatureTest.testHTMLViewerAndInlineContent` stores `maplibre` and `inline` on `Lakes`, then requests `mapmlviewer:openlayers`. It checks that the request's viewer wins and the layer's content setting applies: the OpenLayers script, no `src`, and the layer title as label. It also checks that the inline features' coordinates and alternate projections match the remote document's.

### mapml/MapMLURLBuilder.java

`hasVendorParams()` no longer treats `FORMAT_OPTIONS` made only of MapML names (`areMapMLFormatOptions`) as vendor parameters. Without this, an inline preview would stop a "Client Requests: Remote" cascaded layer from requesting the remote server directly.

*Tests:* `MapMLWMSProxyTest.testMapMLHTMLInlineCascading` requests the HTML preview with `mapmlcontent:inline;mapmlviewer:openlayers` and no `mapml-wms-format`. It checks that the inline image link points at the remote WMS. The test fails without the fix.

### mapml/MapMLLayerConfigurationPanel.java

- **Seeding:** calls `seedFromGlobal()` on the resource metadata, so a new layer starts with the global defaults and saves them.
- **New controls:** adds the Viewer and Content radio choices.
- **Format-option labels:** adds a label under each of the five settings, e.g. `mapmlusetiles:true`. For Use Tiles and Use Features, the existing Ajax update of the mime dropdown also updates the label; Use Multi-Extents gets its own change behavior.

*Tests:* in `MapMLLayerConfigurationPanelTest`, `testMapMLPanel` and `testMapMLPanelWithRasterData` now expect `false` rather than `null` for the three checkboxes, because of seeding. The new `testViewerAndContentStartFromGlobal`:

1. Sets global defaults of `maplibre` and `inline`, and checks that the panel starts with them and with matching labels.
2. Changes the viewer through its Ajax behavior and the multi-extents checkbox through its change event, and checks the labels update.
3. Submits the form and checks the stored metadata.

### mapml/MapMLLayerGroupConfigurationPanel.java

The same changes as the layer panel, applied to the layer group's own metadata.

*Tests:* in `MapMLLayerGroupConfigurationPanelTest`, `testMapMLPanel` and `testMapMLPanelWithMixedData` expect `false` rather than `null` for the checkboxes. There's no new test; the shared code is covered by the layer panel and global settings tests.

### mapml/web/MapMLChoices.java (new)

Shared Wicket helpers for the layer, layer group and global panels:

- **`addViewerChoice` and `addContentChoice`:** add a radio choice whose labels come from i18n, plus its format-option label updated by Ajax.
- **`formatOption(id, option, model)`:** a checkbox's label, e.g. `mapmlusetiles:false`.
- **`updateOnChange(checkBox, label)`:** adds a change behavior that updates the label.

*Tests:* none of its own; covered by the panel tests and `MapMLTCRSTest`.

### mapml/web/MapMLDefaultsPanel.java (new)

The global defaults panel on the MapML Settings page. It edits `GeoServerInfo.settings.metadata` with the same five controls and labels. It seeds the built-in defaults so the radios aren't blank before the first save.

*Tests:* `MapMLTCRSTest.testSaveHTMLDefaults` checks the initial values and labels (`leaflet`, `remote`, `mapmlusetiles:false`). It then selects MapLibre and Inline, ticks Use Tiles, saves, and checks the global metadata.

### mapml/web/MapMLTCRSSettingsPage.java

Adds `MapMLDefaultsPanel` under the TCRS palette. The page's title and description, "MapML Settings" and "Global settings for MapML", come from `GeoServerApplication.properties`.

*Tests:* covered by `MapMLTCRSTest.testSaveHTMLDefaults`; the existing TCRS palette test is unchanged.

### web/demo/MapMLFormatLink.java

The Layer Preview's MapML link now builds its `format_options` with `MapMLHTMLOptions.defaults(layerMetadata, globalMetadata).toFormatOptions()`. That adds `mapmlviewer` and `mapmlcontent`, and falls back to the global defaults. It replaces the old hard-coded `isUseParameter` code and its constants.

*Tests:* in `MapMLMapPreviewTest`:

- **A vacuous test fixed:** `assertLink` read the name from the wrong column, so it never found `cgf:Lines` and asserted nothing. It now reads the right column, reads the link from `commonFormat:3:theLink`, and fails if the row isn't found.
- **Updated expectations:** the three existing expected URLs gain `mapmlviewer:leaflet;mapmlcontent:remote` and use `&` rather than `&amp;`.
- **New `testUrlFormatGlobalDefaults`:** the layer's viewer (`openlayers`) wins over the global default, and the global content (`inline`) is used.
- **Cleanup:** `tearDown` also clears the viewer and content metadata.
