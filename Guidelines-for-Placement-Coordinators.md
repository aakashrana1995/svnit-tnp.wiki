This document contains guidelines for coordinators on operating the [TnP website](http://tnpnitsurat.me). They can perform five major functions.

## 1. Adding a New Job
Whenever the coordinators receive an email from T&P Cell about a new job, one of the coordinators from the eligible branches must take the responsibility of adding the company details to the website. To do that log on to the website and click on 'Add Company'.  
Follow these recommendations to do it the right way:

### (i) Company Information
* **Company Name:** Name of the company. Quite self-explanatory. Make sure to select the name from auto-complete suggestions itself, if available.
* **Crpdate:** Campus Recruitment Date. Enter if available, can be left blank if not.  
The 'More Details' section can be left blank if those details are available as attachments.

### (ii) Job Information
* **Hiring For:** Whether the company is hiring for Full-Time or Internship positions. You need to add both separately if the company is hiring for both. In most cases, it will be Full Time, hence it is selected by default.  

* **Batch Year:** College pass out year for which the job is eligible. The default value will be populated for the current final year batch. If you select Internship in the previous field, the batch field will automatically be changed to the appropriate value for the third year batch.

* **Job Profile:** Try to fill this field from auto-complete suggestions. If there is no appropriate suggestion, fill the exact job profile as given by the company and it will start showing in auto-suggestions in future.
Enter the following job profiles in special cases:-
    * **'Multiple Profiles':** If the company is hiring for more than one profiles. But in this case, you need to list them in the Job Description area.
    * **'Job Profile Attached':** If the exact job profile is not available but some vague description is available. Attach the relevant document sent by the company.
    * **'Profile Not Available':** Only if there is no information related to the job profiles at all.

* **CTC Unit:** Salary can take one of these three units: lacs per annum (_lpa_), per month (_pm_) or per annum (_pa_). Select _pa_ if the company provided annual salary up to the last specific digit (e.g. 617310 _pa_), _lpa_ when the salary is specified up to thousands (e.g. 5.50 _lpa_) and _pm_ when the company is offering internship (e.g. 20000 _pm_).  

* **CTC | Stipend:** If a single value is provided by the company as CTC, then just add that value.  
If the company has provided salary details as a range (e.g. 7-9 _lpa_), add CTC as the lower bound value (7 _lpa_). Also, in the 'CTC Details' field, explicitly mention that the salary is in 7-9 _lpa_ range.  
If the company has provided salary details as a summation (e.g. 5.5 _lpa_ + 50000 joining bonus), do the summation and add that as CTC value (6 _lpa_). Explain this in the 'CTC Details' field too.  

* **Job Type:** Select the best possible option from the dropdown. e.g. A company of health tech sector coming for a Software Developer role will be selected as 'Software/IT'. If there is no matching Job Types, new Job Types can be added by coordinators from the admin site. 

* **Job Category** Usually, it would be quite clear from the CTC. If it isn't, ask ma'am which category it should fall in. Leave it blank if and if only if there's a lot of confusion and the CTC lies on the border.  

* **Eligibility Criteria:** This will be provided by the company e.g. CGPA criteria, 10th and 12th score, etc.  

* **CTC Details | Breakup:** Enter details if provided, otherwise can be left empty.  
If CTC is given as a range or is not clear in any other way, make sure you make it clear by mentioning it in this text-field.  

* **Eligible Branches:** Most important field. Only the branches selected here will see this company on their home page. Coordinators can also select all branches of BTech or MTech or MSc at once. Usually required in non-core companies.

* **Selection Procedure:** Will be provided by most of the companies. Select all the fields that match. If the company has a new selection procedure which is not found here, add it from admin site. You should leave the field blank if and only if nothing is provided by the company.

* **Bond Details:** Number of years of bond. If there is no bond, leave it blank; _do not_ type 'N/A'.  

* **Expected Number of Selections:** Enter if available, else leave it blank.  

* **Job Locations:** Enter if provided by the company, else leave it blank. You can add multiple locations by clicking on the plus icon.

* **Company Specific Notifications:** This field is for informing students about special conditions put by the visiting company, if any. e.g. Once the Mechanical Engineering students were placed in Automobile companies, they weren't allowed to apply to any other company. Oracle placed students were also not allowed in a similar way. Such types of notifications can be put here.

* **Resumes Required?** Tick this if the company has asked for resumes. Students will see a special notification on the company page asking them to upload/update it before applying.  

* **Attachments:** You can add multiple attachments sent by the company. Press Ctrl while selecting more than one file. Instead of copying company and job details into this form, upload the attachment here and mention in 'About Company' that those details are uploaded as attachments.  
If a company's details are available in the mail text itself, don't copy-paste those into this form. Instead, go to the print mail option and print the mail as PDF. Now, upload this PDF as an attachment. Please give suggestions if you have better ideas for this!

### (iii) Consent Information
* **Consent Deadline:** Date and time for consent deadline. Students won't be able to apply consent for the company after this date-time.
* **Slack Time:** If the consent deadline is 09:00 AM and slack time is 2 hours, then students will be able to apply till 11:00 AM, but the deadline displayed will still be 09:00 AM. For your friends who are always late to the party! 
* **Consent Format:** If nothing is mentioned, keep the default format. If the company has asked for a specific format, then change it. Pick required fields from those available on the right-hand side list and drag and drop it in the required positions on the left-hand side list. If required, add the constant fields like Branch name or College name manually after exporting.  

* **CGPA fields:** They have negative values to support MTech and MSc along with BTech. The 6th semester in BTech is equivalent to 8th sem in MSc and 2nd semester in MTech. But they are common if counted backwards. Semester 3rd from last is 6th sem in BTech (8,7,6), 8th for MSc (10,9,8) and 2nd for MTech (4,3,2). Hence, choose the appropriate negative value accordingly. CGPA Upto semester [-3] selects all CGPAs of semester 1-6 for BTech and equivalently for MSc and MTech. CGPA Of semester [-3] selects only 6th semester's CGPA of BTech and equivalently for MSc and MTech.

And that's how you add a company, fellas!


## 2. Viewing Merit List
* Coordinators can view all the students registered on this website from their batch (2018) and branch. Check this list to see who all have already created an account and who is left. 

## 3. Exporting Consent Sheet
* A CSV File (editable in Excel) which contains the data of the students who applied for a particular company are exported by clicking on the 'Export Consent' button. The sheet will be in the format selected while adding the company. This button can be found on the company's page itself.

## 4. Exporting Resumes
* A compressed zip file of the resumes of students who applied for a particular company can be exported by clicking on the 'Export Resumes' button. This button can be found on the company's page itself.

## 5. Admin Access
* Coordinators also have admin access to the site with permissions to edit a few models of this site. Company details can be updated only from the admin site as of now. More on this will be updated later!