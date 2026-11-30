# QuickCart Software Testing Project — Team 12

Gjergj Kroqi (219387331), Ephratah Aguda (220803490)

This repository contains the QuickCart code under test and our test suite. Production code was not changed.

## Technology
- Java (**JDK 21 required**; JaCoCo 0.8.12 does not support JDK 25)
- Maven
- JUnit 5
- Mockito
- jqwik (property-based testing)
- JaCoCo (coverage)
- PIT (mutation testing)

## Running the tests
Run all commands from the `student/` folder. On Windows PowerShell, put quotes around each `-D...` option (e.g. `"-Dgroups=defect"`).

| Command | What it does | Expected result |
| --- | --- | --- |
| `mvn clean test -Dmaven.test.failure.ignore=true` | Full suite (JUnit, Mockito, jqwik) + JaCoCo report in `target/site/jacoco/` | 130 tests run, 24 fail on purpose (defect evidence) |
| `mvn test -Dtest=PricingPropertyTest` | jqwik property tests only | 2 run, 0 fail (1,000 tries each) |
| `mvn test -Dgroups=defect` | Defect-exposing tests only | 24 fail (7 defects) |
| `mvn test-compile org.pitest:pitest-maven:mutationCoverage` | PIT mutation testing (defect tests excluded) → `target/pit-reports/` | 27/31 mutants killed |

Failing tests are intentional: each one encodes the spec, and the code disagrees. They are tagged `@Tag("defect")` so PIT can run on the passing suite.

## Results and evidence
- **Defects, risks and assumptions:** see [`RISKS.md`](RISKS.md)
- **Coverage report:** `../evidence/coverage/`
- **Mutation reports (before/after):** `../evidence/mutation/before/`, `../evidence/mutation/after/`
- **AI experiment:** `../evidence/ai/` (prompts, output, evaluation)

## Rules
- Treat PROJECT_SPECIFICATION.md as authoritative.
- Do not change production code merely to make a failing test pass.
- A behaviour-preserving refactor for testability is allowed only if clearly identified and justified.
- Add your own tests under `src/test/java`.
- Keep evidence needed for the final video/report in the repository.