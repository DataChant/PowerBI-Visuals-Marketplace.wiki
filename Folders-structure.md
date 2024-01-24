In the **Code** tab of this repository, you can find the following folders:

* **All Visuals**: This folder includes all the Power BI custom visual files from Microsoft AppSource since the last export.
* **Certified**: A subset of **All Visuals** folder with certified Custom Visuals (Learn more about certified visuals [here](https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-faq#certified-power-bi-visuals)).
* **Uncertified**: A subset of **All Visuals** folder with all uncertified custom visuals that are available in AppSource.
* **Unlisted**: Power BI custom visuals that at some point were available on AppSource, but are no longer available. We recommend that you follow Microsoft's guidance if you use unlisted visuals.

In each of the folders above, you can find the following subfolders:
* **Images**: If you are a Power BI administrator, you can import the thumbnails of the custom visuals from this folder into your Organizational Visuals on Power BI. Learn more [here](https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-organization).

* **PBIVIZ with versions**: This is where the pbiviz files are stored. These files include the custom visual version in the filename. You can import them into a Power BI report using Power BI Desktop or as a Power BI administrator, you can import the .pbiviz files into Power BI Organizational Visuals, so all your Power BI users will be able to access these visuals. Over time, you can find in this folder multiple versions of the same custom visual. We will append new versions to this subfolder.

* **PBIVIZ**: This is where the pbiviz files are stored. These files don't include the custom visual version in the filename. You can import them into a Power BI report using Power BI Desktop or as a Power BI administrator, you can import the .pbiviz files into Power BI Organizational Visuals, so all your Power BI users will be able to access these visuals. When we update this subfolder, newer versions of the .pbiviz files will replace the older versions.

* **PBIVIZ with guid**: Each visual file under **PBIVIZ** is available in this subfolder with the visual GUID as the filename. The visual GUID is the official unique identifier that Microsoft use for custom visuals. You can use the GUID to match between visuals in your reports and the files in this repository. The Visual GUID of each visual is included in the Visuals Summary.csv and .md files under the root folder of this repo.

* **PBIX**: This is where we store the Power BI report files that include a sample report with the relevant custom visual. It is used for learning purposes.

The repository includes a new **Automation tools** [folder](https://github.com/DataChant/PowerBI-Visuals-AppSource/tree/main/Automation%20tools) where you can find automations that can help you govern Power BI Custom Visuals. We currently share one tool:
* Power Bi Custom Visuals Downloads.xlsm - Learn more about it [here](https://datachant.com/2024/01/21/power-bi-custom-visuals-downloads/). 


