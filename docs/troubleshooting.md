# Diagnosing a ContractHarbor run

Run just the contract class from the repository root:

```sh
mvn --batch-mode -Dtest=TaskContractTest test
```

Inspect `target/surefire-reports` and distinguish these failure types:

| Failure | Inspect first |
|---|---|
| Compilation or dependency resolution | JDK 17, Maven installation, and the first Maven error. |
| Socket startup before assertions | Local loopback restrictions; the README includes the Windows JDK workaround. |
| Status or body mismatch | The failing operation and expected business behavior in TaskContractTest. |
| JSON Schema mismatch | Required fields, value types, and the schema's rejection of extra properties. |

Every test creates and closes its own DemoApi. A failing case should be reproducible
on its own; do not depend on an ID or token produced by a previous test.
The bundled authentication checks are teaching examples, not a complete
authorization/security assessment of a real service.

When changing a response contract, update the schema and relevant behavioral
assertions together. Record the command, commit SHA, expected response and actual
mismatch; do not paste real tokens or unredacted request logs.
