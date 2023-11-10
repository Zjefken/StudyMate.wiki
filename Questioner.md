# The questioner
The questioner can be found in [StudyMate/Questioner/](https://github.com/Zjefken/StudyMate/tree/main/Questioner). It is used to load files created with the creator and question you about their contents.
# The creator for the questioner (creatorFQ)
The creatorFQ can be found in [StudyMate/Questioner/](https://github.com/Zjefken/StudyMate/tree/main/Questioner). It is used to create and save the files for the questioner.
# File format
All files are saved with the .txt format. The programs automatically add the .txt extension to all filenames typed in them; so it will not find the file if you manually add the extension.

For the questioner, the files are formatted like this:

question, answer  
question, answer  
question, answer

Example:  
![](https://i.imgur.com/HvTRJT0.png)  
There is no limit on file length, but this structure has to be respected or you may experience weird results. This means that the _**ONLY**_ comma in a line can be the separation between question and answer, so you can _**NOT**_ use a comma in a question or answer. All questions and corresponding answers should be on a different newline, but make sure that there is not an empty line at the end of the file.

**TL;DR:** The only thing you need to account for when using the creatorFQ is not to use commas in question and answer.