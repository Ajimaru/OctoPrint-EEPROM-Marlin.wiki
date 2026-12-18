# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`df9d2e2`](https://github.com/Ajimaru/OctoPrint-EEPROM-Marlin/commit/df9d2e2e56bc71c3c0aaca7dbd4c02ebfa2b0150)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_eeprom_marlin`](#octoprint_eeprom_marlin) · [`octoprint_eeprom_marlin.api`](#octoprint_eeprom_marlinapi) · [`octoprint_eeprom_marlin.backup`](#octoprint_eeprom_marlinbackup) · [`octoprint_eeprom_marlin.contributors`](#octoprint_eeprom_marlincontributors) · [`octoprint_eeprom_marlin.data`](#octoprint_eeprom_marlindata) · [`octoprint_eeprom_marlin.parser`](#octoprint_eeprom_marlinparser) · [`octoprint_eeprom_marlin.settings`](#octoprint_eeprom_marlinsettings) · [`octoprint_eeprom_marlin.util`](#octoprint_eeprom_marlinutil)

**JavaScript:** [`octoprint_eeprom_marlin/static/js/eeprom_marlin.js`](#octoprint_eeprom_marlinstaticjseeprom_marlinjs)

## Python

### `octoprint_eeprom_marlin`

#### class `EEPROMMarlinPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.BlueprintPlugin`

<details>
<summary>Methods (21)</summary>

**`initialize()`**

_No docstring._

**`get_assets()`**

_No docstring._

**`get_template_configs()`**

_No docstring._

**`get_template_vars()`**

_No docstring._

**`is_template_autoescaped()`**

_No docstring._

**`get_settings_defaults()`**

_No docstring._

**`get_api_commands()`**

_No docstring._

**`on_api_command(command, data)`**

_No docstring._

**`on_api_get(request)`**

_No docstring._

**`is_api_adminonly()`**

_No docstring._

**`is_api_protected()`**

_No docstring._

**`download_backup(name)`**

Route: `GET /download/<name>`

_No docstring._

**`is_blueprint_csrf_protected()`**

_No docstring._

**`send_message(type, data)`**

_No docstring._

**`comm_protocol_firmware_info(comm, name, fw_data, *args, **kwargs)`**

_No docstring._

**`comm_protocol_firmware_cap(comm, cap, enabled, already_defined, *args, **kwargs)`**

_No docstring._

**`comm_protocol_gcode_sending(comm, phase, cmd, cmd_type, gcode, subcode=None, tags=None, *args, **kwargs)`**

_No docstring._

**`comm_protocol_gcode_received(comm, line, *args, **kwargs)`**

_No docstring._

**`comm_protocol_atcommand_sending(comm, phase, cmd, params, tags=None, *args, **kwargs)`**

_No docstring._

**`get_additional_permissions(*args, **kwargs)`**

_No docstring._

**`get_update_information()`**

_No docstring._

</details>

### `octoprint_eeprom_marlin.api`

#### class `API`

<details>
<summary>Methods (9)</summary>

_staticmethod_ **`get_api_commands()`**

_No docstring._

**`on_api_command(command, data)`**

_No docstring._

**`on_api_get(request)`**

_No docstring._

**`save_eeprom_data(new_data)`**

_No docstring._

**`reset_eeprom()`**

_No docstring._

**`create_backup(name)`**

_No docstring._

**`restore_backup(name)`**

_No docstring._

**`delete_backup(name)`**

_No docstring._

**`upload_restore(backup_data)`**

_No docstring._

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

Find all backups registered in the system
if reload is true, scans folder & regenerates metadata - this could be a performance hit
otherwise checks metadata file on disk, doesn't scan folder

**Returns:** list: list of backup names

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

_No docstring._

**`validate_backup(name)`**

This does some basic checking that required items such as name, date & version exist

**Returns:** bool: if the backup is valid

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

#### Functions

<details>
<summary>Functions (1)</summary>

**`export_contributors()`**

_No docstring._

</details>

### `octoprint_eeprom_marlin.data`

#### class `FirmwareInfo`

Holds firmware info data

<details>
<summary>Methods (3)</summary>

**`additional_info_from_dict(data)`**

_No docstring._

**`add_capabilities(caps)`**

_No docstring._

**`to_dict()`**

_No docstring._

</details>

#### class `IndividualData`

Holding individual data entries

<details>
<summary>Methods (3)</summary>

**`params_from_dict(data)`**

_No docstring._

**`params_to_dict()`**

_No docstring._

**`generate_command()`**

_No docstring._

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

_No docstring._

**`set_data_for_switch(switch, data)`**

_No docstring._

**`set_data_no_switch(data)`**

_No docstring._

**`is_switch_valid(switch)`**

_No docstring._

**`params_to_dict()`**

_No docstring._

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

_No docstring._

**`to_dict()`**

_No docstring._

**`to_list()`**

_No docstring._

</details>

#### class `FirmwareStats`

<details>
<summary>Methods (2)</summary>

**`update_stats(new_stats)`**

_No docstring._

**`get_stats()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`N_(text)`**

Mark a field label for extraction; the templates translate it with _().

**`find_name_from_command(command)`**

_No docstring._

</details>

### `octoprint_eeprom_marlin.parser`

#### class `Parser`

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

_No docstring._

_staticmethod_ **`parse_stats_line(line)`**

_No docstring._

</details>

### `octoprint_eeprom_marlin.settings`

Contains the default settings for the plugin, to extract them from the main plugin class

### `octoprint_eeprom_marlin.util`

#### Functions

<details>
<summary>Functions (4)</summary>

**`build_backup_name()`**

_No docstring._

**`construct_command(data, name) -> list`**

_No docstring._

**`construct_command_switched(data, name) -> list`**

Returns a list of commands to send to the printer

**`backup_json_to_list(eeprom_data)`**

_No docstring._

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
