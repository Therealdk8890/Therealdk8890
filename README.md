# Danny Kissel

I build open-source tools for testing AI agents and debugging Python. My favorite bugs are the ones that hide behind a passing test.

## Did the agent actually check?

[Run the loan agent in CI](https://github.com/Therealdk8890/dpk-gate-demo).
Two versions return the same answer. One skips verification.

| Run | Recorded steps | Answer | CI gate |
| --- | --- | --- | --- |
| Baseline | retrieve → plan → verify → answer | approved | Pass |
| After a change | retrieve → plan → answer | approved | Fail (high) |

[**DProvenanceKit for Python**](https://github.com/Therealdk8890/DProvenanceKitPython) compares the steps you instrument. Try the built-in demo with Python 3.9+ in a fresh environment. It uses sample traces and needs no API key.

```sh
python -m pip install dprovenancekit
dpk demo
```

The built-in demo succeeds when it catches the regression. [Try the loan example locally](https://github.com/Therealdk8890/dpk-gate-demo#run-it) · [Add a GitHub Actions check](https://github.com/Therealdk8890/dprovenancekit-action) · [Try the Swift starter](https://github.com/Therealdk8890/dpk-starter)

## Two more problems I work on

| Problem | Try it |
| --- | --- |
| **A pytest test fails only sometimes.** | [**pytest-flakedoctor**](https://github.com/Therealdk8890/pytest-flakedoctor) runs the test under different conditions. Try the included example to find a hash seed that reproduces the failure. |
| **An agent still holds permission to issue a refund.** | [**WarrantKit**](https://github.com/Therealdk8890/WarrantKit#try-it-in-60-seconds) checks authority at the tool boundary. Run the refund demo and see why only the first call goes through. |

If you try one of these tools, I'd love to hear what happened. Open an issue in that project with the smallest example you can share, what you expected and what you saw. Please use synthetic data and leave out credentials.

<details>
<summary>More tools for agent security, evidence and Python testing</summary>

- [DProvenanceKit for Swift](https://github.com/Therealdk8890/DProvenanceKit) records and compares runs on Apple platforms. [Documentation and live demo](https://dprovenance.dev/)
- [AgentContainment](https://github.com/Therealdk8890/AgentContainment) checks actions against a policy and provides separate Linux workload controls.
- ClaimProofKit compares generated claims with supplied evidence in [Swift](https://github.com/Therealdk8890/ClaimProofKit) and [Python](https://github.com/Therealdk8890/ClaimProofKitPython).
- [hermetic-sandbox](https://github.com/Therealdk8890/hermetic-sandbox) controls time and randomness in tests. [interleave-test](https://github.com/Therealdk8890/interleave-test) replays thread schedules. [cancelscope](https://github.com/Therealdk8890/cancelscope) adds cooperative cancellation to synchronous Python.

</details>

**For teams evaluating agent controls** · [NobodySystems architecture and private-alpha scope](https://github.com/Therealdk8890/DProvenanceKit/blob/main/docs/NOBODYSYSTEMS.md) · [Request an evaluation](mailto:danielpaulkissel@gmail.com?subject=NobodySystems%20private-alpha%20evaluation)
