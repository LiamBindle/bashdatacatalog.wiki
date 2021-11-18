Here is a quick overview of the most useful commands (note that `my_catalog1.csv` is a placeholder for your catalog file name):

| Command | Description |
|:---|:---|
| `bashdatacatalog --help` | Shows the usage of `bashdatacatalog` |
| `bashdatacatalog my_catalog.csv fetch` | Update collection metadata |
| `bashdatacatalog my_catalog.csv list-missing` | Lists missing files |
| `bashdatacatalog my_catalog.csv list-missing url` | URL list of missing files |
| `bashdatacatalog my_catalog.csv list-invalid` | Lists files with bad checksums |
| `bashdatacatalog my_catalog.csv list-invalid url` | URL list of files with bad checksums |
| `bashdatacatalog my_catalog.csv list-assets` | List all the files |

All `list-*` commands have three optional arguments: the list format, the starting date for temporal assets, and the ending date for temporal assets. The supported list formats are:
- `relative` &mdash; relative paths to the files
- `absolute` &mdash; absolute paths to the files
- `url` &mdash; URLs for each file
- `rsync` &mdash; transfer list for use with `rsync --file-from=`
- `globus=/foo1,/foo2` &mdash; transfer list for use with `globus --batch`

The start/end date for temporal assets should be ISO 8601 dates. For example

```console
$ bashdatacatalog my_catalog.csv list-missing url 2018-01-01 2019-01-01  # lists missing files for 2018
```

All commands can be run on multiple catalogs at the same time. For example

```console
$ bashdatacatalog my_catalog1.csv my_catalog2.csv list-assets  # lists all the files in both catalogs
```
