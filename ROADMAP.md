# Roadmap

What Shinje will build, from the scope the [README](README.md) sets. Nothing is built yet. The items are the plan for the next year, in the order they depend on each other. Done means built, tested and merged. Until something is merged it stays on the list.

1. Foundations: choose the implementation language, and add its build, tests, lints, coverage floor, dependency audit and CodeQL analysis to CI, as [CONTRIBUTING.md](CONTRIBUTING.md) describes.
2. Threat model: what each input, such as a request, a signal or a policy, may control, and what Shinje guarantees. It comes before the code that decides access, and changes with it.
3. Requests: the model of a request Shinje judges, with its subject, action, resource and context.
4. Risk score: score each request's risk from signals about the subject, the resource and the context, such as the subject's recent activity, the resource's sensitivity, the time of day and the network the request comes from.
5. Policy: map a risk score to a decision: allow, deny, or require stronger proof, such as a second factor.
6. UEBA baselines: learn what normal activity looks like for each user and for each entity, such as a host, a service or an API client, from past activity: when an account signs in, from where, what it reads and how much.
7. UEBA score: score new activity by how far it departs from its baseline, and pass the score to the policy as one of its signals.
8. Release builds: once there is something to build, the release workflow builds it and signs it alongside the source archive, as [releases](docs/notes/releases.md) describes.

## Not planned

Shinje will not do this, this year or later:

- Let UEBA decide access. UEBA detects and reports; its score is one signal the policy weighs.
