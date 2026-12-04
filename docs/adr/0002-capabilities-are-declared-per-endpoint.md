# Capabilities are declared per endpoint

## Context

Endpoints can be served by different backends. `GET /entities` might read a
database while `POST /search` reads a search index, so one can support a sort
that the other can't.

## Decision

A capability that can differ between endpoints is declared under each
endpoint, such as `entities.sorts`, `files.sorts` and `search.sorts`, even
when the values repeat. A value that the specification always provides, such
as the `relevance` sort on `POST /search`, is not declared.

## Consequences

- An implementation can support different values on each endpoint.
- Clients read one declaration for the endpoint they call, and never combine
  several.
- An implementation that supports the same values on several endpoints repeats
  them.
