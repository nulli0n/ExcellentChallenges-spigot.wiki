# 🧰 Generators
Generators are the main configuration files used for challenge generation.

Each generator must use certain [Challenge Type](https://github.com/nulli0n/ExcellentChallenges-spigot/wiki/Challenge-Action-Types) to determine which objectives it can (should) generate.

They have only 3 sections inside: **Objectives**, **Conditions** and **Rewards**.

All sections are pretty similar. Each section can have multiple lists of "items" depends on challenge difficulty. "Items" are just plain text identifiers of objectives, rewards and conditions. 

Each list also has a "weight" and "amount" settings. Weight determines the chance for this list to be selected, and amount determines amount of items to be selected on generation with possible difficulty modifier. So, for "easy" challenges it can be 0 conditions, while for "hard" ones 1 or 2, etc.

You can create custom folders to organize your generators, but all generators must have **unique names** even if they are in different folders!

# 🪜 Difficulties
Difficulties are very useful tool to dynamically scale the challenges: increase amount of objectives, conditions and rewards.

First of all, they have a level range for challenges. Levels does nothing itself, but they're also pretty useful for scaling.

Each difficulty has a list of modifiers (feel free to create your own) with unique `ID` and 2 values: `Base` and `Per_Level`. These modifiers can be used to adjust amount of objectives, conditions and rewards in each challenge generator. 

Final modifier value created with formula: `<base> + <per_level> * <level>`, Where `<level>` is challenge level generated from level range.

In generator config, you can specify which modifier should be used, and the action for the value of that modifier. For example, by default there is `objective_amount` modifier set for `Objectives -> Amount` generator section with the `ADD` action. Then, when generator selects amount of objectives, it will add **Final Modifier Value** to that value.

Feel free to create your own difficulties!

# 📚 Categories
Challenge categories are useful when you want to split challenges with different generators, difficulties, or even player ranks!

Each category has:
* **Refresh Time**: Lifetime of generated challenges. When it's expired, all challenges are replaced with a fresh ones.
* **Difficulty List**: List with difficulties applicable to this category with chances to be picked in generation.
* **Amount Per Rank**: Amount of challenges to be generated depends on player rank (permission group).
* **Excluded Generators**: A list of generators to be excluded from generation for this category.
* **Completion Rewards**: A list of rewards given when all challenges in this category completed.

By default, there are 3 categories: `Daily`, `Weekly` and `Monthly`. Feel free to create your own!

# ⛓ Generation Process
Here are the steps of challenge generation for each category:
* `Step #1`: Picks amount of challenges to be generated depends on player rank.
* `Step #2`: Picks challenge difficulty depends on their chances.
* `Step #3`: Get all possible challenge generators and remove ones that are excluded by category settings.
* `Step #4`: Randomly selects a generator.
* `Step #5`: Creates a new challenge.