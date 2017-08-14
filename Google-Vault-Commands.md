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
### Syntax
See [Updating Matters](#updating-matters) and [Google's help article](https://support.google.com/vault/answer/2462419). Matters must be closed before they can be deleted.

### Example
This example closes a matter and then deletes it. Note that you may prefer to just keep matters closed rather than deleting them.
```
gam update matter "My Sandwich" action close
gam update matter "My Sandwich" action delete
```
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
gam create vaulthold <matter nameOrId> [name <name>] [corpus mail|drive|groups] [query <query>] [accounts <emails>] [orgunit <orgunit>] [starttime YYYY-MM-DD] [endtime YYYY-MM-DD]
```
Creates a [Vault Hold](https://support.google.com/vault/answer/2473591). The required argument matter specifies the name or ID (prefixed with "uid:") of the matter with which the hold will be associated. The argument name specifies a name for the Vault Hold. The required argument corpus specifies the corpus of data for which the hold will apply and can be one of mail, drive or groups. The optional argument query specifies a query that will determine which data is held. If corpus type is drive, the only valid query is the string '{"includeTeamDriveFiles": true}'. If corpus type is gmail or groups, query should be a [valid search string](https://support.google.com/vault/answer/2474474). The optional arguments accounts and orgunit are mutually exclusive (you can't create a hold that covers both specific accounts and an orgunit). Accounts should be separated by commas. The optional arguments starttime and endtime specify the start/end date of the held data.

### Example
This example creates a hold of all Student Drive data
```
gam create vaulthold matter "My Sandwich" name "Hold All Student Drive Files" corpus drive query '{"includeTeamDriveFiles": true}' orgunit "/Students"
```
----

## Updating Holds
### Syntax
```
gam update hold <HoldNameOrId> <matter <MatterNameOrId>> [query <query>] [orgunit <orgunit>] [addaccounts <emails>] [removeaccounts <emails>] [starttime YYYY-MM-DD] [endtime YYYY-MM-DD]
```
Updates the specified Hold. The required argument matter specifies the matter which the hold is associated with. The optional argument query updates the query terms of the hold. The optional arguments orgunit, addaccounts and removeaccounts specify updates to the hold's orgunit or accounts. Once a matter is created, it cannot be changed from orgunit to accounts but you can change the orgunit or accounts being held. The optional arguments starttime and endtime specify new dates for the hold.

### Example
This example updates the hold for all student drive data to only cover drive data between the given dates.
```
gam update vaulthold "Hold All Student Drive Files" matter "My Sandwich" starttime 2017-01-01 endtime 2017-08-13
```
----

## Deleting Holds
### Syntax
```
gam delete vaulthold <HoldNameOrId> matter <MatterNameOrId>
```
Deletes the given hold. The required argument matter specifies the matter which the hold is associated with.

### Example
This example deletes the hold on student drive data
```
gam delete vaulthold "Hold All Student Drive Files" matter "My Sandwich"
```
----

## Getting Info About A Hold
### Syntax
```
gam info vaulthold <HoldNameOrId> matter <MatterNameOrId>
```
Prints information about a given hold. The required argument matter specifies the matter which the hold is associated with.

### Example
This example displays information about a hold
```
gam.py info hold uid:3w261t744tsa0u matter uid:fd2860ad-4790-4d6f-9d15-a7cbea11dfaf

 updateTime: 2017-06-28T19:02:37.665Z
 name: Broken Arrow
 accounts: 
   holdTime: 2017-06-28T19:02:39.051Z
   email: me@u.jaylee.us
   accountId: 101937355872607653089
 query: 
  mailQuery: 
   endTime: 2014-05-12T00:00:00Z
   terms: subject:BrokenArrow
   startTime: 2012-08-01T00:00:00Z
 corpus: MAIL
 holdId: 3w261t744tsa0u
```
----

## Printing Holds
### Syntax
```
gam print vaultholds [matters <matters>] [todrive]
```
Outputs CSV information about holds. By default, GAM will retrieve the holds for all open matters. The optional argument matters specifies a comma seperated list of matters for which holds should be retrieved. The optional argument todrive creates a Google Spreadsheet of the data rather than CSV output.

### Example
This example creates a spreadsheet of all hold data
```
gam print vaultholds todrive
```