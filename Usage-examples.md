### First step - clone project :)
`git clone https://github.com/PaulTaykalo/objc-dependency-visualizer.git ;
cd objc-dependency-visualizer`

### Latest project with anything("") in project name
`./generate-objc-dependencies-to-json.rb -d -s "" > origin.js ; open index.html`

### Latest Swift project with anything("") in project name
`./generate-objc-dependencies-to-json.rb -w -s "" > origin.js ; open index.html`

### Latest project dependencies with project name starting with "PR"
`./generate-objc-dependencies-to-json.rb -d -s "PR" > origin.js ; open index.html`

### Dependencies generated from object files
`./generate-objc-dependencies-to-json.rb -d -p <PATH_TO_FOLDER_WITH_OBJECT_FILES> > origin.js ; open index.html`

### Dependencies generated from object files from multiple directories
`./generate-objc-dependencies-to-json.rb -d -p <PATH_TO_FOLDER_WITH_OBJECT_FILES1> -p <PATH_TO_FOLDER_WITH_OBJECT_FILES2> > origin.js ; open index.html`

### Dependencies generated from specific target "T" of project wit name "X"
`./generate-objc-dependencies-to-json.rb -d -s "X" -t "T" > origin.js ; open index.html`

### Dependencies generated from specific targets "T1" and "T2" of project with name "X"
`./generate-objc-dependencies-to-json.rb -d -s "X" -t "T1" -t "T2" > origin.js ; open index.html`

### Dependencies generated from specific subprojects "S1" and "S2" of project wit name "X"
`./generate-objc-dependencies-to-json.rb -d -s "X" -t "S1" -t "S2" > origin.js ; open index.html`


