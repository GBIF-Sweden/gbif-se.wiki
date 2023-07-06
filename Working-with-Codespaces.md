A codespace is a development environment hosted in the cloud.

## The codespace lifecycle

### Create a new codespace

Follow these steps to start a new codespace:

- Go to the project page: https://github.com/GBIF-Sweden/gbif-se
- Click on **Code** and then select the **Codespaces** tab.
- Click on **Create codespace on main** or on the little **+** sign.

![Create codespace](images/create-codespace.png)

This opens a new browser window for the codespace. The creation process takes up to five minutes.

When the process is finished you'll see a popup in the bottom right corner. Click on **Open in Browser** to open a new browser tab where you can preview the site running in your codespace.  If you see an error on the new page, wait a few seconds and then reload the page.

![](images/open-in-browser.png)

In case you miss the popup (it goes away after a while) see below for how to [open the preview window](#opening-the-preview-window).

### Stopping a codespace

- Navigate to the "Your Codespaces" page at https://github.com/codespaces (or click your avatar in the top right corner of a Github page and then select **Your codespaces**).
- To the right of the codespace you want to stop, click the ellipsis (...).
- Click **Stop codespace**.

Codespace are also automatically stopped after 30 minutes of inactivity.

Everything is saved when the codespace is stopped. So when you start it again everything will be just as you left it. 

A stopped codespace that has not been used for 30 days will be deleted and any uncommitted changes will be lost.

### Start an existing codespace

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

![Codespace view](images/codespace-view.png)

## Common tasks

### Opening the preview window

In the preview window you can preview the site that is running in the codespace. Any changes you make can be seen here if you reload the page. To open the preview window go to the **Ports** tab, right-click on port **4000** and select **Open in Browser**. If you see an error on the new page, wait a few seconds and then reload the page.

### Pulling changes from the repository

When you start a previously created codespace it's good to start with pulling changes from the repository as this may have been updated by other persons. 

This is done in the **Source Control** view. Click on the ellipsis (...) in the top right corner of the **Source Control** view and select **Pull**.

![Pulling latest changes](images/pull.png)

### Editing files

The **Project Explorer** displays all the files in the project. To edit a file navigate to it in the explorer and double-click to open. News pages are in the *_news* folder.

### Uploading images

To upload an image (or any other file) from your local computer right-click on the folder (in **Project Explorer**) where you want it and select **Upload...**. Uploaded files are usually placed in the *uploads* folder or one of its subfolders. Images for news pages should go into *uploads/news*. 

### Publishing changes

When you're finished editing you should commit and push your changes to the repository. 

This is done in the **Source Control** view. This view lists all the files that you have changed or added.

To commit and push all your changes, first enter a short message describing you changes in the **Message** input box. Then click the **Commit** button. You may get a popup asking if you would "like to stage all your changes and commit them directly?". Click **Yes** (or **Always** to stop getting the question). 

![Push changes](images/push.png)

After this the Commit button changes name to **Sync Changes**. When you click that button your changes will be pushed to the repository. They will then be published on the production site within 30 minutes.

### Running commands

You run commands in the **Terminal** tab. For example `make news` when creating a new news page.

## Problem solving

If the site doesn't show properly in the preview window or if it doesn't display the changes you make there are a couple of things you can try. First, try this command in the terminal:

```
make restart
```

If that doesn't work, try this one (it takes a couple of minutes):

```
make rebuild
```
