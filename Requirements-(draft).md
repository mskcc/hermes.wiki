# SEQOSYSTEM
## Questions
* What sort of information would we want to pull from DMP — can we get everything we need with just an MRN, will we have to filter/search through that information?
   - We should be able to get all things we need via MRN. 
* How soon will LIMS push updates to Voyager?
   - I am not sure what Updates we are referring to here.
* What fields will individuals typically filter/search though?
   - Date sample entered the system
   - CMO Sample ID
   - CMO Patient ID
   - MRN (For PM and people who have permissions)
   - CANCER TYPE (Oncotree Code [http://oncotree.mskcc.org/#/home])
   - DMP ID (when available, can be multiple)
   - Related CMO Sample IDs (Additional CMO Sample Ids associated with same MRN)
   - Project ID

* What fields do you want to display in the sample table?
   - It can be the same as above with addition of Sample Status. 
## Non-functional Requirements
* Dockerized
* Data model should not include any ACCESS-specific features
* Sample tracking should be built separately from Voyager integration
## Data I/O
* Access Sample Tracker integration
	* Pull MRN, project name, project status, 2D Barcode, potentially some other identifying information like study code
* Enterprise JIRA Integration
	* Create a story for each sample
		* Store QC notes
		* Status can be one of PASSED/FAILED
	* _future_ do this on a project-level
* Voyager Integration
	* Changes to existing samples in LIMS must update Voyager
	* Updates sample run status from Voyager
		* Includes any errors that may have occurred
	* Pulls sample file information from Voyager
## Data Model
* Sample
	* MRN (may be associated with many samples)
	* Some unique identifier to tie to Shalabh’s Access Tracker (2d Barcode?)
	* Voyager reference key
		* Workflow status (where in the process)
		* Time it took for workflow to complete
	* Project/pool
	* Only some fields from LIMS are editable, but we’re going to store the entire metadata.
* Tag samples
* History of views/edits
* User
	* Name
	* E-mail
	* Role
	* ACL

## Interface
* An uploading interface for PI's to upload information, which goes to the holding area.
* A data check interface for PM's to review the uploaded information, modify as required and do the upload of the data from holding area to the database
* A data review interface for PMs to modify/upload information to different parts of the database.
* Table view of samples, collapsible by project/pool.
	* Fields include:
		* MRN, Each Workflow and whether its status, Project/Pool name, Project Status
	* Sortable/filterable
* We may want some way to hide PII for demo purposes
* Aggregate/dashboard view (may be done through metabase)
	* Number of samples sequenced
	* Distribution of tumor types
	* Histogram of DNA inputs sequenced and whether they passed or failed
	* Number of passes/fails based on ACCESS QC and IGO QC