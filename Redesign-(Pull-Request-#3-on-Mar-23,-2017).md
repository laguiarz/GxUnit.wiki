While using the tool as it was on its previous version I was having issues to compile/execute the tests and I found frustrating the fact that I could not get to see/fix the framework test-programs easily. 

The previous version of GXUnit was creating the main program that executes the tests in run-time. This means that the only way to run the tests was to do it from GXtest. This could create issues if we wanted to re-run the tests automatically without the GX interface since the test program was created, executed and deleted after completion

I decided to re-design the logic so that the main program that executes the tests and all the flow is part of the imported programs - and works with our without GXTest - and the only thing that executing GXTest-Runner is to load the list of programs to execute.

This way the test programs are set, the only thing that changes is the Test-Loader program (that will contain the test-suits that the user selected to test). The tests can be executed independently of GXTest - the only purpose of the extension is to load the Test-Loader program (and once that is created it can be reused as is until changes are done in the tests). This allows us to generate the main program to run the test to integrate it with a CI.

This new version does not add any functionality, it provides the existing functionality in a different way.
Also the structures of the SDTs was simplified a little bit.
