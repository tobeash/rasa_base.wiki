https://sigmundojr.medium.com/how-do-i-read-a-csv-file-from-google-drive-using-python-colab-966091922852
Original PyDrive is no longer maintained, luckily there is [PyDrive2](https://docs.iterative.ai/PyDrive2/) forked repo.

The main functionality of interest that will allow me to copy the event file:
- https://docs.iterative.ai/PyDrive2/pydrive2/#pydrive2.files.GoogleDriveFile.Copy

Alternatively have only a temporary read object using the:
- https://docs.iterative.ai/PyDrive2/pydrive2/#pydrive2.files.GoogleDriveFile.GetContentIOBuffer 