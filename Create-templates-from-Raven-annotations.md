# Create templates from Raven annotations

OpenSoundscape can collect templates specified from a Raven selections file. 

## Annotate & organize templates

Create the following:

1. Base directory to contain your data, `data_dir`
2. Directory within `data_dir` containing both your recordings and annotation files
      *  Create annotations using [these instructions](https://docs.google.com/document/d/14WmQz3oBJUPTkPq2Q9BPToQ1F97wUqn_XCTNwrE7mRU/edit?usp=sharing)
3. Within `data-dir`, a `.csv` listing the relative locations of the recordings
4. An `.ini` file specifying the above information.

For example:
```
my_data/
├── template_files.csv
├── templates/
│   ├── blbw.wav
│   ├── blbw.Table.1.selections.txt
│   ├── coye.wav
│   ├── coye.Table.1.selections.txt
│   ├── prow.wav
│   └── prow.Table.1.selections.txt
```

With the following `template_files.csv`:
```
$ cat ~/my_data/template_files.csv
Filename
templates/blbw.wav
templates/coye.wav
templates/prow.wav
```


## Extract templates

Extract your selections using `raven_selections_to_template_db.py` by doing the following:

Create an `.ini` file where:

* `db_name`: the name of the Mongo database in which to store the templates.
* `data_dir`: the base directory containing the `.csv` and folder of templates/selections
* `train_file`: the file listing the relative locations of recordings

For example:
```
$ cat raven-templates.ini
[general]
db_name = templates-from-raven
data_dir = ~/Recordings/
train_file = template_files.csv
```

Now run the following:

```
python raven_selections_to_template_db.py -i raven-templates.ini
```
