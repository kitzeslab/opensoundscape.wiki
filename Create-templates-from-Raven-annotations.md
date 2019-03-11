OpenSoundscape can extract templates from an audio file using Raven selection tables. 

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
data_dir = ~/Recordings
train_file = template_files.csv

[spect
```

Now run the following:

```
opso_raven_selections_to_template_db -i raven-templates.ini
```

This will output a file, `template_pool.csv`, in your current directory. The path to this file must be specified in the `.ini` file when the template_pool is used for template sliding. 

## Use templates 

To use the templates from this pool, specify `template_pool = template_pool.csv` (from the above step) and the Mongo database name `template_pool = my_database_name`.

For instance, to train a template-matching model using a pre-created template pool: 

`.ini` file:

```

$ cat identify-warblers.ini
[general]
db_name = warbler-template-match
data_dir = ~/Recordings
train_file = warblers_train.csv
predict_file = warblers_predict.csv

[model_fit]
algo = template_matching
template_pool = template_pool.csv
template_pool_db = templates-from-raven
```

Commands:

```
opensoundscape init -i identify-warblers.ini
opensoundscape spect_gen -i identify-warblers.ini > warbler-spectgen-results.csv
opensoundscape model_fit -i identify-warblers.ini > warbler-modelfit-results.csv
opensoundscape predict -i identify-warblers.ini > warbler-predict-results.csv
```