- [Vault Matters](#vault-matters)
  - [Creating Matters](#creating-matters)
  - [Updating Matters](#updating-matters)
  - [Getting Info About A Matter](#getting-info-about-a-matter)
  - [Deleting Matters](#deleting-matters)
  - [Printing Matters](#printing-matters)
- [Vault Holds](#vault-holds)
  - [Creating Holds](#creating-holds)
  - [Updating Holds](#updating-holds)
  - [Deleting Holds](#deleting-holds)
  - [Getting Info About A Hold](#getting-info-about-a-hold)
  - [Printing Holds](#printing-holds)

# Vault Matters
## Creating Matters
### Syntax
```
gam create vaultmatter [name <name>] [description <description>] [collaborators <emails>]
```
Creates a [Google Vault Matter](https://support.google.com/vault/answer/2462419). The optional argument name specifies a name for the matter, if no name is specified the matter will be named "New Matter - YYYY-MM-DD hh:mm:ss". The optional argument description specifies additional details about the matter. The optional argument collaborators allows other users to manage the matter. Collaborator email addresses should be separated by commas.

### Example
This example creates a new matter regarding rgeller's sandwich
```
gam create vaultmatter name "My Sandwich" description "Concerning the 9/3/17 investigation of rgeller's sandwich"
```

## Updating Matters
### Syntax
```
gam update vaultmatter <nameOrId> [name <name>] [description <description>] [addcollaborators <emails>] [removecollaborators <emails>] [action close|reopen|delete|undelete]
```
Updates the given matter. nameOrId should be the matter's name or unique ID prefixed with "uid:". The optional arguments name and description specify a new name and/or description for the matter. The optional arguments addcollaborators and removecollaborators specify comma separated lists of users to add/remove from the matter management. The optional argument action specifies an action to take on the matter (close, reopen, delete, undelete).



