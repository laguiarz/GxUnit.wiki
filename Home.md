Welcome to the GxUnit_3.0 wiki!

This is a community project to get GxUnit to mass-usage :).

GXUnit has been working for a while and here is all its history (you can check the discontinued [blog](http://gxunit.blogspot.com.uy/) and [forum](https://groups.google.com/forum/#!forum/proyectogxunit) ). The idea is to build on top of the existing work and refactor it a little to achieve the following goals:

1) A tool that is easy to install and an individual decision to use it or not (meaning: if one developer in a team uses the tool, we don't need everybody and GxServer to install the extension - they would if they want to generate or execute tests - ) only.

2) A that generates an output that can be shared in the CI (with the goal of passing unit-tests part of the "successful-build" criteria)

You are more than welcome to join the effort! :).

For now i'm concentrating in:
- Remove the "Result" from GxUnit and just generating an output file (this is done!)
- Format the output so that it is compatible with Cruise-Control (this is the next step!)
- Clean-Code it and convert the spanish part to english - as currently we have a little bit of both (this is an undergoing process).

I would also like to add this to its own CI process that adds quality checks (i.e. like SonarQube) and generates the different builds for the different GeneXus versions. If you can help with this it would be really appreciated! :)

