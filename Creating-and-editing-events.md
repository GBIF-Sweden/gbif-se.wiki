Event pages can be found in the *_events* folder within the project. Images for events can be found in the *uploads/events* folder.

An event page has two parts: a section of meta data and the main text. 

The meta data properties that can be specified are:
- **title** - The page title. Also used in listings on the start page and event index page
- **start_time** - The start time of the event. Specified either as date only (2023-07-08) or date and time (2023-07-08 14:00)
- **end_time** - Optional end time of the event, same format as start time
- **location** - Optional location of the event. Usually city and/or country
- **image** - Optional image used on the event page. This is the name of image file. The file also needs to be [uploaded to *uploads/events*](Working-with-Codespaces-to-edit-content#uploading-images)
- **description** - Optional short summary used as preamble on the event page and in listings

The main text is written in [markdown](https://www.markdownguide.org/basic-syntax/). It is only displayed on the event page itself.

Example of an event page:

```
---
title: "GBIF Europe and Central Asia Nodes meeting 2023"
start_time: 2023-05-15 12:00
end_time: 2023-05-18 13:00
location: Warsaw, Poland
image: gbif-eca-2023.png
description: "The 2023 regional GBIF Europe and Central Asia Nodes meeting (ECA2023) in Warsaw, 15-18 May 2023."
---

The 15th meeting of the GBIF Europe and Central Asia nodes is hosted by the GBIF Poland 15 to 18 of May 2023 the in person and on site meeting is open to node managers from the European and Central Asia participant nodes [...] 
```

## Create a new event page

To create a new event page run the following command from [the terminal](Working-with-Codespaces-to-edit-content#running-commands):

```
make event
```

The script will ask for some of the meta data and create a new page where you can continue to enter the description and the main text. It is also possible to edit the meta data.

Running the script looks like this:

```
@matsbov ➜ /workspaces/gbif-se (main) $ make event

== Creating a new event page

Enter start time (format YYYY-MM-DD or YYYY-MM-DD HH:MM, press ENTER for today's date): 2023-07-10 12:00
Enter end time (format YYYY-MM-DD or YYYY-MM-DD HH:MM, press ENTER for no end time): 2023-07-12 15:00
Enter event location, eg city and/or country (press ENTER for no location): Stockholm, Sweden
Enter title: Important event
Enter image filename (press ENTER for default image): important-event.png

Event page created: _events/2023-07-10-Important event.md

@matsbov ➜ /workspaces/gbif-se (main) $
```

It will create an event looking like this:

```
---
title: "Important event"
start_time: 2023-07-10 12:00
end_time: 2023-07-12 15:00
location: Stockholm, Sweden
image: important-event.png
description: "Short intro text"
---

Main text
```

It is possible to press ENTER on all questions when running the script. This will create an event page with default values.

> **NOTE!** The script will use the *title* and *date* in the filename of the event page. If you later change them in the meta data section you also need to change the filename. This is done by right-clicking on the file in the project explorer and then selecting *Rename...*. Also note that some characters (like :?!/\\) are not allowed in filenames but you can still have them in the meta data title.

If you don't want to specify some optional meta data property just leave it blank or remove that line from the meta data section.

## Publishing changes

When you're finished you need to [commit and push your changes](Working-with-Codespaces-to-edit-content#publishing-changes) to publish them on the production site.