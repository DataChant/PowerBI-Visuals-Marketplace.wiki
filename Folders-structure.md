In the **Code** tab of this repository, you can find the following folders:

* **All Visuals**: This folder includes all the Power BI custom visual files from Microsoft AppSource that were available at the date of the last export.
* **Certified**: A subset of the folder above with certified Custom Visuals (Learn more about certified visuals [here](https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-faq#certified-power-bi-visuals)).
* **Uncertified**: A subset of the first folder with all uncertified custom visuals that are available in AppSource.

In **All Visuals** folder, you can find the following subfolders:
* **Images**: If you are a Power BI administrator, you can import the thumbnails of the custom visuals from this folder into your Organizational Visuals on Power BI. Learn more [here](https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-organization).

* **PBIVIZ with versions**: This is where the pbiviz files are stored. These files include the custom visual version in the filename. You can import them into a Power BI report using Power BI Desktop or as a Power BI administrator, you can import the .pbiviz files into Power BI Organizational Visuals, so all your Power BI users will be able to access these visuals. Over time, you can find in this folder multiple versions of the same custom visual. We will append new versions to this subfolder.

* **PBIVIZ**: This is where the pbiviz files are stored. These files don't include the custom visual version in the filename. You can import them into a Power BI report using Power BI Desktop or as a Power BI administrator, you can import the .pbiviz files into Power BI Organizational Visuals, so all your Power BI users will be able to access these visuals. When we update this subfolder, newer versions of the .pbiviz files will replace the older versions.

* **PBIX**: This is where we store the Power BI report files that include a sample report with the relevant custom visual. It is used for learning purposes.

In **Certified** and **Uncertified** folders you can find the **PBIVIZ** and **PBIX** subfolders (**Images** and **PBIVIZ with versions** subfolders are included only in **All Visuals** which is the superset of **Certified** and **Uncertified**.



