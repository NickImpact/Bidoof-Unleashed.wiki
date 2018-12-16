## Overview

**Arguments Key**
* Required arguments are marked with angle brackets - e.g. ``<required>``
* Optional arguments are marked with square brackets - e.g. ``[optional]``
* If you want to include spaces in arguments, such as specifying a name, you must enclose the argument in quotes - e.g. ``"? ??"``

All commands in Bidoof Unleashed will be conducted via the primary alias: ``/bu3``. However, one command overrides this. This command is ``/badges``, which is setup as it's own command to ease player access.
***

## Index

* [/badges](#badges)
* [/bu3](#bu3)
* [/bu3 help](#bu3-help)
* [/bu3 gyms](#bu3-gyms)
* [/bu3 challenge](#bu3-challenge)
* [/bu3 accept](#bu3-accept)
* [/bu3 open](#bu3-open)
* [/bu3 close](#bu3-close)
* [/bu3 admin addgym](#bu3-admin-addgym)
* [/bu3 admin editgym](#bu3-admin-editgym)
* [/bu3 admin addleader](#bu3-admin-addleader)
* [/bu3 admin deletegym](#bu3-admin-deletegym)
* [/bu3 admin createe4](#bu3-admin-createe4)
* [/bu3 admin adde4member](#bu3-admin-adde4member)
* [/bu3 admin givebadge](#bu3-admin-givebadge)
* [/bu3 admin removebadge](#bu3-admin-removebadge)
* [/bu3 admin addpoke](#bu3-admin-addpoke)
* [/bu3 admin addrequirement](#bu3-admin-addrequirement)
* [/bu3 admin setuparena](#bu3-admin-setuparena)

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
* ``<name>`` - The name of the Gym
* ``[spec]`` - Additional settings for the Gym to quicken the creation process.
    * Available Settings:
        * ``badge-type`` - Item ID
        * ``badge-name`` - Name for the badge
        * ``lvl-cap-init`` - The level cap for players who have not yet defeated the gym
        * ``lvl-cap-rematch`` - The level cap for players who have defeated the gym
        * ``cooldown`` - How long players must wait (in minutes) to challenge the gym after a previous attempt.
        * ``weight`` - Specifies the ordering of the gym. Lower values come before larger ones!
        * ``category`` - The category to create the gym under. If no category currently exists for the specification, one will be created

Specifies the creation of a new gym. Gyms created via this command will still need a few edits before being ready for the public!

***
#### ``/bu3 admin editgym``

**Aliases:** ``editgym``, ``eg``

**Permission:** bu3.command.admin.editgym.base

**Arguments:**
* ``<gym>`` - The Gym we want to edit
* ``<spec>`` - Additional settings for the Gym to quicken the creation process.
    * Available Settings:
        * ``name`` - The name of the gym
        * ``badge-type`` - Item ID
        * ``badge-name`` - Name for the badge
        * ``lvl-cap-init`` - The level cap for players who have not yet defeated the gym
        * ``lvl-cap-rematch`` - The level cap for players who have defeated the gym
        * ``cooldown`` - How long players must wait (in minutes) to challenge the gym after a previous attempt.
        * ``weight`` - Specifies the ordering of the gym. Lower values come before larger ones!
        * ``category`` - The category to create the gym under. If no category currently exists for the specification, one will be created

Allows quick command usage to simply edit a gym rather than go through the config to edit it.

***
#### ``/bu3 admin deletegym``

**Aliases:** ``deletegym``, ``dg``

**Permission:** bu3.command.admin.deletegym.base

**Arguments:**
* ``<gym>`` - The gym you wish to delete.

Deletes a gym from the stored data. If you have ``teams.save-on-delete`` set to true in your config, the pool of pokemon belonging to the gym will not be altered.

***
#### ``/bu3 admin createe4``

**Aliases:** ``createe4``, ``ce4``

**Permission:** bu3.command.admin.createe4.base

**Arguments:**
* ``<category>`` - The category for the Elite Four
* ``[spec]`` - Additional settings for the Gym to quicken the creation process.
    * Available Settings:
        * ``badge-type`` - Item ID
        * ``badge-name`` - Name for the badge
        * ``cooldown`` - How long players must wait (in minutes) to challenge the gym after a previous attempt.

Specifies the creation of a new Elite Four. Note that you will likely want to configure each stage separately after this creation.