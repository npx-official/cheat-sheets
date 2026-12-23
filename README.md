# Programming & Web Security Cheat Sheets

A unified collection of self-contained, example-driven reference sheets for programming languages, everyday symbols, and web security vulnerabilities.

- **Programming** — 15 in-depth sheets covering syntax, types, memory, standard library, tooling, testing, security, pitfalls, and command appendices.
- **Web Security** — 20 standalone quick references covering payloads, testing methodology, exploitation primitives, mitigation, and references.

[License: MIT](LICENSE)

---

## Contents

### Programming

#### Systems & Performance

| Sheet | Description |
|---|---|
| [**C**](programming/c.md) | types, pointers, memory, preprocessor, POSIX, tooling, debugging |
| [**C++**](programming/cpp.md) | RAII, move semantics, templates/concepts, STL, ranges, concurrency, CMake |
| [**Rust**](programming/rust.md) | ownership, lifetimes, traits, smart pointers, async, unsafe, Cargo |
| [**Go**](programming/go.md) | slices, interfaces, errors, goroutines, channels, testing, modules |
| [**Assembly x86-64**](programming/assembly-x86-64.md) | registers, instructions, SysV ABI, syscalls, ELF, analysis |

#### Web & Databases

| Sheet | Description |
|---|---|
| [**JavaScript**](programming/javascript.md) | ES2023+, prototypes, async/event loop, DOM, Node.js, tooling |
| [**TypeScript**](programming/typescript.md) | types, generics, utility types, narrowing, modules, tsconfig |
| [**PHP**](programming/php.md) | types, OOP, errors, PDO, security, Composer, PHP 8 features |
| [**SQL**](programming/sql.md) | joins, CTEs, window functions, transactions, DDL/DML, indexing, security |

#### Scripting & Automation

| Sheet | Description |
|---|---|
| [**Python**](programming/python.md) | data model, typing, generators, decorators, dataclasses, asyncio, packaging |
| [**Ruby**](programming/ruby.md) | blocks, classes, modules, exceptions, gems, standard library |
| [**Bash**](programming/bash.md) | variables, arrays, quoting, conditionals, pipes, getopts, traps, scripting patterns |

#### Enterprise

| Sheet | Description |
|---|---|
| [**Java**](programming/java.md) | collections, streams, records, exceptions, concurrency, Maven/Gradle |
| [**C#**](programming/csharp.md) | properties, LINQ, async/await, collections, JSON, NuGet, .NET CLI |

#### Reference

| Sheet | Description |
|---|---|
| [**Symbols**](programming/symbols.md) | operators, precedence, pointers, printf/f-strings, escapes, regex, math |

**What each programming sheet covers:** overview and toolchain, program structure, types and scope, operators, strings and regex, collections, control flow, functions and closures, modules and project layout, OOP, generics/templates, error handling, memory model, files and serialization, concurrency/async, networking, date/time/math/hashing/env vars, standard library tour, testing and benchmarks, build systems, debugging/profiling, performance, security, idioms, common pitfalls, version timeline, command appendix, and official resources.

Target versions: C17, C++20, Python 3.12+, JavaScript ES2023+, TypeScript 5, Rust 2021/2024, Go 1.22+, Java 17/21, C# 12, PHP 8.2+, Ruby 3.2+, Bash 5+.

---

### Web Security

> Use these references only on systems you are explicitly authorized to test. Real flags, API keys, and credentials are intentionally not stored in this repository; examples use placeholders such as `<TARGET>`, `<USER>`, and `<TOKEN>`.

#### Core Vulnerabilities

| Cheat Sheet | Focus |
|---|---|
| [**IDOR**](web-security/IDOR.md) | Object-level authorization, predictable IDs, ownership checks |
| [**XSS**](web-security/XSS.md) | Reflected, stored and DOM XSS; contexts, bypasses, CSP |
| [**SQL Injection**](web-security/sql-injection.md) | Union, error, boolean and time-based SQLi across DBMSes |
| [**Authentication Bypass**](web-security/Auth-Bypass.md) | Login logic, token handling, verification flaws, default creds |
| [**File Upload**](web-security/File-Upload.md) | Extension/content-type checks, polyglots, path traversal, webshells |

#### Common & Critical

| Cheat Sheet | Focus |
|---|---|
| [**SSRF**](web-security/SSRF.md) | URL schemes, internal services, cloud metadata, blind OOB |
| [**OS Command Injection**](web-security/OS-CMD-Injection.md) | Separators, time-based detection, encoding and filter bypasses |
| [**NoSQL Injection**](web-security/NoSQLi.md) | MongoDB operators, auth bypass, blind extraction |
| [**JWT**](web-security/JWT.md) | `alg:none`, algorithm confusion, key IDs, JWK injection |
| [**Business Logic**](web-security/Business-Logic.md) | Price manipulation, workflows, races, coupon/reuse abuse |

#### Advanced & API

| Cheat Sheet | Focus |
|---|---|
| [**GraphQL**](web-security/GraphQL.md) | Introspection, aliases/batching, auth flaws, injections |
| [**Prototype Pollution**](web-security/Prototype-Pollution.md) | `__proto__`, `constructor.prototype`, gadgets and sinks |
| [**Request Smuggling**](web-security/Request-Smuggling.md) | CL.TE / TE.CL / TE.TE desync and front/back-end differences |
| [**Cache Poisoning**](web-security/Cache-Poisoning.md) | Unkeyed inputs, cache keys, web cache deception |
| [**CORS**](web-security/CORS.md) | Origin reflection, credentials, null origin, preflight flaws |

#### Additional

| Cheat Sheet | Focus |
|---|---|
| [**Clickjacking**](web-security/Clickjacking.md) | Framing, UI redress, XFO/CSP frame ancestors |
| [**XXE**](web-security/XXE.md) | XML entities, local file read, SSRF, blind OOB, DoS |
| [**CSRF**](web-security/CSRF.md) | Token validation, SameSite, state-changing requests |
| [**WebSockets**](web-security/WebSockets.md) | Handshake auth, message injection, CSWSH, rate limits |
| [**Host Header**](web-security/Host-Header.md) | Virtual hosts, reset poisoning, proxy header trust, cache keys |

#### Tools & Resources

| Tool | Description |
|---|---|
| **Burp Suite** | Primary proxy for web application testing |
| **FFUF** | For guessing files and directories |
| **Param Miner** | For discovering hidden parameters |
| **PortSwigger Labs** | Free hands-on training |
| **OWASP Top 10** | List of the most critical vulnerabilities |

---

## Repository Layout

```text
cheat-sheets/
├── README.md          # This general index
├── LICENSE            # MIT License
├── .gitignore
├── programming/       # 15 English programming cheat sheets
└── web-security/      # 20 English web security cheat sheets
```

## License

Released under the [MIT License](LICENSE).
