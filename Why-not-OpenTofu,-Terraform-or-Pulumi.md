As noted in the README, these tools are focused on enforcing a specific configuration rather than policy-based governance, and GitHub's model for their API and the way resources are interrelated has made it a challenge to manage this way in my experience. If you want to manage it with OpenTofu *and* something else particularly, but also in situations where your configurations can vary a lot.

OpenTofu is best when you can have sane defaults and then apply some overrides. The more edge cases you have, the
more complex (and sprawling) your code becomes. The nature of how OpenTofu builds the plan also frequently runs into
headaches for GitHub configurations because of nested and circular dependencies that are a challenge to hint
effectively when building abstractions. you 

Further, as the api (and thus the providers) have gone through version changes GitHub has not been great at ensuring comparable functionality between versions, and often the functionality is split between the GraphQL API and REST API. It has not been uncommon to need to work with multiple versions of the API to accomplish a given task. This presents a significant hurdle for anyone using these tools to represent complex configurations over time.

There are situations where you want to allow the team managing a repository to have a degree of control over the rules and configuration but still ensure that certain requirements are always present. This mix requires a policy validation approach to avoid configuration drift nightmares.
