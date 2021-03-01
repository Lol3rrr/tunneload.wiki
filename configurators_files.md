# File-Configurator
Loads the configuration from one or more files

## Setup
### CLI
To enable the File-Configurator simply pass `--file-conf {path}` as an extra argument when starting Tunneload.

## Behaviour
### Single File Path
If the provided Path points to a single File, it will load only the configuration in that File.
### Directory Path
If the provided Path points to a directory, it will attempt to load ALL the files in that Directory and parse its content as
YAML. The configuration from all the files is then combined and used as one.