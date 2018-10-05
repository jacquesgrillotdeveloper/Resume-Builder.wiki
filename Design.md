# Object Schema
The Resume Builder App leverages standard and custom objects.
## Standard Objects
* Account object - Stores Organization information for Employers and Educational institutions (2 record types).
    * No Custom Fields were created.
    * 2 Record Types were created.
* Contact object - Main record for which the Resume is for.
## Custom Objects
* Resume Object - Main object for Resume record. Child of Contact record. Lookup relationship used in order to expose resume to an external page. Master of Achievement, Experience, and Tech Skills objects.
* Achievement object - Stores Certifications and Achievements (2 record types).
* Experience object - Stores Education, Professional, and Professional Development (training) information (3 record types).
* Technical Skills object - listing of technical skills.