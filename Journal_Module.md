# Journal Module
The Journal Module provides a service that addresses the need of how can we record Macros\Journals of a workflow in our application, that will generate a file that can be used to run the same scenario.

Two examples to bring to mind:
* The ability to generate a Macro in Microsoft Office [Creating a Macro in Excel](https://support.microsoft.com/en-us/office/quick-start-create-a-macro-741130ca-080d-49f5-9471-1e5fb3d581a8)
* The ability to create a journal file in NX [Create a Journal File in NX](https://blogs.sw.siemens.com/nx-manufacturing/learn-to-use-journal-files-in-nx/)

## Overview of Module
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


There are three main parts this:
* The first part is the setup and starting journaling.  
* The application code calling into functionality that will be journaled,
* The end of the journal call.

This will generate a journal file with an extension of .txt file, so we will not introduce compile errors into the building of the solution. As not all parameter types will journal correctly as they are not all implemented.  This is in fact a classroom excercise for my class, so the solution will need to be provided by you.

The journaled file (and edited cpp file) can be found in JournaledCPPFileProject project.  This is setup to be built as stand-alone executable to excercise the Automation API.  With the idea the student\user can journal a workflow, generate the journal, and then copy the contents into a SampleJournal.cpp, build it, and then run the same workflow as a executable.  Please note, out of the box (OOB) the call to MakeWidgetFeature will not have any parameters as that is the excercise for the students to complete.  


		#include <iostream>
		#include "..\AutomationBinding\AutomationAPI_Session.h"
		#include "..\AutomationBinding\AutomationAPI_Part.h"

		int main()
		{
		    std::cout << "Hello World!\n";
		    AutomationAPI::Session* mySession = AutomationAPI::Session::GetSession();
		    AutomationAPI::Part * Part1 = mySession->MakePart("d:\\workdir\\someDir\\SomeName.part");
		    Part1->MakeWidgetFeature(true,10);
		    Part1->Save();
		    AutomationAPI::Part * Part2 = mySession->OpenPart("C:\\Users\\polek\\source\\repos\\AutomationAPI_pt2\\SampleVersionUp.prt");
		    Part2->Save();
		}

The Automation API will be discussed in more detail [[Automation API|Automation_API_Module]].  But suffice it to say for this module, the Automation API and UI API both will call into the same layer.

		Application::PartFile* MakePartUI(std::string s)
		{
			std::cout << "MakePartUI was called with args " << s << std::endl;
			return Journaling_Session_MakePart(s);
		}

		AutomationAPI::Part* AutomationAPI::Session::MakePart(std::string partFilePath)
		{
			Application::PartFile * partFile =  Journaling_Session_MakePart(partFilePath);
			int guid = partFile->GetGuid();
			return AutomationAPI::Part::CreatePart(guid);
		}


## Start and Stop Journaling
This consists of API following method that are externally available.
* extern JOURNALING_API void SetJournalingLangauge(JournalingLanguage jnlLang);
* extern JOURNALING_API JournalingLanguage GetJournalingLangauge();
* extern JOURNALING_API void StartJournaling(std::string jnlFile);
* extern JOURNALING_API void EndJournaling();
* extern JOURNALING_API bool IsJournaling();

These allow APIs outside of Journaling module to determine when to start journaling, what language to journal in, when to stop journaling, and then some query methods if we are journaling and what language.

This layer allows interaction with the class that is controls the writing to journal file, which is the JournalFile class.  This is the class that is responsible for writing to the Journal files, and specifically the calls for each method call to be journaled.

## Journaling Calls

It is first worth looking a sample Journaling function call. The naming syntax is Journaling_<Automation API Class method is being called on>_<Automation APIMethod Name>.  Below we can see we are going to journal a call for Session::MakePart.

		Application::PartFile* Journaling_Session_MakePart(std::string partFilePath)
		{
			//If Journaling write the thing things
			if (IsJournaling())
			{
				JournalStartCall("MakePart", CannedGlobals::SESSION);
				JournalStringInParam(partFilePath, "partFilePath");
			}
			Application::PartFile* retVal = nullptr;
			retVal = Application::PartFile::CreatePartFile(partFilePath);

			if (IsJournaling())
			{
				JournalReturnClass(retVal, "AutomationAPI::Part", "Part");
				JournalEndCall();
			}

			return retVal;

		}


		void Journaling_Part_Save(Application::PartFile* partFile)
		{
			//If Journaling write the thing things
			if (IsJournaling())
			{
				JournalStartCall("Save", partFile);
			}
			partFile->SavePart();
			if (IsJournaling())
			{
				JournalEndCall();
			}
		}

The first thing to note, is if IsJournaling returns false, we just directly call the Application layers API to create the part.  It is only when IsJournaling is true do we setup the call to be journaled.  

The call is setup by calling JournalStartCall, which requires the Method name and the underlying application object we will be working with.  And the we will journal in the parameters.  We make the application call, and then we would journal the output and return paramters.

The JournalStartCall call takes in a GuidObject pointer or Enum representing a canned context.  For example the Session object, we don't need to do look up on that, as we expect the Automation user to only be allowed to ever get one (singleton).  And then we call our helper functions to help journal our parameters.  And then the JournalEndCall will process the data accumulated and flush that out the journal file.

![](https://github.com/olekaspt/SoftwareArchitectureCLassApplication/blob/main/documentation_markdown/SeqDiagramJournaling.png)

The above Sequence diagram (well psuedo sequence diagram) gives an idea of flow calls to journal out correctly.  

Journaling basic types (ints, doubles, booleans) is pretty straightforward and can be best seen by placing breakpoints and stepping over the code in the JournalCallParamX classes.

However, what is not as obvious is how we journal class objects.  Specifically, when we are making a call on a object (for example Part::Save) or when we want to pass in a class as an argument.  This will be discussed in the following section.

## The Object out of Thin Air Problem

NIY

# Future Work
* The Journaling layer is not very stable in regards to application errors.  If an exception is thrown while we are journaling, we will be in unpredictable state.  As JournalEndCall may not have happened yet.
* More work would need to be done to make the journaling in other languages realized.  Hooks were left to lead for future work (or project) ideas for students.
* Journaling of output paramters
* Journaling of Arrays\vectors
* Introduction of more CannedContext concepts such as ActiveWorkPart
