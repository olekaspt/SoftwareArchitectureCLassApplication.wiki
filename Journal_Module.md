The Journal Module provides a service that addresses the need of how can we record Macros\Journals of a workflow in our application, that will generate a file that can be used to run the same scenario.

Two examples to bring to mind:
* The ability to generate a Macro in Microsoft Office [Creating a Macro in Excel](https://support.microsoft.com/en-us/office/quick-start-create-a-macro-741130ca-080d-49f5-9471-1e5fb3d581a8)
* The ability to create a journal file in NX [Create a Journal File in NX](https://blogs.sw.siemens.com/nx-manufacturing/learn-to-use-journal-files-in-nx/)

Both of these pieces of software have ways for the customer to quickly generate an automation program that can be used by the customer in their automation workflows.  So that is one of our goals.

Our second goal this module provides for us, is that what interactions the User runs interactively also executes the same workflow using the Automation API. That is in looking at the picture below, the calls that Automation API calls into the Journaling layer, is the same calls the UI code calls into the Journaling layer.  And ultimately both code pathways call the same Application code.  This avoids code duplication (and eventual drift) of having the UI code pathway and the Automation API call different methodology.

![](https://github.com/olekaspt/SoftwareArchitectureCLassApplication/blob/main/documentation_markdown/JournalLibraryStructure.png)

To see this concept in action, you will want to first start off with file UI.cpp.  Int the method UI::StartGUILoop, you will want to define the workflow to run to be the one that goes into PerformSampleJournalingPartsOps.

This method (a snapshot of what taken so this may have changed with further additions).


		// This is just mimic'ing a simple CAD workflow.
		// We are going to pretend the user makes  part, makes a widget feature, saves the part,
		// and then exits.  And this will stop the GUI loop and lead to exit on main

		//Setup Journaling File
		SetJournalingLangauge(JournalingLanguage::CPP);
		StartJournaling(BasePath() +"\\JournaledCPPFileProject\\SampleJournal.txt");


		Application::PartFile* partFile = MakePartUI("d:\\workdir\\someDir\\SomeName.part");
		AddWidgetFeatureToPartUI(partFile, true, 10);
		SavePartUI(partFile);

		Application::PartFile* partFile2 = OpenPartUI(BasePath() + "\\SampleVersionUp.prt");

		SavePartUI(partFile2);

		//End Journaling
		EndJournaling();



