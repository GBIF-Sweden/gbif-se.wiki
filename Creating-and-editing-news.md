News pages can be found in the *_news* folder within the project. Images for news can be found in the *uploads/news* folder.

![](images/news-locations.png)

A news page has two parts: a section of meta data and the main text. 

The meta data properties that can be specified are:
- **title** - The page title. Also used in listings on the start page and news index page
- **date** - The publish date 
- **image** - Optional image used on the news page and in listings. This is the name of image file. The file also needs to be [uploaded to *uploads/news*](Working-with-Codespaces-to-edit-content#uploading-images)
- **description** - Optional short summary used as preamble on the news page and in listings

The main text is written in [markdown](https://www.markdownguide.org/basic-syntax/). It is only displayed on the news page itself.

Example of a news page:

```
---
title: "Guide on how to publish DNA-derived data on marine life"
date: 2023-06-07
image: DNA-cover-1024x560.jpg
description: "There is now an updated version of a guide to publishing sequence-based data. It is a practical guide for holders of genomic and metagenomic information, to include recommendations for sharing occurrence records based on DNA-based studies of the world’s oceans and seas."
---

This guide will teach you the principles and approaches of exposing “sequences with dates and coordinates” in the context of broader biodiversity data. The guide covers choices of particular schemas and terms, common pitfalls and good practice, without going into platform-specific details. It will [...] 
```

## Create a new news page

To create a new news page run the following command from [the terminal](Working-with-Codespaces-to-edit-content#running-commands):

```
make news
```

The script will ask for some of the meta data and create a new page where you can continue to enter the description and the main text. It is also possible to edit the meta data.

Running the script looks like this:

```
@matsbov ➜ /workspaces/gbif-se (main) $ make news

== Creating a new news page

Enter publishing date (format YYYY-MM-DD, press ENTER for today's date): 2023-07-05
Enter title: Breaking news
Enter image filename (press ENTER for default image): breaking-news.jpg

News page created: _news/2023-07-05-Breaking news.md

@matsbov ➜ /workspaces/gbif-se (main) $
```

It will create a news looking like this:

```
---
title: "Breaking news"
date: 2023-07-05
image: breaking-news.jpg
description: "Short intro text"
---

Main text
```

It is possible to press ENTER on all questions when running the script. This will create a news page with default values.

> **NOTE!** The script will use the *title* and *date* in the filename of the news page. If you later change them in the meta data section you also need to change the filename. This is done by right-clicking on the file in the project explorer and then selecting *Rename...*. Also note that some characters (like :?!/\\) are not allowed in filenames but you can still have them in the meta data title.

If you don't want to specify some optional meta data property just leave it blank or remove that line from the meta data section.

## Publishing changes

When you're finished you need to [commit and push your changes](Working-with-Codespaces-to-edit-content#publishing-changes) to publish them on the production site.