# Generators
**Generators** are special configuration files, that contains information used when a new challenge is generated, such as **objectives**, **conditions**, **rewards**, etc.

They are located at the `/generators/` plugin sub-folder. You can create custom folders there to organize your generators.  
**Note:** While you can have multiple folders, **each** generator config file must be **unique**!

To create a new generator, simply do copy of the existing one, rename it and modify it's settings.

# Templates
**Templates** are configuration files, that contains information about the [Challenge Job Type](https://github.com/nulli0n/ExcellentChallenges-spigot/wiki/Challenge-Job-Types) and which generators should be used for a new challenge.

You may ask: **Why not just specify that in Generator configs?**. To reduce duplicated configuration. You can use the same generators in different templates, that will have different [Challenge Job Type](https://github.com/nulli0n/ExcellentChallenges-spigot/wiki/Challenge-Job-Types), but the same list of possible objectives _(Example: Item Cook <-> Item Consume challenges)_. Without a template, you would have to create two generator configs with a difference in only one setting.

They are located at the `/templates/` plugin-sub-folder. You can create custom folders there to organize your templates.
**Note:** While you can have multiple folders, **each** template config file must be **unique**!

To create a new template, simply do copy of the existing one, rename it and modify it's settings.

# Challenge Types
By default, there are 3 challenge types: `Daily`, `Weekly` and `Monthly`. You can see them in the `config.yml` under `Challenges.Types` section.

Each challenge type has:
* **Refresh Time**: Lifetime of the generated challenges. When it's expired, challenges are replaced with a fresh ones.
* **Levels Range**: This will have priority over the generator levels setting. So you can split your challenges difficulty over all challenge types without creating duplicated generator configs for each level range.
* **Amount Per Rank**: Amount of challenges to be generated depends on the player rank (permission group).
* **List of Templates**: A list of challenge templates (see above) that will be used by that challenge type to generate new challenges. And this list may even be different per player rank!

To create a new challenge type, simply do copy existing one and modify it's settings.

# So, How Does It Work?
* `Step #1`: Picks amount of challenges to be generated for the challenge type depends on player rank.
* `Step #2`: Iterates over all templates of that challenge type and grabs all generator configs from each.
* `Step #3`: Randomly selects one of the templates.
* `Step #4`: Randomly selects a generator from that template.
* `Step #5`: If generators set to be unqiue and that one was already used, returns to `Step #3`.
* `Step #6`: Creates a new challenge from the selected generator config.
* `Step #7`: Returns to `Step #2` if amount of generated challenges is less than picked amount.