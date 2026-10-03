The [Custom Visuals Marketplace](https://datachant.github.io/PowerBI-Visuals-Marketplace/) website is built with the [Rayfin SDK](https://learn.microsoft.com/en-us/javascript/api/fabric-apps-sdk-javascript/rayfin-overview), the foundation of [Fabric Apps (preview)](https://learn.microsoft.com/en-us/fabric/apps/overview) in Microsoft Fabric, and its source is in the [app](https://github.com/DataChant/PowerBI-Visuals-Marketplace/tree/main/app) folder of this repository. This page explains how to download only that folder, how to run the website on your computer, and how to publish your own copy as a Fabric app.

## Downloading only the app folder

This repository also holds every visual package, so a full clone downloads several gigabytes. The website needs none of those files. The commands below download only the `app` folder and the files at the top of the repository, a few tens of megabytes. They need Git 2.25 or later and finish in seconds.

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/DataChant/PowerBI-Visuals-Marketplace.git
cd PowerBI-Visuals-Marketplace
git sparse-checkout set app
```

A later `git pull` in the same folder brings only the changes to those files.

## Running the website on your computer

Running the website needs Node.js 22 or 24. These commands run from the `PowerBI-Visuals-Marketplace` folder that the clone created:

```bash
cd app
npm ci
npm run snapshot
npm run dev:frontend
```

`npm ci` installs the dependencies. `npm run snapshot` builds the website's data files from the Microsoft Marketplace catalog and from `leaderboard_data.csv` in this repository, and neither source needs a sign-in or a key. `npm run dev:frontend` starts the website at <http://localhost:5173>.

## What publishing a copy as a Fabric app takes

- Node.js 22 or 24.
- A Fabric workspace in which you can create items, on a Fabric capacity in a [region that offers Fabric Apps](https://learn.microsoft.com/en-us/fabric/admin/region-availability).
- The **Fabric Apps (preview)** tenant setting turned on by a Fabric tenant administrator, for the whole organization or for a security group you belong to.

This repository holds no workspace ID, item ID or key, so there is nothing to fill in before publishing. The website reads only static data files, so a copy needs no semantic model and no Fabric connection.

## Publishing your copy as a Fabric app

These commands run from the `PowerBI-Visuals-Marketplace` folder that the clone created. They install the dependencies, build the data files, sign in to Fabric and publish the copy:

```bash
cd app
npm ci
npm run snapshot
npx rayfin login
npx rayfin up --workspace "My Fabric Workspace"
```

"My Fabric Workspace" stands for the name of your own workspace. `--workspace-id <id>` takes the workspace ID in place of the name, and the ID is the part after `/groups/` in the address of the workspace in the Fabric portal. When neither option is given, the copy is published to My Workspace.

`npx rayfin up --workspace "My Fabric Workspace" --dry-run` checks the project and the workspace without publishing anything.

`npx rayfin up` creates the app in the workspace and prints its address. It also writes three files in the `rayfin` folder that record where your copy lives. Git ignores those files, so the next `npx rayfin up` updates the same app without the workspace option.

## How a Fabric app copy stays up to date

The website rebuilds its data files after every daily refresh of this repository. Each time your copy opens, it compares its own data files with the website's, and reads the website's files when they are newer and in the same format, without being published again. When the website does not answer within a few seconds, for example because the host allows no requests to other sites, your copy shows the data it was published with.

Running `npm run snapshot` and `npx rayfin up` again brings in changes to the app itself, and refreshes the data your copy falls back on.

## The full reference for the app

The [README of the app folder](https://github.com/DataChant/PowerBI-Visuals-Marketplace/blob/main/app/README.md) describes every command the app offers, how the website is published, and how the source is laid out.
