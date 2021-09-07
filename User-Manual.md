# Transcript Management
The home page is used for transcript management.

![Transcript management system.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/transcript_manager.png)

## Upload
Transcripts can be uploaded via the upload button (1), which brings the upload form into view:

![Transcript upload form.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/upload_transcript.png)

Select a local transcript in a caret-delimited `.csv` format.  To convert a transcript to caret delimited csv see [https://github.com/robertpsoane/antelope/wiki/User-Manual#csv-conversion-script](CSV Conversion Script).

Once uploaded the transcript can be viewed (3), however Antelope will need to process the transcript prior to labelling.

## Download
Transcripts can be downloaded (5) in the same caret delimited `.csv` format. If the transcript has been labelled 
## Search
The search box (2) can be used to search for user transcripts.  Note that the search takes place automatically on typing in the box, and there is no actual search button.
## Deletion
Transcripts can be deleted (6).  Note that this permanently deletes the transcript.  Any labelled data is still used in the model, however the exact text cannot be retrieved.
# View Transcript
Transcripts can be viewed (3) from within Antelope.  This displays all transcript metadata, all turns as well as any labels assigned to them.

![View transcript page.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/view_transcript.png)

## Edit Metadata
Metadata can be edited via the edit button (7), bringing up a form to update the transcripts metadata.

![Edit transcript metadata.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/edit_metadata.png)

## Transcript summary
Prior to the completion of labelling of a transcript, viewing the transcript displays a progress bar (8) which indicates how many turns have been labelled.
Once the transcript is labelled, this is replaced with a graph (9) which shows a summary of how the transcript has been labelled

![Post labelling summary.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/labelling_summary.png)

# Transcript Labelling
Transcript labelling can be accessed from the label button (4).

![Transcript labelling system.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/transcript_labelling.png)

## View Schema
The labelling schema can be brought up in a modal (10) to remind the user of the definitions of each class.
## Progress
The progress bars (11) & (12) indicate the progress in labelling the transcript.  (11) tells how many turns have been labelled, and (12) how many in the batch.  If the administrator has set batch size to 1, (12) won't be visible.
## Labelling Buttons
The current turn is visible in the main card (13).  All possible labels are available in the card footer (14).  The models suggested label is available to select in the bottom right (15).
# Settings
The settings page provides functionality to change password.

![Change password screenshot.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/change_password.png)

# CSV Conversion Script
A Python script is provided to convert from `.srt` to caret delimited `.csv`.
This is the `text2csv.py` script.  To use this script, open it in a text editor such as notepad++.  Put the `.srt` input file in the same directory as the script, and modify the first two lines (below) with the name of the input file, and the desired name of the output csv.

```
INPUT_FILE_PATH = "film_1_carl_rogers.txt"
OUTPUT_FILE_PATH = "film_1_carl_rogers.csv"
```

The output produced on running the script can be uploaded to Antelope for labelling.