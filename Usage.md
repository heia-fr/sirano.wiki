# Usage

## Quick anonymization
This section explain how to anonymize files quickly.

1. Create a new project :
```shell
./sirano.py create <project name>
```
2. Drop files to anonymize in the input folder of the project, `projects/<project name>/in/`
3. Start the processing:
```shell
./sirano.py process 0 <project name>
```
4. Open the anonymisation report from the report folder of the project, `projects/<project name>/report/report.html`.
5. If no errors are displayed at the top of the anonymisation report, you can use the anonymized files that are in the output folder of the project, `projects/<project name>/out/`.

## Command usage
The commands must be executed from the Sirano application folder.

### Create a new project
Create and prepare a new project folder.
```shell
./sirano.py create <project name>
```
* `project name`: The name of the project folder to create

### Process a project
Process an existent project.
```shell
./sirano.py process <phase number> <project name>
```
* `phase number`: The number of the phase
* `project name`: The name of the project folder to process
  * `0`: Pass through all phases
  * `1`:The discover phase
  * `2`:The generation phase
  * `3`:The anonymisation phase
  * `4`:The validation phase

### Archive a project
Archive a project to a timestamped ZIP file and clean the project folder to process other files later.
```shell
./sirano.py archive <project name>
```