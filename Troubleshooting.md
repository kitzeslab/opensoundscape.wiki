
 Problem: pymongo error, e.g. `pymongo.errors.DocumentTooLarge: 'update' command document too large`. 

* This means your audio files are too large for the database to handle.

You have several options for handling this problem:

* Use a script to split your files (1 minute long is good) 
* Use the `db_sparse = True` option in the `[general]` section of your `.ini` file.
* Reduce the sampling rate in the `[spect_gen]` section of your `.ini` file (e.g. use `resample_rate = 22050` instead of `resample_rate = 44100`)

Problem: invalid values during the spectrogram generation step
```
RuntimeWarning: invalid value encountered in less_equal
  inDb[inDb <= db_cutoff] = db_cutoff
```

* This warning means that the file in question contained some absolute silence, e.g. silence added between clips or at the beginning or end of the file.

Problem: model_fitting does not complete

* Step 1: try rerunning with the `-r` flag to rerun statistics generation