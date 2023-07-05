A codespace is a development environment hosted in the cloud.

## Create a new codespace

Follow these steps to start a new codespace:

- Go to the project page: https://github.com/GBIF-Sweden/gbif-se
- Click on **Code** and then select the **Codespaces** tab.
- Click on **Create codespace on main** or on the little **+** sign.

![Create codespace](images/create-codespace.png)

This opens a new browser window for the codespace. The creation process will take up to five minutes.

When the process is finished you'll see a popup in the bottom right corner. Click on **Open in browser** to open a new browser tab where you can preview the site running in your codespace. In case you miss the popup (it goes away after a while) see below for how to [open the preview window](#opening-the-preview-window).

## Stopping a codespace

- Navigate to the "Your Codespaces" page at https://github.com/codespaces (or click your avatar in the top right corner of a Github page and then select **Your codespaces**).
- To the right of the codespace you want to stop, click the ellipsis (...).
- Click **Stop codespace**.

Codespace are also automatically stopped after 30 minutes of inactivity.

Everything is saved when the codespace is stopped. So when you start it again everything will be just as you left it. 

A stopped codespace that has not been used for 30 days will be deleted and any uncommitted changes will be lost.

## Start an existing codespace

- Go to the project page: https://github.com/GBIF-Sweden/gbif-se
- Click on **Code** and then select the **Codespaces** tab.
- Click on the codespace you want to start.

or

- Navigate to the "Your Codespaces" page at https://github.com/codespaces (or click your avatar in the top right corner of a Github page and then select **Your codespaces**).
- Click on the codespace you want to start.

## The codespace view

The most important parts of the codespace view are the following:

- The main menu
- Project Explorer
- Source Control
- Terminal
- Ports

[Bild]

## Common tasks

### Opening the preview window

In the preview window you can see the site running in the codespace. Any changes you make can be seen here if you reload the page. To open the preview window go to the **Ports** tab, right-click on port **4000** and select **Open in Browser**.

### Syncing changes with repository

### Editing files

The **Project Explorer** displays all the files in the project. To edit a file navigate to it in the explorer and double-click to open. News pages are in the *_news* folder.

### Uploading images

To upload an image (or any other file) from your local computer right-click on the folder (in **Project Explorer**) where you want it and select **Upload...**. Uploaded files are usually placed in the *uploads* folder or one of its subfolders. Images for news pages should go into *uploads/news*.

### Running commands

You run commands in the **Terminal** tab. For example `make news` when creating a new news page.

## Problem solving

make restart

make rebuild
