## Overview

**Arguments Key**
* Required arguments are marked with angle brackets - e.g. ``<required>``
* Optional arguments are marked with square brackets - e.g. ``[optional]``
* If you want to include spaces in arguments, such as specifying a name, you must enclose the argument in quotes - e.g. ``"? ??"``

All commands in Bidoof Unleashed will be conducted via the primary alias: ``/bu3``
***

## Index

* [/bu3](#bu3)
* [/bu3 help](#bu3-help)
* [/bu3 admin addgym](#bu3-admin-addgym)

***
#### ``/bu3``

**Permission:** bu3.command.bu3.base
Base Bidoof Unleashed command. Specifying this command with no arguments will simply list out all potential sub commands based on permission level.

***
#### ``/bu3 help``

**Permission:** bu3.command.help.base
Specifying this command with no arguments will simply list out all potential sub commands based on permission level.

***
#### ``/bu3 admin addgym``

**Aliases:** ``addgym``, ``ag``, ``creategym``, ``cg``
**Permission:** bu3.command.admin.addgym.base
**Arguments:**
* <name> - The name of the Gym
* [spec] - Additional settings for the Gym to quicken the creation process.
    * Available Settings:
        * ``badge-type`` - Item ID
        * ``badge-name`` - Name for the badge
        * ``lvl-cap-init`` - The level cap for players who have not yet defeated the gym
        * ``lvl-cap-rematch`` - The level cap for players who have defeated the gym
        * ``cooldown`` - How long players must wait (in minutes) to challenge the gym after a previous attempt.
        * ``weight`` - Specifies the ordering of the gym. Lower values come before larger ones!
        * ``category`` - The category to create the gym under. If no category currently exists for the specification, one will be created

Specifies the creation of a new gym. Gyms created via this command will still need a few edits before being ready for the public!