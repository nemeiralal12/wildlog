# Wildlog

A wildlife diary for your phone. Log the animals you've seen in the wild, with photos, dates and places, and see which ones are still missing from your lists.

## Features

- **Diary:** your sightings by month, with totals
- **Lists:** Snakes of India, Wild Cats, Primates, Indian Birds and Sea Life, with your progress on each
- **Explore:** browse species by group and place, or search any animal
- **Species pages:** photo, description, subspecies and a map of where it has been recorded
- **Backups:** save your diary to a file and restore it

## Install on your phone

Open the site link, then:

- **iPhone:** in Safari, tap Share, then Add to Home Screen
- **Android:** in Chrome, tap the menu (⋮), then Add to Home screen

Always open it from the home screen icon. On iPhone, the icon and the Safari tab can keep separate data.

## Logging a sighting

1. Tap **+ Log**.
2. Type the animal's name and pick it from the suggestions.
3. Add a photo, date, place and notes.
4. Tap **Save**.

For past sightings, change the date and time before saving.

If you don't know what the animal is, ask an AI assistant with your photo and location, then search for the name it gives. Treat the answer as a suggestion, and never use it to decide whether an animal is safe to approach.

## Your data

Sightings and photos are stored only in your browser on your phone. They are not uploaded to GitHub. Clearing browser data deletes them, so save a backup now and then from the bottom of the Diary tab.

## Offline use

The diary works offline once you have opened the app online. Species lists and pages you've already opened are saved too. New searches need internet, and photos and maps may not load offline.

## Files

- `index.html`: the whole app
- `sw.js`: lets the app open offline

## Editing the lists

In `index.html`, find `const LISTS`. Each list is a title followed by scientific names separated by commas. After editing, upload the file again.

## Credits

Species data and photos come from [iNaturalist](https://www.inaturalist.org), and each photo belongs to its photographer. Maps use [OpenStreetMap](https://www.openstreetmap.org/copyright) and [Leaflet](https://leafletjs.com).
