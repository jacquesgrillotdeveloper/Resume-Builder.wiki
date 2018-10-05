# Programmatic Artifacts
## Bundled Packages
* VisualStrap - This Bootstrap app is bundled into the app to improve Visualforce and PDF formatting. This is the unmanaged package version.
## Apex Classes
* ResumeControllerExtension - allows for custom lists for the Resume visualforce pages.
* ResumeControllerExtensionTest - Test class for the ResumeControllerExtension
* ResumeTestDataFactory - Test Data Factory for the ResumeControllerExtensionTest
## Content Assets
* Resume Builder App icon - Custom icon for the Resume Builder app
## Visualforce Pages
* PublicResumePage - Vf page intended to be public facing. This page does not expose direct contact information. Page is accessible internally. 
NOTE: This page does not render with SLDS externally. It is not recommended for use with a Sites.com site.
* PublicResumePageVs - Vf page is intended to be public facing. This page does not expose direct contact information. This page is styled using Visualstrap and should be used with the Sites.com site.
* ResumeHelpPage - App help page accessible through lightning utility bar.
* ResumePage - Vf page that is internally facing. Renders with SLDS, can be exported if PDF is not desirable. Can be accessed via link on Resume record.
* ResumePagePDF - Vf Page that is displayed on the Lightning Page for the Resume Builder app. Resume is rendered as a PDF with Visualstrap design styling.
* ResumePagePdfCss - Vf page that can be used in lieu of Visualstrap styled page. User would have to tweak CSS to get desired output.
NOTE: Please let me know if you wish for me to test and apply your styling for future releases.
* ResumeSiteHelpPage - App help page to set up Sites.com site. Page is accessible via Help in the Lightning Utility bar.
