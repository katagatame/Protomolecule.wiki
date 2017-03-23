# User Commands
## List Roles
This command will display all of the roles that are available to be assigned.

**Usage**
> `.l`
>
> `.list`

## Get Role
This command will assign a specific role to yourself.

**Usage**
> `.gr <Role Name>`
>
> `.gr <Role Name>, <Role Name>, ...`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive.  Rasputin will then find your specific role._

## Destroy Role
This command will remove a specific role to yourself.

**Usage**
> `.dr <Role Name>`
>
> `.dr <Role Name>, <Role Name>, ...`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive. Rasputin will then find your specific role._

# Admin Commands
## List Roles
This command will display all of the roles that are available to be for you to allow/disallow and their current status.

**Usage**
> `.l`
>
> `.list`

## Allow Role
This command will allow a specific role to be self-assignable, via the [Get Role](https://github.com/katagatame/Protomolecule/wiki/Assignment#get-role) command.

**Usage**
> `.a <Role Name>`
>
> `.a <Role Name>, <Role Name>, ...`
>
> `.allow <Role Name>`
>
> `.allow <Role Name>, <Role Name>, ...`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive._

## Disallow Role
This command will disallow a specific role to be self-assignable.

**Usage**
> `.d <Role Name>`
>
> `.d <Role Name>, <Role Name>, ...`
>
> `.disallow <Role Name>`
>
> `.disallow <Role Name>, <Role Name>, ...`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive._

## Sync Roles
This command will remove any roles from `guild-storage` that are not current server roles.

**Usage**
> `.sync`