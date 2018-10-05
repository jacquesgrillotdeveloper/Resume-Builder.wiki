# Object Schema
The Resume Builder App leverages standard and custom objects.
## Standard Objects
* Account object - Stores Organization information for Employers and Educational institutions (2 record types).
    * No Custom Fields were created.
    * 2 Record Types were created.
        * Education Organization - Organization that provides educational experience.
        * Professional Organization - Organizations that act as Employers and Professional Development providers.
    * A Page Layout (Account-Resume Builder) is to be associated to the above record types. The page only displays the fields needed for the Resume Builder app to work properly.
* Contact object - Main record for whom the Resume is for.
    * 4 Custom fields were created:
        * Certification Validation (Certification_Validation__c) - The Certification validation link.
        * LinkedIn Profile (LinkedIn_Profile__c) - URL for Contact's LinkedIn Profile.
        * Personal Website (Personal_Website__c) - URL for Contact's personal website.
        * Trailhead Profile (Trailhead_Profile__c) - URL for Contact's Trailhead Profile.
    * "Resume" contact record type - Contact record for a Resume.
    * A Page Layout (Contact-Contact-Resume Layout) is to be associated to the above record types. The layout includes the custom fields and all fields used by the Resume Builder App.
## Custom Objects
* Resume Object - Main object for Resume record. Child of Contact record. Lookup relationship used in order to expose Resume to an external page. Master of Achievement, Experience, and Tech Skills objects.
    * The Standard Name field is for labeling the Resume record. 
    * 3 Custom Fields were created.
        * Active - Boolean field to flag whether the resume is active. If unchecked, the Visualforce resume's will not render.
        * Contact - Lookup field to the Contact Object. This relates the resume so that the contact info can be populated on Resume pages.
        * Summary - Rich-Text field summarizes the Resume, such as highlighting accomplishments and experiences.
    * A page layout displays all need fields and related objects. THe layout also has 2 weblinks, which are URL links to internal pages of the resume. These URLs are not externally facing.
    * A compact layout was created for the Lightning App to highlight the Contact, and if the Resume is Active. 
* Achievement object - Achievements including certifications and accomplishments.
    * The Standard Name field is for labeling the Achievement record. 
    * 4 Custom Fields were created.
        * Completion Date (Completion_Date__c - REQUIRED) - Date field for documenting when the Achievement was completed.
        * Resume (Resume__c) - Master relationship to Resume object.
        * Sort Order (Sort_Order__c) - Order in which the user wants the achievements sorted.
        * Subtitle (Subtitle__c) - Captures the venue and location text.
    * 2 Record Types were created:
        * Accomplishment - Accomplishment achieved.
        * Certification - Certification achieved.
    * The Achievement page layout supports both record types since there is no real difference in data, they are just represented on 2 different parts of the Resume.
* Experience object - Stores Education, Professional, and Professional Development (training) information. Standard Name field (Experience Number) is an Auto-number field.
    * 13 Custom Fields were created.
        * Completion Date (Completion_Date_Text__c) - Formula field to display Date of Experience record completion in Month Year format.
        * Completion Date (Completion_Date__c) - Date of experience completion.
        * Course Name (Course_Name__c) - Professional Development course name.
        * Current Position (Current_Position__c) - Flags whether the Professional experience record is currently occurring.
        * Degree Earned (Degree_Earned__c) - Degree earned from experience.
        * Description (Description__c) - Rich-Text field contains the details on the experience.
        * End Date (End_Date__c) - End Date of the experience.
        * Tenure (Experience_Span__c) - Formula field calculates the date range for an experience and returns it in Month (text) Year format.
        * Job Title (Job_Title__c) - Job title held for experience.
        * Location (Location__c) - Experience location.
        * Organization (Organization__c) - Lookup to the Account record for the Experience.
        * Resume (Resume__c) - Master lookup to the Resume record.
        * Start Date (Start_Date__c) - Start date of the experience.
    * 3 Record Types were created:
        * Educational - Educational Experience.
        * Professional - Professional Experience.
        * Professional Development - Professional training experience.
    * 3 Page Layouts:
        * Educational Layout - for the Educational record type.
        * Professional Layout - for the Professional record type.
        * Professional Development Layout - for the Professional Development record type.
    * 1 Validation Rule:
        * Active_position_should_not_have_end_date - The experience cannot be a current position and have an end date.			
* Technical Skills object - listing of technical skills.
    * The standard Name field is for naming the set of Skills.
    * 3 Custom Fields:
        * Resume (Resume__c) - Master lookup to the Resume.
        * Skills List (Skills_List__c) - List of skills.
        * Sort Order (Sort_Order__c) - Order in which the user wants the Technical Skills sorted.
    * Default Record Type and Page layout used.
# Design Notes and Limitations
* Sites cannot be packaged. Instead a document that is part of the Application outlines the setup. Also included in this Wiki.
* Resume looks up to Contact rather than a Master-Detail relationship because of issues encountered with SFDX and M-D relationships. There were also some issues using Sites and it was just easier to keep this relationship. 