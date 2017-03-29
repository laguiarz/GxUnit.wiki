Functionality to see results within GeneXus was added (or better said Recovered :)) but the idea is that the visualization is the same that is done from the CI tool (the result xml file is transformed by an xsl the same way in both places).
The viewer in GeneXus is far from optimal as when restricted within a tool-window there's not a lot of space to look around, still it was the easiest implementation (ideal would be to have two tool-widows .. once to select the tests that can be anchored on a side and one to display the results that could be anchored in the main-space). But as a first approach this provides a way to see results.

I started a trello board https://trello.com/b/hhhOrlp8/gxunit3 to keep track of ideas/functionalities that are needed. Staring by recovering some functionality available in GxUnit2 (i.e. the code-snippets that were generated on run-time for the test-cases) and also the ability to create the MSBuild tasks. 

At this point I think the next step will be focusing on the integration with CI (CCNet for now).
