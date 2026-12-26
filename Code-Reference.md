# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`c760733`](https://github.com/Ajimaru/OctoPrint-EEPROM-Marlin/commit/c76073304881504546c67dae3f9215848b19b06d)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_eeprom_marlin`](#octoprint_eeprom_marlin) · [`octoprint_eeprom_marlin.api`](#octoprint_eeprom_marlinapi) · [`octoprint_eeprom_marlin.backup`](#octoprint_eeprom_marlinbackup) · [`octoprint_eeprom_marlin.contributors`](#octoprint_eeprom_marlincontributors) · [`octoprint_eeprom_marlin.data`](#octoprint_eeprom_marlindata) · [`octoprint_eeprom_marlin.parser`](#octoprint_eeprom_marlinparser) · [`octoprint_eeprom_marlin.settings`](#octoprint_eeprom_marlinsettings) · [`octoprint_eeprom_marlin.util`](#octoprint_eeprom_marlinutil)

**JavaScript:** [`octoprint_eeprom_marlin/static/js/eeprom_marlin.js`](#octoprint_eeprom_marlinstaticjseeprom_marlinjs) · [`octoprint_eeprom_marlin/static/js/settings_help.js`](#octoprint_eeprom_marlinstaticjssettings_helpjs)

## Python

### `octoprint_eeprom_marlin`

OctoPrint-EEPROM-Marlin: read, edit, back up and restore the Marlin EEPROM.

#### class `EEPROMMarlinPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.BlueprintPlugin`

OctoPrint plugin that provides the EEPROM editor tab for Marlin printers.

<details>
<summary>Methods (21)</summary>

**`initialize()`**

Create the parser, data containers, API and backup handler after injection.

**`get_assets()`**

Return the plugin's JavaScript and CSS assets for the running OctoPrint
version.

**`get_template_configs()`**

Register the EEPROM editor tab template.

**`get_template_vars()`**

Expose version, data structure and contributors to the templates.

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`get_settings_defaults()`**

Return the default plugin settings.

**`get_api_commands()`**

Return the simple API commands; delegates to ``API``.

**`on_api_command(command, data)`**

Handle a simple API command; delegates to ``API``.

**`on_api_get(request)`**

Handle a simple API GET request; delegates to ``API``.

**`is_api_adminonly()`**

Allow non-admin users; the API checks the plugin's own permissions.

**`is_api_protected()`**

Restrict the simple API to logged-in users.

**`download_backup(name)`**

Route: `GET /download/<name>`

Download a backup as JSON file.

**Parameters**

- `name`: Backup name.

**Returns:** The backup as attachment, or 404 if it does not exist.

**`is_blueprint_csrf_protected()`**

Enable CSRF protection for the blueprint routes.

**`send_message(type, data)`**

Send a typed message to the plugin's frontend.

**Parameters**

- `type`: Message type.
- `data`: Message payload.

**`comm_protocol_firmware_info(comm, name, fw_data, *args, **kwargs)`**

Firmware info hook: detect Marlin and load the EEPROM when it is first seen.

**`comm_protocol_firmware_cap(comm, cap, enabled, already_defined, *args, **kwargs)`**

Firmware capability hook: store the reported capabilities.

**`comm_protocol_gcode_sending(comm, phase, cmd, cmd_type, gcode, subcode=None, tags=None, *args, **kwargs)`**

G-code sending hook: start collecting data on M501/M503 and stats on M78.

**`comm_protocol_gcode_received(comm, line, *args, **kwargs)`**

G-code received hook: parse EEPROM and stats lines and send them on ``ok``.

**Returns:** The unchanged line.

**`comm_protocol_atcommand_sending(comm, phase, cmd, params, tags=None, *args, **kwargs)`**

@-command hook: ``@EEPROM_DEBUG`` and ``@EEPROM_STATS_DEBUG`` start
collecting.

**`get_additional_permissions(*args, **kwargs)`**

Register the read and edit permissions of the EEPROM editor.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

</details>

### `octoprint_eeprom_marlin.api`

Simple API of the EEPROM editor: load, save, reset, backups and restore.

#### class `API`

Handle the plugin's simple API commands and GET requests.

<details>
<summary>Methods (9)</summary>

_staticmethod_ **`get_api_commands()`**

Return the simple API commands and their required parameters.

**`on_api_command(command, data)`**

Run a simple API command after checking the read or edit permission.

**`on_api_get(request)`**

Return EEPROM data, firmware info, stats and backups; requires read
permission.

**`save_eeprom_data(new_data)`**

Store new EEPROM values; if the printer is ready, send changed commands and
M500.

**Parameters**

- `new_data`: EEPROM data as list from the UI.

**`reset_eeprom()`**

Reset the EEPROM to firmware defaults, save and reload it, if the printer is
ready.

**`create_backup(name)`**

Create a backup of the current EEPROM data.

**Parameters**

- `name`: Backup name; generated from the current time if empty.

**`restore_backup(name)`**

Send the values of a stored backup to the printer; 409 if it is not ready.

**Parameters**

- `name`: Backup name.

**`delete_backup(name)`**

Delete a stored backup.

**Parameters**

- `name`: Backup name.

**`upload_restore(backup_data)`**

Validate an uploaded backup and send its values to the printer.

**Parameters**

- `backup_data`: Backup contents as uploaded.

</details>

### `octoprint_eeprom_marlin.backup`

Handles backing up, saving, loading, restoring and more related to the backups

#### class `BackupHandler`

Class encapsulating backup handling
Holds metadata on the names of backups,
creating backups, reading backups, validating and more

<details>
<summary>Methods (7)</summary>

**`get_backups(quick=True, scan=False)`**

Find all backups registered in the system if reload is true, scans folder &
regenerates metadata - this could be a performance hit otherwise checks metadata
file on disk, doesn't scan folder :return: list: list of backup names

**`create_backup(name, data, backup_time=None)`**

Creates a backup on the filesystem of data, with a name & time

**Parameters**

- `name`: what to call the backup
- `data`: json data from the EEPROM
- `backup_time`: override the default time of 'now'


**Returns:** None

**`read_backup(name)`**

Read & return backup data
Validation MUST be done downstream by the parser
:raises BackupMissingError if backup couldn't be found.

**Parameters**

- `name`: backup name


**Returns:** data: JSON data from the backup

**`delete_backup(name)`**

Delete a backup file and its metadata entry.

**Parameters**

- `name`: Backup name.

**Raises**

- `BackupMissingError`: The backup file does not exist.

**`validate_backup(name)`**

This does some basic checking that required items such as name, date & version
exist :return: bool: if the backup is valid

**`test_backup_path()`**

Tests if the path exists

**Parameters**

- `path`: path relative to data folder to test


**Returns:** bool: if path is valid

**`create_backup_path()`**

Creates a directory under path, relative to plugin data folder

**Parameters**

- `path`: path relative to data folder to create


**Returns:** None

</details>

#### class `MetaData`

Index of the stored backups, saved as metadata file in the plugin folder.

<details>
<summary>Methods (5)</summary>

**`get_backup_time(name)`**

Grabs the time for a specified backup

**Parameters**

- `name`: backup filename


**Returns:** str: timestamp of backup

**`get_backup_path(name)`**

Simple validation on a path in the metadata file
raises BackupMissingError if it can't be found

**Parameters**

- `name`: (str) name of backup


**Returns:** path

**`save_metadata()`**

Write metadata to disk

**Returns:** None

**`add_backup(name, time)`**

Append a backup to the metadata list & save it

**Parameters**

- `name`: backup name
- `time`: backup time


**Returns:** None

**`remove_backup(name)`**

Remove a backup from the metadata & save it

**Parameters**

- `name`: name of backup to remove


**Returns:** none

</details>

#### class `MetadataMissingError`

Bases: `Exception`

Metadata file has gone missing

#### class `MetadataInvalidError`

Bases: `Exception`

Metadata file seems invalid

#### class `BackupMissingError`

Bases: `Exception`

Backup file has gone missing

#### class `BackupInvalidError`

Bases: `Exception`

Backup file seems invalid

#### class `BackupNameTakenError`

Bases: `Exception`

The backup name already exists!

### `octoprint_eeprom_marlin.contributors`

Contributors to the plugin, listed in the plugin settings.

#### Functions

<details>
<summary>Functions (1)</summary>

**`export_contributors()`**

Return the contributor list with profile URLs for the templates.

</details>

### `octoprint_eeprom_marlin.data`

EEPROM data structure of Marlin and containers for EEPROM values and stats.

#### class `FirmwareInfo`

Holds firmware info data

<details>
<summary>Methods (3)</summary>

**`additional_info_from_dict(data)`**

Replace the additional firmware info with the given dict.

**`add_capabilities(caps)`**

Store reported firmware capabilities.

**`to_dict()`**

Return the firmware info as dict for the UI.

</details>

#### class `IndividualData`

Holding individual data entries

<details>
<summary>Methods (3)</summary>

**`params_from_dict(data)`**

Store parameter values from a dict, creating missing parameters.

**`params_to_dict()`**

Return the parameter values as dict for the UI.

**`generate_command()`**

Return the G-code command that sets the stored parameter values.

</details>

#### class `MultipleData`

Eg. for the TMC drivers 'Hybrid Threshold'
echo:; Hybrid Threshold:
echo:  M913 X229 Y229 Z164
echo:  M913 I1 Z164
echo:  M913 T0 E19
{
"I1": { IndividualData },
"T0": { IndividualData },
}

<details>
<summary>Methods (5)</summary>

**`data_for_switch(switch)`**

Return the data stored for a switch (axis or stepper index), or None.

**`set_data_for_switch(switch, data)`**

Store values for a switch such as an axis or stepper index.

**Raises**

- `ValueError`: The switch is unknown.

**`set_data_no_switch(data)`**

Store values that come without a switch.

**`is_switch_valid(switch)`**

Return whether the switch letter belongs to this command.

**`params_to_dict()`**

Return the values of all switches as dict for the UI.

</details>

#### class `EEPROMData`

Holds received EEPROM data

<details>
<summary>Methods (5)</summary>

**`from_list(data)`**

Parse data from list into class

**Parameters**

- `data`: list of dictionaries to parse


**Returns:** None

**`from_dict(data, ui=True)`**

Parse data from dict into class

**Parameters**

- `data`: dict of a type of data
- `ui`: bool, where the data came from


**Returns:** None

**`from_parser(data)`**

Store a parsed EEPROM line in the matching data container.

**`to_dict()`**

Return all EEPROM values as dict for the UI.

**`to_list()`**

Return all EEPROM values as list of name, command and params.

</details>

#### class `FirmwareStats`

Print statistics reported by the firmware (M78).

<details>
<summary>Methods (2)</summary>

**`update_stats(new_stats)`**

Merge new statistics into the stored ones.

**`get_stats()`**

Return the stored statistics.

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`N_(text)`**

Mark a field label for extraction; the templates translate it with _().

**`find_name_from_command(command)`**

Return the data structure key for a G-code command.

**Raises**

- `ValueError`: No entry uses the command.

</details>

### `octoprint_eeprom_marlin.parser`

Parse Marlin EEPROM and statistics responses from the printer.

#### class `Parser`

Parse printer responses into EEPROM data and statistics.

<details>
<summary>Methods (3)</summary>

**`parse_eeprom_data(line)`**

Parse a received line from the printer into a dictionary of name, command, params
Eg: `echo: M92 X80.0 Y80.0 Z800.0 E90.0`
to {"name": steps, "command": "M92", "params": {
    "X": 80.0,
    "Y": 80.0,
    "Z": 800.0,
    "E": 90.0
}

**Parameters**

- `line`: line received from FW


**Returns:** dict: parsed values

_staticmethod_ **`is_marlin(name)`**

Return whether the firmware name identifies Marlin.

_staticmethod_ **`parse_stats_line(line)`**

Parse an M78 statistics line into a dict of values.

</details>

### `octoprint_eeprom_marlin.settings`

Contains the default settings for the plugin, to extract them from the main plugin class

### `octoprint_eeprom_marlin.util`

Helpers to build backup names and G-code commands from EEPROM data.

#### Functions

<details>
<summary>Functions (4)</summary>

**`build_backup_name()`**

Return a backup name with the current date and time.

**`construct_command(data, name) -> list`**

Build the G-code commands for one EEPROM entry.

**Returns:** One command, or one per switch for switched entries.

**`construct_command_switched(data, name) -> list`**

Returns a list of commands to send to the printer

**`backup_json_to_list(eeprom_data)`**

Convert backup EEPROM data from dict form to the list form used by the API.

</details>

## JavaScript

### `octoprint_eeprom_marlin/static/js/eeprom_marlin.js`

View model of the Marlin EEPROM editor tab: load, edit, save and back up EEPROM values.

Plugin was Created by Salandora on 27.07.2015, Modified by Anderson Silva on 20.08.2017, Contribution of CyberDracula on 15.08.2017.
Full maintenance of plugin since 09.2020 (September) by Charlie Powell
This file no longer contains any work of previous contributors as of version 3.0

<details>
<summary>Members (1)</summary>

**`create_eeprom_observables(params, switches)`**

Create the observables of one EEPROM section plus a `visible` flag that is true once
any of its values is set.

**Parameters**

- `params` (string[]): Parameter letters of the section, e.g. `X`, `Y`, `Z`, `E`.
- `[switches]` (string[]): Parameters that hold lists instead of single values.

**Returns (Object):** Observables by parameter, and `visible`.

</details>

#### `EEPROMMarlinViewModel(parameters)`

View model behind the EEPROM editor tab.

**Parameters**

- `parameters` (Array): Injected printer state, settings, login state and access view models.

<details>
<summary>Members (28)</summary>

property **`eeprom`**

Observables of every supported EEPROM section.

**`eeprom_from_json(data)`**

Copy EEPROM values from a server message into the observables.

**Parameters**

- `data` (Object): Message with an `eeprom` object.

**`eeprom_to_json()`**

Collect the edited values for saving.

**Returns (Object[]):** One entry per EEPROM section.

property **`info`**

Firmware name, version and capabilities for the Firmware Info page.

**`info_from_json(data)`**

Fill the Firmware Info page from a server message.

**Parameters**

- `data` (Object): Message with an `info` object.

property **`stats`**

Printer statistics from `M78`, when enabled.

**`stats_from_json(data)`**

Fill the printer statistics.

**Parameters**

- `data` (Object): Statistics from the server.

**`edited()`**

Mark the form as changed once the initial load is done.

**`load_eeprom()`**

Ask the printer for its EEPROM values (`M503`, or `M501` if configured).

**`save_eeprom()`**

Send the edited values to the printer and store them with `M500`.

**`reset_eeprom()`**

Reset the EEPROM to factory defaults after confirmation.

**`toggle_backup()`**

Switch between the editor and the backup list.

**`backups_from_response(data)`**

**Parameters**

- `data` (Object[]): Backup list from the server.

**`delete_backup(name)`**

Delete a backup.

**Parameters**

- `name` (string): Backup name.

**`new_backup()`**

Create a backup; asks for a name first when custom names are enabled.

**`create_backup()`**

Send the backup command, with the custom name if one was entered.

**`restore_backup(name)`**

Restore a backup: the server writes its values to the printer and stores them with `M500`.

**Parameters**

- `name` (string): Backup name.

**`onBackupUpload(data, event)`**

Show the name of the backup file picked for upload.

**Parameters**

- `data` (Object): Knockout binding context.
- `event` (Event): Change event of the file input.

**`restore_from_upload()`**

Read the uploaded backup file and restore it to the printer.

**`recievedText(e)`**

Parse the uploaded backup and send it to the server.

**Parameters**

- `e` (ProgressEvent): FileReader load event.

**`onDataUpdaterPluginMessage(plugin, data)`**

OctoPrint callback: apply loaded EEPROM data and the printer lock state.

**Parameters**

- `plugin` (string): Sending plugin's identifier.
- `data` (Object): Message of type `load`, `locked` or `unlocked`.

**`capitaliseWords(str)`**

**Parameters**

- `str` (string): Text.

**Returns (string):** Text with every word capitalised.

**`ascendingComparator(a, b)`**

Comparator for `stableSort`: returns -1 when `a` sorts before `b`, 0 otherwise.

**Parameters**

- `a` (any): First value.
- `b` (any): Second value.

**Returns (number):** 1, 0 or 1.

**`stableSort(array, comparator)`**

Sort a copy of an array; ties keep their original order.

**Parameters**

- `array` (Array): Items.
- `comparator` (Function): Compare function.

**Returns (Array):** Sorted copy.

**`link_for_cap(cap)`**

**Parameters**

- `cap` (string): Firmware capability name.

**Returns (string):** Link to the Marlin documentation, or an empty string.

</details>

### `octoprint_eeprom_marlin/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>
