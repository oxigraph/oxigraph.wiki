Oxigraph implements SPARQL, both for queries and updates.

# Query

Oxigraph provides stable support for [SPARQL 1.1 Query](https://www.w3.org/TR/sparql11-query/) with some differences and some extensions.
Support for [SPARQL 1.1 Federated Query](https://www.w3.org/TR/sparql11-federated-query/) is also provided.

## Literals encoding

Oxigraph provides native support for numerical, calendar, and duration XSD literals. Their encodings have some precision limits and arithmetic operators do not work outside of these limits.

Useful definition: An **Oxigraph Decimal** is a decimal number that can be stored inside of a 128 bits signed integer (`i128` in Rust) when multiplied by 10¹⁸.

- [`xsd:float`](https://www.w3.org/TR/xmlschema11-2/#float) and [`xsd:double`](https://www.w3.org/TR/xmlschema11-2/#double) are encoded as native 32 bits and 64 bits floating points numbers (`f32` and `f64` in Rust).
- [`xsd:integer`](https://www.w3.org/TR/xmlschema11-2/#integer) and its sub-types are encoded as 64 bits signed integers (`i64` in Rust).
- [`xsd:decimal`](https://www.w3.org/TR/xmlschema11-2/#decimal) are encoded using an _Oxigraph Decimal_.
- [`xsd:dateTime`](https://www.w3.org/TR/xmlschema11-2/#dateTime), [`xsd:dateTimeStamp`](https://www.w3.org/TR/xmlschema11-2/#dateTimeStamp), [`xsd:time`](https://www.w3.org/TR/xmlschema11-2/#time), [`xsd:date`](https://www.w3.org/TR/xmlschema11-2/#date), [`xsd:gYearMonth`](https://www.w3.org/TR/xmlschema11-2/#gYearMonth), [`xsd:gYear`](https://www.w3.org/TR/xmlschema11-2/#gYear), [`xsd:gMonthDay`](https://www.w3.org/TR/xmlschema11-2/#gMonthDay), [`xsd:gMonth`](https://www.w3.org/TR/xmlschema11-2/#gMonth) and [`xsd:gDay`](https://www.w3.org/TR/xmlschema11-2/#gDay) are encoded as their [time on timeline value](https://www.w3.org/TR/xmlschema11-2/#vp-dt-timeOnTimeline) using an _Oxigraph Decimal_ and an optional timezone offset in minutes using a 16 bits signed integers (`i16` in Rust).
- [`xsd:dayTimeDuration`](https://www.w3.org/TR/xmlschema11-2/#dayTimeDuration) is encoded as a number of seconds using an _Oxigraph Decimal_.
- [`xsd:yearMonthDuration`](https://www.w3.org/TR/xmlschema11-2/#yearMonthDuration) is encoded as a number of months using a  64 bits signed integers (`i64` in Rust).
- [`xsd:duration`](https://www.w3.org/TR/xmlschema11-2/#duration) is encoded as a pair of a `xsd:yearMonthDuration` and a `xsd:dayTimeDuration`.

The literals encoding is _experimental_ and might change in the future. Changes are still considered breaking and will lead to a major Oxigraph update.

## Differences from the [SPARQL 1.1 Query spec](https://www.w3.org/TR/sparql11-query/) and the [SPARQL 1.1 Federated Query spec](https://www.w3.org/TR/sparql11-federated-query/) 

Some differences from the specification should be noted:
- Oxigraph rejects some federated queries where the service URL is a variable. For example:
  ```sparql
  SELECT * WHERE { SERVICE ?service { ?s ?p ?o } VALUES ?service { <http://example.com> <http://example.org> } }
  ```
- Oxigraph follows RDF 1.1 when is it incompatible with SPARQL 1.1.
  - Plain literals have a datatype: `DATATYPE("foo") = xsd:string` and `DATATYPE("foo"@en) = rdf:langString`. This implies that `sameTerm("foo", "foo"^^xsd:string)` is true.
  - Blank nodes are allowed to be used as graph names inside of the results but it is still not allowed to write a blank node as a graph name inside of the query.
- Oxigraph normalizes numbers, boolean, calendar, and duration literals.
  - For numbers, the represented datatypes are [`xsd:integer`](https://www.w3.org/TR/xmlschema11-2/#integer), [`xsd:decimal`](https://www.w3.org/TR/xmlschema11-2/#decimal), [`xsd:float`](https://www.w3.org/TR/xmlschema11-2/#float) and [`xsd:double`](https://www.w3.org/TR/xmlschema11-2/#double). The XSD derived types of `xsd:integer` are transparently converted to `xsd:integer`. The lexical value is always normalized when it can be encoded using the native encoding support. For example `"01"^^xsd:integer` is normalized to `"1"^^xsd:integer`.
  - Booleans are normalized as `"true"^^xsd:boolean` and `"false"^^xsd:boolean`.
  - Calendar values ([`xsd:dateTime`](https://www.w3.org/TR/xmlschema11-2/#dateTime), [`xsd:time`](https://www.w3.org/TR/xmlschema11-2/#time), [`xsd:date`](https://www.w3.org/TR/xmlschema11-2/#date), [`xsd:gYearMonth`](https://www.w3.org/TR/xmlschema11-2/#gYearMonth), [`xsd:gYear`](https://www.w3.org/TR/xmlschema11-2/#gYear), [`xsd:gMonthDay`](https://www.w3.org/TR/xmlschema11-2/#gMonthDay), [`xsd:gMonth`](https://www.w3.org/TR/xmlschema11-2/#gMonth) and [`xsd:gDay`](https://www.w3.org/TR/xmlschema11-2/#gDay)) are normalized and serialized using the canonical form when they can be encoded using the native encoding support. For example `"01:01:01+00:00"^^xsd:date` is normalized as `"01:01:01Z"^^xsd:date`. [`xsd:dateTimeStamp`](https://www.w3.org/TR/xmlschema11-2/#dateTimeStamp) is normalized to `xsd:dateTime`.
  - Duration values ([`xsd:duration`](https://www.w3.org/TR/xmlschema11-2/#duration), [`xsd:dayTimeDuration`](https://www.w3.org/TR/xmlschema11-2/#dayTimeDuration) and [`xsd:yearMonthDuration`](https://www.w3.org/TR/xmlschema11-2/#yearMonthDuration)) are normalized and serialized using the canonical form when they can be encoded using the native encoding support. For example `"PT3600S"^^xsd:duration` is normalized as `"PT1H"^^xsd:duration`.

## Extensions

### [SPARQL-star](https://w3c.github.io/rdf-star/cg-spec/editors_draft.html#sparql-star)

Oxigraph implements SPARQL-star following [the Community Group Report Draft](https://w3c.github.io/rdf-star/cg-spec/editors_draft.html#sparql-star).

This support is _experimental_ and might change following the [W3C RDF-star Working Group work](https://www.w3.org/groups/wg/rdf-star). Changes are still considered breaking and will lead to a major Oxigraph update.

### SPARQL 1.2 Community Group SPARQL Enhancement Proposals

Oxigraph implements some [SPARQL Enhancement Proposals](https://github.com/w3c/sparql-12/tree/main/SEP) from the W3C SPARQL 1.2 Community Group:

#### [SEP 0002](https://github.com/w3c/sparql-12/blob/main/SEP/SEP-0002/sep-0002.md): calendar and duration operations

Oxigraph supports more datatypes with native operators:
- Semantic equality (`=` and `!=`) and ordering (`>`, `>=`, `<`, `<=`) are possible on [`xsd:time`](https://www.w3.org/TR/xmlschema11-2/#time), [`xsd:date`](https://www.w3.org/TR/xmlschema11-2/#date), [`xsd:gYearMonth`](https://www.w3.org/TR/xmlschema11-2/#gYearMonth), [`xsd:gYear`](https://www.w3.org/TR/xmlschema11-2/#gYear), [`xsd:gMonthDay`](https://www.w3.org/TR/xmlschema11-2/#gMonthDay), [`xsd:gMonth`](https://www.w3.org/TR/xmlschema11-2/#gMonth), [`xsd:gDay`](https://www.w3.org/TR/xmlschema11-2/#gDay), [`xsd:duration`](https://www.w3.org/TR/xmlschema11-2/#duration), [`xsd:dayTimeDuration`](https://www.w3.org/TR/xmlschema11-2/#dayTimeDuration) and [`xsd:yearMonthDuration`](https://www.w3.org/TR/xmlschema11-2/#yearMonthDuration) following the [XML Schema Definition specification](https://www.w3.org/TR/xmlschema11-2/) and the [XPath comparison operators on duration, date and time values](https://www.w3.org/TR/xquery-operators/#comp.duration.datetime). Equality and ordering is also possible between `xsd:duration` and its two derived types using [the approach described in the XML Schema specification](https://www.w3.org/TR/xmlschema11-2/#duration).
- Algebraic operators (`+`, `-`, `*`, `/`) are sometime available on calendar and duration literals following [XPath 2.0 Functions and Operators spec](https://www.w3.org/TR/xquery-operators/). This includes [XPath Aarithmetic operators on durations, dates and times](https://www.w3.org/TR/xquery-operators/#dateTime-arithmetic) and additions and subtractions on `xsd:duration`, `xsd:dayTimeDuration` and `xsd:yearMonthDuration`.
- `YEAR`, `MONTH`, `DAY`, `HOURS`, `MINUTES`, `SECONDS`, `TIMEZONE` an `TZ` functions are implemented on [`xsd:time`](https://www.w3.org/TR/xmlschema11-2/#time), [`xsd:date`](https://www.w3.org/TR/xmlschema11-2/#date), [`xsd:gYearMonth`](https://www.w3.org/TR/xmlschema11-2/#gYearMonth), [`xsd:gYear`](https://www.w3.org/TR/xmlschema11-2/#gYear), [`xsd:gMonthDay`](https://www.w3.org/TR/xmlschema11-2/#gMonthDay), [`xsd:gMonth`](https://www.w3.org/TR/xmlschema11-2/#gMonth) and [`xsd:gDay`](https://www.w3.org/TR/xmlschema11-2/#gDay) using plain access on the [seven property model fields](https://www.w3.org/TR/xmlschema11-2/#theSevenPropertyModel).
- The [`xsd:time`](https://www.w3.org/TR/xmlschema11-2/#time) and [`xsd:date`](https://www.w3.org/TR/xmlschema11-2/#date) cast operations are provided. They are only able to cast from `xsd:string` or from `xsd:dateTime`.
- The [`xsd:duration`](https://www.w3.org/TR/xmlschema11-2/#duration), [`xsd:dayTimeDuration`](https://www.w3.org/TR/xmlschema11-2/#dayTimeDuration) and [`xsd:yearMonthDuration`](https://www.w3.org/TR/xmlschema11-2/#yearMonthDuration) cast operations are provided. They are only able to cast from `xsd:string` or from `xsd:duration`.
- The `ADJUST` function is also present to set an other timezone to a calendar value. It's interface is `ADJUST(CALENDAR_VALUE, xsd:dayTimeDuration)`.

The fact that these operators are implemented on these datatypes is _stable_ and should not change. The actual behaviors are _experimental_ and might change if, e.g. SPARQL 1.2 is created with a conflicting point of view on these operators' behaviors. The `ADJUST` function is _unstable_ and its behaviors might change.

#### [SEP 0006](https://github.com/w3c/sparql-12/blob/main/SEP/SEP-0002/sep-0006.md) and [SEP 0007](https://github.com/w3c/sparql-12/blob/main/SEP/SEP-0002/sep-0007.md): lateral joins

Oxigraph implements the `LATERAL` keyword following the behaviors described in [SEP 0006](https://github.com/w3c/sparql-12/blob/main/SEP/SEP-0002/sep-0006.md). This implementation is compatible with [Apache Jena](https://jena.apache.org/documentation/query/lateral-join.html).

The `LATERAL` operator is _experimental_ and might change in major Oxigraph releases.


# Update

Oxigraph provides stable support for [SPARQL 1.1 UPDATE](https://www.w3.org/TR/sparql11-update/) with some extensions.

The store records the presence of empty graphs and, so, properly supports the `CREATE` and `DROP` operations.

The `LOAD` operation is supported with the [Turtle](https://www.w3.org/TR/turtle/), [N-Triples](https://www.w3.org/TR/n-triples/), and [RDF XML](https://www.w3.org/TR/rdf-syntax-grammar/) formats. A valid `Content-Type` should be returned by HTTP responses.

Oxigraph implements SPARQL-star Update following [the Community Group Report Draft](https://w3c.github.io/rdf-star/cg-spec/editors_draft.html#sparql-star-update). This support is _experimental_ and might change following the [W3C RDF-star Working Group work](https://www.w3.org/groups/wg/rdf-star). Changes are still considered breaking and will lead to a major Oxigraph update.