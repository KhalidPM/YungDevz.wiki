to launch command prompt, go to start, and type "command"
then type the following to go to the project directory
`cd Documents\GitHub\YungDevs\Dev\QConnect`

to run tests: type:
`npm test`

to update the snapshot tests, type:
`npm test -- -u`

to open code in visual studio code, type `code .`

to automatically hook up react native debugger (Mac)
REACT_DEBUGGER="unset ELECTRON_RUN_AS_NODE && open -g 'rndebugger://set-debugger-loc?port=19001' ||" npm start
