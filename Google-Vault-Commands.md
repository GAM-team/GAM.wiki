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
----

## Updating Matters
### Syntax
```
gam update vaultmatter <nameOrId> [name <name>] [description <description>] [addcollaborators <emails>] [removecollaborators <emails>] [action close|reopen|delete|undelete]
```
Updates the given matter. nameOrId should be the matter's name or unique ID prefixed with "uid:". The optional arguments name and description specify a new name and/or description for the matter. The optional arguments addcollaborators and removecollaborators specify comma separated lists of users to add/remove from the matter management. The optional argument action specifies an action to take on the matter (close, reopen, delete, undelete).

### Example
This example updates the sandwich matter.
```
gam update vaultmatter "My Sandwich" addcollaborators "cbing@acme.com,joeyt@acme.com"
```
----

## Getting Info About a Matter
### Syntax
```
gam info vaultmatter <nameOrId>
```
Retrieves information about the vaultmatter specified by nameOrId. If the matter unique ID is specified it should be prefixed by "uid:".

### Example
This example shows details about the "My Sandwich" matter.
```
gam info matter "My Sandwich"
matterId: 3ce96012-4598-4bc6-96c5-603a47420965
 matterPermissions: 
   role: OWNER
   email: rgeller@acme.com
   accountId: 101937355872607653089
 state: OPEN
 name: My Sandwich
 description: Concerning the 9/3/17 investigation of rgeller's sandwich
```
----

## Deleting Matters
See [Updating Matters](#updating-matters) and [Google's help article](https://support.google.com/vault/answer/2462419). Matters must be closed before they can be deleted.

----

## Printing Matters
### Syntax
```
gam print vaultmatters [todrive] [basic]
```
Outputs a CSV list of Vault Matters. The optional argument todrive specifies that a Google Spreadsheet should be created instead of outputting the CSV data. The optional argument basic specifies that less details (like collaborators) should be included in the output.

### Example
This example creates a Google Spreadsheet with basic information about all matters
```
gam print vaultmatters todrive basic
```
----

# Vault Holds
## Creating Holds
### Syntax
```
gam create vaulthold <matter nameOrId> [name <nane>] [corpus mail|drive|groups] [query <query>] [accounts <emails>] [orgunit <orgunit>] [starttime YYYY-MM-DD] [endtime YYYY-MM-DD]
```
Creates a [Vault Hold](https://support.google.com/vault/answer/2473591). The required argument matter specifies the name or ID (prefixed with "uid:") of the matter with which the hold will be associated. The argument name specifies a name for the Vault Hold. The required argument corpus specifies the corpus of data for which the hold will apply and can be one of mail, drive or groups. The optional argument query specifies a query that will determine which data to hold. 