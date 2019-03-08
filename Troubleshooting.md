
I get a pymongo error, `pymongo.errors.DocumentTooLarge: 'update' command document too large`

* This means your audio files are too large for the database to handle.
* Use a script to split your files (1 minute long is good) or use the `db_sparse = True` option in the `[general]` section of your `.ini` file.

I got a warning about invalid values during the spectrogram generation step.
```
RuntimeWarning: invalid value encountered in less_equal
  inDb[inDb <= db_cutoff] = db_cutoff
```

* This warning means that the file in question contained some absolute silence, e.g. silence added between clips or at the beginning or end of the file.