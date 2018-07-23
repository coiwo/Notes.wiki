For each new release, check in each module, modify the test suite file to a simple one to run a smoke test make sure the test can run. To do so, take module kencast.test.cinima.cms.dcp for example:
If the web driver not able to run properly. Google the error message for troubleshooting. Most likely need to update the web driver and other versions. Do it in the pom.xml at the root of the project. In this case, update it under KenCastGuiAutomationTest
If web driver can run properly, configure the data provider to link to the right data provider for the new release.
change back the suiteXmlFile to the test suite you want to run the test. 
About the UI automation test integration with Jenkins and testLink, I will write seperately in the CI part.