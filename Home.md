Welcome to the jalangi2 wiki!

step 1:
go to jalangi home and run command 

node src/js/commands/jalangi.js --inlineIID --inlineSource --analysis src/js/sample_analyses/ChainedAnalyses.js --analysis src/js/runtime/SMemory.js --analysis experiments\dynamic_dead_write_analysis.js experiments\dead_write_prg_1.js

step 2: Check if the "dead_writes_location.txt" file is generated. Open and check the contents for dead writes

step 3: Go to jalangi home. Run esprima.js using following command:

node experiments\esprima.js


