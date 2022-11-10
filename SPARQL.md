Oxigraph implements SPARQL, both for queries and updates.

# Query

Oxigraph provides stable support for [SPARQL 1.1 Query](https://www.w3.org/TR/sparql11-query/) with some differences and some extensions.
Support for [SPARQL 1.1 Federated Query](https://www.w3.org/TR/sparql11-federated-query/) is also provided.

## Literals encoding

Oxigraph provides native support for numerical, calendar, and duration XSD literals. Their encodings have some precision limits and arithmetic operators do not work outside of these limits.

Useful definition: An **Oxigraph Decimal** is a decimal number that can be stored inside of a 128 bits signed integer (`i128` in Rust) when multiplied by 10¹⁸.

- `xsd:float` and `xsd:double` are encoded as native 32 bits and 64 bits floating points numbers (`f32` and `f64` in Rust).
- `xsd:integer` and its sub-types are encoded as 64 bits signed integers (`i64` in Rust).
- `xsd:decimal` are encoded using an _Oxigraph Decimal_.
- `xsd:dateTime`, `xsd:dateTimeStamp`, `xsd:time`, `xsd:date`, `xsd:gYearMonth`, `xsd:gYear`, `xsd:gMonthDay`, `xsd:gMonth` and `xsd:gDay` are encoded as their [time on timeline value](https://www.w3.org/TR/xmlschema11-2/#vp-dt-timeOnTimeline) using an _Oxigraph Decimal_ and an optional timezone offset in minutes using a 16 bits signed integers (`i16` in Rust).
- `xsd:dateTimeDuration` is encoded as a number of seconds using an _Oxigraph Decimal_.
- `xsd:yearMonthDuration` is encoded as a number of months using a  64 bits signed integers (`i64` in Rust).
- `xsd:duration` is encoded as a pair of a `xsd:yearMonthDuration`and a `xsd:dateTimeDuration`.

The literals encoding is _experimental_ and might change in the future. Changes are still considered breaking and will lead to a major Oxigraph update.

## Differences from the [SPARQL 1.1 Query spec](https://www.w3.org/TR/sparql11-query/) and the [SPARQL 1.1 Federated Query spec](https://www.w3.org/TR/sparql11-federated-query/) 

Some differences from the specification should be noted:
- Path queries that return all terms in the database are not supported yet. For example, the following query will fail:
  ```sparql
  SELECT * WHERE { ?s <http://example.com/p>? ?s }
  ```
- Oxigraph rejects some federated queries where the service URL is a variable. For example:
  ```sparql
  SELECT * WHERE { SERVICE ?service { ?s ?p ?o } VALUES ?service { <http://example.com> <http://example.org> } }
  ```
- Oxigraph follows RDF 1.1 when is it incompatible with SPARQL 1.1.
  - Plain literals have a datatype: `DATATYPE("foo") = xsd:string` and `DATATYPE("foo"@en) = rdf:langString`. This implies that `sameTerm("foo", "foo"^^xsd:string)` is true.
  - Blank nodes are allowed to be used as graph names inside of the results but it is still not allowed to write a blank node as a graph name inside of the query.
- Oxigraph normalizes numbers, boolean, calendar, and duration literals.
  - For numbers, the represented datatypes are `xsd:integer`, `xsd:decimal`, `xsd:float` and `xsd:double`. The XSD derived types of `xsd:integer` are transparently converted to `xsd:integer`. The lexical value is always normalized when it can be encoded using the native encoding support. For example `"01"^^xsd:integer` is normalized to `"1"^^xsd:integer`.
  - Booleans are normalized as `"true"^^xsd:boolean` and `"false"^^xsd:boolean`.
  - Calendar values (`xsd:dateTime`, `xsd:time`, `xsd:date`, `xsd:gYearMonth`, `xsd:gYear`, `xsd:gMonthDay`, `xsd:gMonth` and `xsd:gDay`) are normalized and serialized using the canonical form when they can be encoded using the native encoding support. For example `"01:01:01+00:00"^^xsd:date` is normalized as `"01:01:01Z"^^xsd:date`. `xsd:dateTimeStamp` is normalized as `xsd:dateTime`.
  - Duration values (`xsd:duration`, `xsd:dayTimeDuration` and `xsd:yearMonthDuration`) are normalized and serialized using the canonical form when they can be encoded using the native encoding support. For example `"PT3600S"^^xsd:duration` is normalized as `"PT1H"^^xsd:duration`.

## Extensions

### [SPARQL-star](https://w3c.github.io/rdf-star/cg-spec/editors_draft.html#sparql-star)

Oxigraph implements SPARQL-star following [the Community Group Report Draft](https://w3c.github.io/rdf-star/cg-spec/editors_draft.html#sparql-star).

This support is _experimental_ and might change following the [W3C RDF-star Working Group work](https://www.w3.org/groups/wg/rdf-star). Changes are still considered breaking and will lead to a major Oxigraph update.

### Operator on XSD datatypes.

Oxigraph supports more datatypes with native operators:
- Semantic equality (`=` and `!=`) and ordering (`>`, `>=`, `<`, `<=`) on `xsd:time`, `xsd:date`, `xsd:gYearMonth`, `xsd:gYear`, `xsd:gMonthDay`, `xsd:gMonth`, `xsd:gDay`, `xsd:duration`, `xsd:dayTimeDuration` and `xsd:yearMonthDuration` following the [XML Schema Definition specification](https://www.w3.org/TR/xmlschema11-2/).
- Algebraic operators (`+`, `-`, `*`, `/`) on calendar and duration literals following [XPath 2.0 Functions and Operators spec](https://www.w3.org/TR/xquery-operators/).
- `YEAR`, `MONTH`, `DAY`, `HOURS`, `MINUTES`, `SECONDS`, `TIMEZONE` an `TZ` functions on `xsd:time`, `xsd:date`, `xsd:gYearMonth`, `xsd:gYear`, `xsd:gMonthDay`, `xsd:gMonth` and `xsd:gDay`.

The fact that these operators are implemented on these datatypes is _stable_ and should not change. The actual behaviors are _experimental_ and might change if, e.g. SPARQL 1.2 is created with a conflicting point of view on these operators' behaviors.


# Update

Oxigraph provides stable support for [SPARQL 1.1 UPDATE](https://www.w3.org/TR/sparql11-update/) with some extensions.

The store records the presence of empty graphs and, so, properly supports the `CREATE` and `DROP` operations.

The `LOAD` operation is supported with the [Turtle](https://www.w3.org/TR/turtle/), [N-Triples](https://www.w3.org/TR/n-triples/), and [RDF XML](https://www.w3.org/TR/rdf-syntax-grammar/) formats. A valid `Content-Type` should be returned by HTTP responses.

Oxigraph implements SPARQL-star Update following [the Community Group Report Draft](https://w3c.github.io/rdf-star/cg-spec/editors_draft.html#sparql-star-update). This support is _experimental_ and might change following the [W3C RDF-star Working Group work](https://www.w3.org/groups/wg/rdf-star). Changes are still considered breaking and will lead to a major Oxigraph update.