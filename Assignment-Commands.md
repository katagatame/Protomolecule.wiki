# User Commands
### List Roles
This command will display all of the roles that are available to be assigned.

> **Usage** `.list`

### Get Role
This command will assign a specific role to yourself.

> **Usage** `.gr <Role Name>`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive.  Rasputin will then find your specific role._

### Destroy Role
This command will remove a specific role to yourself.

> **Usage** `.dr <Role Name>`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive. Rasputin will then find your specific role._

# Admin Commands
### List Roles
This command will display all of the roles that are available to be for you to allow/disallow and their current status.

> **Usage** `.list`

### Allow Role
This command will allow a specific role to be self-assignable, via the [Get Role]() command.

> **Usage** `.allow <Role Name>`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive._

### Disallow Role
This command will disallow a specific role to be self-assignable.

> **Usage** `.disallow <Role Name>`

_*If Rasputin tells you to be more specific, type the role as if it were case-sensitive._

### Sync Roles
This command will remove any roles from `guild-storage` that are not current server roles.

> **Usage** `.sync`