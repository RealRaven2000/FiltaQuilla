Tested 6.3.4pre3 on 3 never-processed messages: works perfectly.
- Only the PDFs (partNum 1.2) are detached, to a UNC network folder.
- Embedded images stay in the messages and display correctly after switching folders.

Two minor installation notes:
- Dragging pre3 over pre1 did not replace it (version still showed 6.3.4pre1;
  the console warns that "6.3.4preX" is not a valid version string). I had to remove
  pre1, restart, then install pre3. After the first restart FiltaQuilla was missing,
  it appeared after another restart.
- After that, the "Detach attachments to" target path was lost (NS_ERROR_FILE_UNRECOGNIZED_PATH)
  until I re-selected the folder. The old path contained an accented character (Envoyés).

Many thanks for the quick and precise fix!
MERCI !