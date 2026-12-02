# HTTP, REST and JSON

**Presentation topic B02** · Team Project – IT · Vistula University · Basic track (≥ 40 minutes)

## Author and contribution

| Student ID | GitHub | Contribution |
|---|---|---|
| **69082** | [vistula-team-project-69082](https://github.com/vistula-team-project-69082) | Zehra Özer – complete presentation: research, slides, speaker notes, diagrams, examples, video recording and documentation |

> I prepared this presentation individually (one-person team).

## Links

- **GitHub repository:** https://github.com/vistula-team-project-69082/presentation-http-rest-json
- **YouTube recording (playlist, 5 parts, ~53 minutes in total):** https://www.youtube.com/playlist?list=PLF8ZBCExGNGE
- **PowerPoint (editable, with full speaker notes):** [presentation.pptx](presentation.pptx) – https://github.com/vistula-team-project-69082/presentation-http-rest-json/blob/main/presentation.pptx
- **PDF (viewing copy):** [presentation.pdf](presentation.pdf)

## Description

This presentation explains how clients and servers communicate on the web. It starts with the client–server model and the anatomy of a URL, then explains HTTP in detail (requests, responses, methods, status codes, headers, HTTPS, statelessness). After that it introduces REST as an architectural style and shows how to design REST endpoints, and it explains JSON as the data format of REST APIs. The last part puts everything together with a full client/server flow (creating a customer), `fetch()` code, error handling on the server and in the client, testing tools and best practices.

The video uses AI-generated narration (allowed by the assignment). The narration matches the speaker notes in `presentation.pptx`.

Because YouTube limits unverified uploads to 15 minutes, the recording is published as **one unlisted playlist with five parts** (total ≈ 53 minutes):

| Part | Content | Slides | Length |
|---|---|---|---|
| 1 | Introduction, client and server, URLs | 1–9 | 9:34 |
| 2 | HTTP | 10–20 | 14:38 |
| 3 | REST | 21–28 | 10:43 |
| 4 | JSON | 29–33 | 5:46 |
| 5 | Putting it together, summary, references | 34–43 | 12:29 |

## Learning objectives

After watching the presentation, the viewer should be able to:

1. Explain how a client and a server exchange messages over HTTP.
2. Read a URL and an HTTP request/response line by line.
3. Choose the right HTTP method and status code.
4. Design simple REST endpoints for a resource.
5. Write and read correct JSON data.
6. Handle errors on the server and in the client.

## Outline

| # | Part | Slides |
|---|---|---|
| – | Introduction, learning objectives, agenda | 1–3 |
| 1 | Client and server: client–server model, what happens when you open a URL | 4–6 |
| 2 | URLs: anatomy of a URL, path vs query parameters, URL encoding | 7–9 |
| 3 | HTTP: versions, request and response structure, methods, safe/idempotent methods, status codes, headers, HTTPS, statelessness (cookies, tokens) | 10–20 |
| 4 | REST: definition, six constraints, resource URL design, CRUD ↔ HTTP ↔ SQL, example Customer API, filtering/sorting/pagination, REST vs GraphQL vs SOAP | 21–28 |
| 5 | JSON: data types, rules and common mistakes, JSON vs XML, JSON in JavaScript and Java | 29–33 |
| 6 | Putting it together: full request flow, `fetch()`, server and client error handling, testing tools, best practices | 34–40 |
| – | Summary, references, thank you | 41–43 |

## Examples used

The examples in the presentation come from my own course projects:

- **First Java CRUD – REST API** (Spring Boot customer API): https://github.com/vistula-team-project-69082/First-Java-CRUD-REST
- **Task Manager** (HTML/JavaScript + Supabase REST API): https://github.com/vistula-team-project-69082/vistula-task-manager

## References

- MDN Web Docs – HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP
- RFC 9110 – HTTP Semantics (IETF, 2022): https://www.rfc-editor.org/rfc/rfc9110
- RFC 8259 – The JSON Data Interchange Format: https://www.rfc-editor.org/rfc/rfc8259
- RFC 9457 – Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- R. T. Fielding, *Architectural Styles and the Design of Network-based Software Architectures*, PhD thesis, University of California, Irvine, 2000: https://ics.uci.edu/~fielding/pubs/dissertation/top.htm
- JSON.org – Introducing JSON: https://www.json.org
- Spring Guides – Building a RESTful Web Service: https://spring.io/guides/gs/rest-service
