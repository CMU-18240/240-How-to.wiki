# See the 18-240 page for a refresher on the waveform viewer and some basic commands! 

## Recompiling within the waveform viewer for 18-341 Projects
It may be easier in some cases to recompile your code from within the waveform 
viewer without having to open it with a new executable compiled externally.
1. Click Simulator &rarr; Rebuild and Start.
2. In the popup window titled "Simulation Setup," check the "Custom command" 
option
3. Enter your compilation command in the custom command box, which is likely of
the form: `make full` or whichever make command you require. 
4. Either use the "Browse" button or type the directory you wish this command
to be run in. Ensure that the filenames/paths in step 3 are relative to this
directory.
5. Ensure the Action on OK option is set to "Rebuild and Start" and click "OK."
6. You will receive compilation messages at the bottom of the primary DVE
window. After compilation completes, you can execute the new simulation.