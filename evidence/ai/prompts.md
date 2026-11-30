Used OrderService.placeOrder plus InMemoryInventory as the target because it contains 3 ordering defects (R9, R10, R11) and relies on interaction rules.

**Prompt:** Below is a behavioural specification and the Java source for part of a small ordering system.
Write JUnit 5 tests (with Mockito where appropriate) for OrderService.placeOrder and
InMemoryInventory. Treat the specification as authoritative: if the code and the specification
disagree, write the test according to the specification. Cover boundary values, error cases
and the interactions with PaymentGateway. Output complete, compilable Java test classes only.