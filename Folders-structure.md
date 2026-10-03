In the **Code** tab of this repository, you can find the following folders:

* **All Visuals**: This folder includes all the Power BI custom visual files that were available on Microsoft Marketplace at any point of time since Jan 2024. Visuals that were removed from Microsoft Marketplace can be found in this folder as well.

* **All Listed**: This folder includes all the Power BI custom visual files that are available on Microsoft Marketplace on the date we committed the files.

* **Certified**: A subset of **All Visuals** folder with certified Custom Visuals (Learn more about certified visuals [here](https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-faq#certified-power-bi-visuals)).

* **Uncertified**: A subset of **All Visuals** folder with all uncertified custom visuals that are available on Microsoft Marketplace.

* **Unlisted**: Power BI custom visuals that at some point were available on Microsoft Marketplace, but are no longer available. We recommend that you follow Microsoft's guidance if you use unlisted visuals.

* **Extracted**: This folder is for Power BI Admins and Security analysts to scan the content that was extracted from .pbiviz files and approve them for use in their organization. The extracted content of each visual is located in a sub folder that is named by the visual GUID and version number. Each visual's sub folder includes:
>* cleaned.json: This is the primary json file of the custom visual. It stores the custom visual's properties. We removed the Javascript and CSS content from the json to allow you to easily read the content in a Json reader. 
>* internal.js: This is the primary JS file of the custom visual, and can be your primary focus to scan for vulnerabilities.
>* package.json: This is the original package.json found in the .pbviz file. It contains meta-data on the visual.
>* visual.css: This is the CSS file that was embedded in the original json. 
>* externalJS.txt (Optional): This is a list of the external JS files that are used by the visual. You can find a reference to them in the internal.js code.

In each of the folders above, you can find the following subfolders:
* **Images**: If you are a Power BI administrator, you can import the thumbnails of the custom visuals from this folder into your Organizational Visuals on Power BI. Learn more [here](https://learn.microsoft.com/en-us/power-bi/developer/visuals/power-bi-custom-visuals-organization).

* **PBIVIZ with versions**: This is where the pbiviz files are stored. These files include the custom visual version in the filename. You can import them into a Power BI report using Power BI Desktop or as a Power BI administrator, you can import the .pbiviz files into Power BI Organizational Visuals, so all your Power BI users will be able to access these visuals. Over time, you can find in this folder multiple versions of the same custom visual. We will append new versions to this subfolder.

* **PBIVIZ**: This is where the pbiviz files are stored. These files don't include the custom visual version in the filename. You can import them into a Power BI report using Power BI Desktop or as a Power BI administrator, you can import the .pbiviz files into Power BI Organizational Visuals, so all your Power BI users will be able to access these visuals. When we update this subfolder, newer versions of the .pbiviz files will replace the older versions.

* **PBIVIZ with guid**: Each visual file under **PBIVIZ** is available in this subfolder with the visual GUID as the filename. The visual GUID is the official unique identifier that Microsoft use for custom visuals. You can use the GUID to match between visuals in your reports and the files in this repository. The Visual GUID of each visual is included in the Visuals Summary.csv and .md files under the root folder of this repo.

* **PBIX**: This is where we store the Power BI report files that include a sample report with the relevant custom visual. It is used for learning purposes.

The repository also holds two folders that contain no visuals:

* **app**: The source of the [Custom Visuals Marketplace](https://datachant.github.io/PowerBI-Visuals-Marketplace/) website, which ranks and explores the visuals listed on Microsoft Marketplace. The website is built with [Rayfin](https://learn.microsoft.com/en-us/javascript/api/fabric-apps-sdk-javascript/rayfin-overview), and the [Running the website and publishing it as a Fabric app](https://github.com/DataChant/PowerBI-Visuals-Marketplace/wiki/Running-the-website-and-publishing-it-as-a-Fabric-app) page explains how to download only this folder, how to run the website on a computer and how to publish a copy as a Fabric app.

* **Automation tools**: The scripts that refresh this repository every day. The [Automation Tools](https://github.com/DataChant/PowerBI-Visuals-Marketplace/wiki/Automation-Tools) page describes each of them.
