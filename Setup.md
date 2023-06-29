# Installation
PermissionNodes uses Northwood's built in [plugin api](https://github.com/northwood-studios/NwPluginAPI). This means it does not require a third party plugin loader, such as [Exiled](https://github.com/Exiled-Team/EXILED).

PermissionNodes' latest release can be downloaded from [here](https://github.com/steven4547466/PermissionNodes/releases/latest) as "PermissionNodes.zip". This zip file will contain two files:
- `PermissionNodes.dll`
- `0Harmony.dll`

PermissionNodes requires Harmony in order to patch a few methods. To install these:
1) Navigate to your server's PluginAPI/plugins folder
2) Choose where to install it (whether on a specific server, or globally)
3) Drop `0PermissionNodes.dll` into the folder directly (for example, if you install it globally, `PluginAPI/plugins/global/0PermissionNodes.dll` should be the path)
4) Drop `0Harmony.dll` into the `dependencies` subfolder
5) Start your server once to load the default config
6) Cheer

# Adding users to roles
NOTE: A user can only have one role, adding the same user twice may break things.

1) In the plugins folder from the installation instructions, navigate to the subfolder called `PermissionNodes`
2) Open `config.yml`
3) Add a new user under `members` by mapping their id to a role name.
    1) For example, if your id is `1671792451623587@steam`, and you want to add it to the `owner` role, it would look like this:
```yml
# Your member's ids mapped to their role.
members:
  1671792451623587@steam: owner
```

# Creating roles
PermissionNodes comes with two roles by default: `default` and `owner`. 

**IMPORTANT NOTE: DO NOT EDIT THE DEFAULT ROLE'S NAME** if you do, stuff can break. You can edit everything else about it, just not its name.

In the same file you add users in, there is a list of roles, which by default looks like this:
```yml
# Your list of roles. See wiki for more info.
roles:
-
# The unique name of the role.
  name: default
  # Whether or not the role has RA panel access
  ra_access: false
  # Whether or not to display a badge on this role.
  has_badge: false
  # The display name of the role for the badge.
  display_name: Default
  # The color of the badge.
  color: Pink
  # A list of unique role names to inherit the permission nodes of. This will not inherit anything else.
  inheritances: []
  # A list of permission nodes for this role.
  permission_nodes: []
-
# The unique name of the role.
  name: owner
  # Whether or not the role has RA panel access
  ra_access: true
  # Whether or not to display a badge on this role.
  has_badge: true
  # The display name of the role for the badge.
  display_name: Owner
  # The color of the badge.
  color: Red
  # A list of unique role names to inherit the permission nodes of. This will not inherit anything else.
  inheritances: []
  # A list of permission nodes for this role.
  permission_nodes:
  - '*'
```

Let's say that you wanted to add a role called "admin" and "moderator" that have RA access, and admin/moderator commands. You can do that like so:

1) Open the `config.yml` file for PermissionNodes
2) Copy the default role:
```yml
-
# The unique name of the role.
  name: default
  # Whether or not the role has RA panel access
  ra_access: false
  # Whether or not to display a badge on this role.
  has_badge: false
  # The display name of the role for the badge.
  display_name: Default
  # The color of the badge.
  color: Pink
  # A list of unique role names to inherit the permission nodes of. This will not inherit anything else.
  inheritances: []
  # A list of permission nodes for this role.
  permission_nodes: []
```
3) After the `default` role's `permission_nodes` list, paste the new role, make sure the starting `-` is at the start of the file and has no leading spaces or tabs
4) Add the moderator role
    1) Set the `name` to `moderator`
    2) Set `ra_access` to `true`
    3) Set `has_badge` to `true`
    4) Set `display_name` to `Moderator`
    5) Remove the `[]` after `permission_nodes:` and start a list by making a new line with the name number of leading spaces as `permission_nodes:` and add `- base.commands.moderation.*`
5) Add the admin role
    1) Set the `name` to `admin`
    2) Set `ra_access` to `true`
    3) Set `has_badge` to `true`
    4) Set `display_name` to `Admin`
    5) Remove the `[]` after `inheritances:` and start a list by making a new line with the name number of leading spaces as `inheritances:` and add `- moderator`. This will inherit the permissions from moderator.
    6) Remove the `[]` after `permission_nodes:` and start a list by making a new line with the name number of leading spaces as `permission_nodes:` and add `- base.commands.admin.*`

Your ending roles list should look like this if you have the defaults:
```yml
# Your list of roles. See wiki for more info.
roles:
-
# The unique name of the role.
  name: default
  # Whether or not the role has RA panel access
  ra_access: false
  # Whether or not to display a badge on this role.
  has_badge: false
  # The display name of the role for the badge.
  display_name: Default
  # The color of the badge.
  color: Pink
  # A list of unique role names to inherit the permission nodes of. This will not inherit anything else.
  inheritances: []
  # A list of permission nodes for this role.
  permission_nodes: []
-
# The unique name of the role.
  name: moderator
  # Whether or not the role has RA panel access
  ra_access: true
  # Whether or not to display a badge on this role.
  has_badge: true
  # The display name of the role for the badge.
  display_name: Moderator
  # The color of the badge.
  color: Pink
  # A list of unique role names to inherit the permission nodes of. This will not inherit anything else.
  inheritances: []
  # A list of permission nodes for this role.
  permission_nodes:
  - base.commands.moderation.*
-
# The unique name of the role.
  name: admin
  # Whether or not the role has RA panel access
  ra_access: true
  # Whether or not to display a badge on this role.
  has_badge: true
  # The display name of the role for the badge.
  display_name: Admin
  # The color of the badge.
  color: Aqua
  # A list of unique role names to inherit the permission nodes of. This will not inherit anything else.
  inheritances:
  - moderator
  # A list of permission nodes for this role.
  permission_nodes:
  - base.commands.admin.*
-
# The unique name of the role.
  name: owner
  # Whether or not the role has RA panel access
  ra_access: true
  # Whether or not to display a badge on this role.
  has_badge: true
  # The display name of the role for the badge.
  display_name: Owner
  # The color of the badge.
  color: Red
  # A list of unique role names to inherit the permission nodes of. This will not inherit anything else.
  inheritances: []
  # A list of permission nodes for this role.
  permission_nodes:
  - '*'
```