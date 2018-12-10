The configuration files for Bidoof Unleashed can be located as follows:

| Specifications | File Location |
|----------------|---------------|
|  Base Settings | [/config/bu3/bidoof-unleashed.conf](https://github.com/NickImpact/GTS/blob/master/src/main/resources/gts.conf)   |
|  Lang Settings | [/config/bu3/lang/{{locale}}.conf](https://github.com/NickImpact/GTS/blob/master/src/main/resources/messages.conf) |

Bidoof Unleashed will attempt to add new configuration options if they are missing from the file, but do note that this can have side effects, causing your once beautiful file to lose its comments and organization.

## Index
### General
*  [`leaders`](#general-leaders)
### Gyms
*  [`teleport`](#gyms-teleport)
*  [`defaults`](#gyms-defaults)
### Listings
*  [`listing-time`](#listings-time)
*  [`listing-max-time`](#listings-max-time)
*  [`listings-max`](#listings-max)

### Team Pools
*  [`save-on-delete`](#teams-saveondelete)

### Storage
*  [`storage-method`](#storage-method)
*  [`sql-table-prefix`](#storage-prefix)
*  [`data`](#storage-data)

## Descriptions
### ``General``
The general settings of the plugin typically apply to generic actions of the plugin itself.

* **``Leaders``** - The leader section specifies settings to handle for plugin defined leaders. There are two options: ``login-msg`` and ``open-on-login``.
    * **``login-msg``** - Specifies whether a login message should be displayed for plugin defined leaders.
    * **``open-on-login``** - Specifies 