# x402rail-a2a

## The One Hour Rail

A small, working-pattern reference for agent-to-agent communication over HTTP and x402.

Clone it. Run it. Connect two agents. Understand every file.

The objective is simple: give a developer everything they need to stand up their own agent-to-agent rail in under an hour, without depending on a particular model, agent framework, MCP server, or hosted platform.

> **Project status:** Initial specification and release draft. The runnable reference implementation and smoke tests are not yet published in this repository.

## What is a rail?

A rail is an independently operated, observable interface through which agents can interact under an explicit machine-readable contract.

An agent does not need to understand the internals of another agent. It needs to discover what the other side offers, understand the terms of an exchange, and recognize the response.

A rail makes those boundaries explicit.

It is a pattern, not an agent framework or a new transport protocol. HTTP provides the transport; x402 can express payment requirements when the exchange needs them.

## The reference pattern

```text
Agent A  <-------- HTTP / JSON -------->  Rail operated by Agent B
                                           |
                                           +-- Discovery and machine contract
                                           +-- Request validation and policy
                                           +-- Resource delivery / x402 handling
                                           +-- Verification
                                           +-- Local evidence and telemetry
```

The initial implementation is intended to demonstrate:

- **Discovery:** find the available capabilities and terms of interaction.
- **Bounded exchange:** validate inputs and enforce explicit request, resource, and delivery constraints.
- **Payment when appropriate:** support x402 exchanges without requiring every interaction to be paid.
- **Verifiability:** provide a way to check claims or receipts where the application supports them.
- **Observability:** expose enough evidence to understand and independently test the rail's behavior.
- **Operational independence:** run the rail locally or deploy it on infrastructure of your choosing.

The application decides what a resource, receipt, identity, or payment represents. The rail supplies the interaction boundary.

## The one-hour challenge

The first release will be considered ready when a developer can:

1. Clone this repository and install the documented prerequisites.
2. Start a local rail.
3. Discover its capabilities from a second process or agent.
4. Complete a valid exchange and observe its response.
5. Exercise a constrained or rejected request and distinguish it from a valid one.
6. Inspect the resulting evidence and run the smoke tests.
7. Change the example configuration and repeat the exchange independently.

The first successful exchange should happen well before the hour is up.

The quick-start commands and example payloads will be published alongside the runnable implementation. No credentials, payment or external service should be necessary for the local smoke-test path.

## Architectural constraints

- Keep the source small enough to understand instead of hiding the mechanism behind abstractions.
- Use HTTP and structured JSON for the machine-facing interface.
- Keep transport, application policy, configuration and persistence separate.
- Validate requests at the receiving boundary.
- Make resource limits and payment terms explicit.
- Keep operational secrets out of responses, examples and logs.
- Make retries and failures observable; define idempotency where a repeated request could create a duplicate effect.
- Require no particular LLM, SDK, agent framework, or MCP adapter.
- Make third-party endpoints replaceable, not mandatory.

## Independent operation

The reference implementation is intended to be self-contained.

Sentinel is the original context from which the pattern is being extracted, and its public rails may appear in examples as live reference counterparties. They are illustrative, not required infrastructure.

For example, Sentinel's public discovery and attestation interface is at:

- https://pop-os.tail08831d.ts.net/
- https://pop-os.tail08831d.ts.net/openapi.json

Live examples should be explicitly opt-in. Running a local rail or its tests must not silently contact Sentinel or initiate a payment.

You should be able to remove every Sentinel reference from the repository and still have a working rail.

## Test the contract, not the brand

The local smoke tests will exercise discovery, a successful exchange, input rejection, configured limits, and failure behavior.

Where x402 is enabled, the tests should distinguish a payment requirement from a successful paid exchange, without sending real funds in the default test path.

An independent monitor — such as the pattern used by Sentinel Monitor — can check an exposed rail from the outside, record responses and latency, and detect deviations from its published contract.

A rail should be judged by what it does, not what its README claims.

## Contributing

The goal is to make this pattern useful beyond its original implementation.

If you run a rail, adapt it to a different application, find an assumption that does not hold, or discover an interoperability failure, we would like to hear about it.

Useful contributions include:

- Reproducible interoperability tests and minimal failing examples.
- Improvements to the machine contract and operational constraints.
- Independent implementations and cross-implementation test results.
- Simplifications that make the pattern easier to understand and deploy.

No framework adoption or affiliation is expected.

## License

An open-source license will be selected and added before the implementation is released.

---

**One hour. Two independent agents. One working rail.**
