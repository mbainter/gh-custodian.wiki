# Enterprise Management

If you have an enterprise with multiple organizations where you want to ensure certain things in common this does not solve your problem. While there is support for some rulesets at the enterprise level it is limited, meaning that you will often have core compliance and safety rules in every organization. If you need to amend them you would have to touch the admin repo in every org.

An example here would be a basic ruleset that, for example, ensures the default branch cannot be deleted, and constrains who is allowed to do things like transfer or delete repositories. These will likely involve referencing groups or roles that will require creating them ruleset at the organization level.

A growing issue is AI policy. A lot of policy here is going to vary based on the member organization. Enterprise policy supports this, allowing you to delegate those decisions to the org level, but in my companies the person who is managing the enterprise also manages all of the organizations. With only one or two that's fine - but as it grows you have to individually configure those. There is no support for this in safe-settings, and even if there was it would still be per-org.

Safe-settings has little-to-no support for managing the enterprise itself, let alone when you consider that for many GitHub admins they are managing a boundary that extends into the organization layer. 

# policy enforcement

There are two conflicting needs - one is policy enforcement, and the other is flexibility. safe-settings gives higher priority in configuration to suborgs and then to individual repository configuration. This is a good approach that allows for sensible defaults that can be overridden for specific needs.

Unfortunately, there are times where overriding should not be allowed, or at a minimum should require approval. In theory you could do this by using a tool like cue in the pull-request to ensure those settings are not changed -- but if you're governing by policy that should be functionality provided by the tool itself.

Further, governing by policy should support *rules* not just configuration. You can somewhat get here for something like requiring pull-requests and an approving review with an organizational ruleset for those core requirements which a repository can then layer more rules on top of. However, you only get a limited number of rulesets, and being able to instead have a policy that requires targeted repositories to have these minimum standards in their resulting configuration would be valuable.

For other settings that is the only way you can do it. For example, in most organizations the checks are going to vary between repositories to at least some degree. To enable requiring checks to pass you have to specify the required checks, and you cannot do that at the org level. 

So there should be a means to specify by policy that targeted repositories have to require passing checks, and either a minimum number of checks, or some pattern. For example, if your target repositories all have either checkov, brakeman, or codeql checks, that you would be able to require at least one of those to be required, plus one more (for passing tests) to be chosen by either a "suborg" or the repository owner / owning team.

# variance within an organization

If the organization is either small or monolithic I imagine you can get a lot out of this tool. You can set your defaults and you can still have some flexibility at the level of teams or repositories. However, it falls down in organizations that have more variant practices, and the way configuration files are managed means you have limited ability to allow self-management.

Picture, for example, an organization with multiple engineering teams working on largely isolated projects. Maybe one builds mobile apps, another desktop apps, and then a few that build SaaS apps. Maybe those teams have differing views on linear history, or the use of merge vs squash. Some teams enforce conventional commits, or branch naming.

Within safe-settings you can have suborgs that can have common settings, but it is all in one file. If as an administrator of the organization you want to allow somewhat broad access to manage default repository settings for the suborg (or at least some subset of them) but not teams or rulesets, you cannot really do that with this.

Further, the definition of what is part of a suborg is defined *in the suborg settings*. There is nothing that prevents someone with access from altering this unless you implement a separate policy tool like cue to validate the settings.

# Custodian approach

I think safe-settings is more designed for something like an open-source project or small org with a largely democratized structure. That fills an important need, but falls short for enterprise organizations. The lack of resources that can focus on managing something like GitHub Enterprise or even large Teams orgs often leads to either a lax security and compliance posture or one that is rigid, creating unnecessary friction for engineering teams.

I believe organizations would be served well by having a tool that supports a team defining configuration top-down in broad strokes that have to be consistent, and then defining rules that govern the *outcomes* that must be reflected in teams and repositories across the organization.

In this way, sub-orgs, teams and individual repositories can have a degree of freedom to evolve their practice and use within the boundaries of organizational policy. This should reduce toil for teams managing the organization, reduce friction for engineering teams, and potentially reduce conflict between the two.