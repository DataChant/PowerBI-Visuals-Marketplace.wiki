
# Automation Tools

The repository includes **Automation tools** [folder](https://github.com/DataChant/PowerBI-Visuals-Marketplace/tree/main/Automation%20tools) where you can find automations that can help you govern Power BI Custom Visuals.

## The daily refresh

Every day at 23:00 UTC, the [Refresh All](https://github.com/DataChant/PowerBI-Visuals-Marketplace/blob/main/.github/workflows/refresh-all.yml) workflow runs `DownloadMetadata.py` and `DownloadVisuals.py` and commits what changed. When the catalog changed, it also runs `SummarizeDiff.py`, posts the result as the daily change report in [Announcements](https://github.com/DataChant/PowerBI-Visuals-Marketplace/discussions/categories/announcements), and runs `AnalyzeLeaderboard.py` to update `leaderboard_data.csv`. When the refresh succeeds, the [Custom Visuals Marketplace](https://datachant.github.io/PowerBI-Visuals-Marketplace/) website is rebuilt from the new data.

## Power BI Custom Visuals Downloads.xlsm

An Excel macro-enabled workbook that downloads the current snapshot of the custom visuals from Microsoft Marketplace in bulk. Learn more about it [here](https://datachant.com/2024/01/21/power-bi-custom-visuals-downloads/).

## DownloadMetadata.py

The [DownloadMetadata.py](https://github.com/DataChant/PowerBI-Visuals-Marketplace/blob/main/Automation%20tools/DownloadMetadata.py) Python script downloads the latest metadata of the Power BI custom visuals on Microsoft Marketplace, and writes `Custom Visuals.csv`, `Visuals Summary.csv`, `Visuals Summary.md` and `Unlisted Visuals.csv` in the root folder.

## DownloadVisuals.py

The [DownloadVisuals.py](https://github.com/DataChant/PowerBI-Visuals-Marketplace/blob/main/Automation%20tools/DownloadVisuals.py) Python script downloads new content from Microsoft Marketplace and maintains the files in the repository:
* The script downloads .pbiviz files of new versions and new visuals by comparing the latest Visuals Summary.csv file and the content in the repository.
* Sample reports (.pbix) and thumbnails are downloaded as well.
* Visuals move to their corresponding folders based on their new status:
  * Newly certified visuals move to the [Certified folder](https://github.com/DataChant/PowerBI-Visuals-Marketplace/tree/main/Certified).
  * Previously certified visuals that are no longer certified move to the [Uncertified folder](https://github.com/DataChant/PowerBI-Visuals-Marketplace/tree/main/Uncertified).
  * Visuals that are no longer available on Microsoft Marketplace move to the [Unlisted folder](https://github.com/DataChant/PowerBI-Visuals-Marketplace/tree/main/Unlisted).
* The content inside the pbiviz files is extracted to the [Extracted folder](https://github.com/DataChant/PowerBI-Visuals-Marketplace/tree/main/Extracted). This folder is designed to support organizations in their approval process of custom visuals. The folder is organized into subfolders named by the visual's **GUID and version number**, and makes it easier for your team to automate auditing of third-party visuals.

## How to run the script

1. In VS Code, clone the GitHub repo using this link: https://github.com/DataChant/PowerBI-Visuals-Marketplace.git. A full clone downloads several gigabytes, because the repository holds every visual package.
2. If this is not your first time using the repo in VS Code, make sure you pull the latest changes.
3. In VS Code, open `DownloadVisuals.py` and run it from the root folder of the repository.

## SummarizeDiff.py

The [SummarizeDiff.py](https://github.com/DataChant/PowerBI-Visuals-Marketplace/blob/main/Automation%20tools/SummarizeDiff.py) script compares two snapshots of the custom visuals on Microsoft Marketplace and generates a summary of the changes between the two snapshots. The output is stored in the root folder as `visual_summary_diff.md` (see example [here](https://github.com/DataChant/PowerBI-Visuals-Marketplace/blob/main/visual_summary_diff.md)).

![Visual summary diff example](https://datachant.com/wp-content/uploads/2025/07/image-15.png)

## How to run the script

1. If this is the first time using [PowerBI-Visuals-Marketplace](https://github.com/DataChant/PowerBI-Visuals-Marketplace), make sure you already performed steps 1 and 2 in the previous section.
2. Select the snapshots to compare by their commit dates, and pass them to the script from the root folder of the repository:
   ```
   python "Automation tools/SummarizeDiff.py" --latest 2026-10-02 --previous 2026-10-01
   ```
   Either date can be `auto`. With `auto`, the script uses the latest or the previous commit that changed `Custom Visuals.csv`.
3. The differences between the two snapshots are described in _**visual_summary_diff.md**_ in the main folder.
4. Right-click on _**visual_summary_diff.md**_ and select **Open Preview** in VS Code to view the changes between commits.

## AnalyzeLeaderboard.py

The [AnalyzeLeaderboard.py](https://github.com/DataChant/PowerBI-Visuals-Marketplace/blob/main/Automation%20tools/AnalyzeLeaderboard.py) script reads every revision of `Custom Visuals.csv` in the history of this repository and writes `leaderboard_data.csv` in the root folder. The file holds one row for every visual in every snapshot, with its version, popularity and ratings, and the website's Leaderboard and Replay are built from it.
