
# Automation Tools

The repository includes **Automation tools** [folder](https://github.com/DataChant/PowerBI-Visuals-AppSource/tree/main/Automation%20tools) where you can find automations that can help you govern Power BI Custom Visuals.
## Power BI Custom Visuals Downloads.xlsm - Learn more about it [here](https://datachant.com/2024/01/21/power-bi-custom-visuals-downloads/). 
## downloadContent.py

The [downloadContent.py](https://github.com/DataChant/PowerBI-Visuals-AppSource/blob/main/Automation%20tools/downloadContent.py) Python script uses the Visual Summary CSV file to download new versions of visuals that are not located in the repo. Then, it downloads their sample reports and thumbnails, and moves visuals to their corresponding folders based on their new status:

- Newly-certified visuals move to the [certified folder](https://github.com/DataChant/PowerBI-Visuals-AppSource/tree/main/Certified).
- Previously-certified visuals that are no longer certified move to the [Uncertified folder](https://github.com/DataChant/PowerBI-Visuals-AppSource/tree/main/Uncertified).
- Visuals that are no longer available on AppSource move to the [Unlisted folder](https://github.com/DataChant/PowerBI-Visuals-AppSource/tree/main/Unlisted).

## How to run the script

1. In VS Code, clone the GitHub repo using this link: https://github.com/DataChant/PowerBI-Visuals-AppSource.git  
2. If this is not your first time using the repo in VS Code, make sure you pull the latest changes  
3. In VS Code, open `downloadContent.py` and run it  

## SummarizeChangesCustomVisuals.py

The [SummarizeChangesCustomVisuals.py](https://github.com/DataChant/PowerBI-Visuals-AppSource/blob/main/Automation%20tools/SummarizeChangesCustomVisuals.py) script compares two snapshots of the custom visuals on AppSource and generates a summary of the changes between the two snapshots. The output is stored in the root folder as `visual_summary_diff.md` (see example [here](https://github.com/DataChant/PowerBI-Visuals-AppSource/blob/main/visual_summary_diff.md)).

![Visual summary diff example](https://datachant.com/wp-content/uploads/2025/07/image-15.png)

## How to run the script

1. If this is the first time using [PowerBI-Visuals-AppSource](https://github.com/DataChant/PowerBI-Visuals-AppSource), make sure you already performed steps 1–2 in the previous section.  
2. In `SummarizeChangesCustomVisuals.py`, you can select the snapshots to compare by entering the desired dates in:
   - `LATEST_COMMIT_DATE`
   - `PREVIOUS_COMMIT_DATE`
3. Run or debug the file.  
4. The differences between the two snapshots are described in _**visual_summary_diff.md**_ in the main folder.  
5. Right-click on _**visual_summary_diff.md**_ and select **Open Preview** in VS Code to view the changes between commits.  


