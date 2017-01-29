Here are some tipps for the travis-ci build server:
- if build fails in 'testDebugUnitTest' with error code 137, it got killed for some unknown reason. Restarting the build should help!
- if you don't want to trigger build server with you commit add '[ci skip]' at the end of your commit message.
- try to use only junit tests for testing! The emulator is very slow and sometimes doesn't appear and the build fails for no reason. See section Testing for more information.
- After everything succeeds the build server sends code and coverage report to SonarQube
