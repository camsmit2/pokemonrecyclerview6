AND101 Project 6 - CYOAPI Part 2: RecyclerView Edition

Submitted by: Cameron Smith

Time spent: 5 hours spent in total

Summary

Pokémon RecyclerView App (Pokédex Viewer) is an Android application that fetches data from the PokéAPI and displays the first 151 Pokémon in a scrollable list using a RecyclerView.
Each item shows the Pokémon’s official artwork, name, and ID, following the project requirement of displaying at least three data points per entry.

The app also includes search functionality, allowing users to filter Pokémon by name in real time.
Tapping an item shows a Toast message, and item separators are added using DividerItemDecoration.

If I had to describe this project in three (3) emojis, they would be: ⚡📱🧩

Application Features
✔ Required Features
<!-- Be sure these stay as [x] since you completed them -->

 Make an API call to an API of your choice using AsyncHTTPClient

 Implement a RecyclerView to display a list of entries from the API

 Display at least three (3) pieces of data for each RecyclerView item

Pokémon Image

Pokémon Name

Pokémon ID

⭐ Stretch Features

 Add a UI element for user interaction with the API

The query I added is name filtering (search bar)

 Build a UI to allow users to add that query

Implemented using an EditText search field

 Show a Toast or Snackbar when an item is clicked

 Add item dividers using DividerItemDecoration

✨ Extra Features

 Capitalized Pokémon names for neat formatting

 Display IDs in the format #001, #025, etc.

 Styled RecyclerView rows using CardView

 Uses official artwork (higher-quality images from PokéAPI GitHub CDN)

API Choice

My chosen API for this project is the PokéAPI
https://pokeapi.co/

I used:

https://pokeapi.co/api/v2/pokemon?limit=151


from which I derived each Pokémon’s ID and official artwork URL.

Video Demo

Here's a video/GIF that demos all of the app's implemented features:

https://imgur.com/a/8jFdhaY 

GIF created with Imgur.

Notes

This project solidified my understanding of:

RecyclerView architecture (Adapter, ViewHolder, LayoutManager)

Chaining API data → custom data model → RecyclerView

Parsing nested JSON using AsyncHTTPClient

Using Glide to load images efficiently

Filtering lists dynamically with real-time EditText listeners

Adding dividers and click listeners to RecyclerView items

Debugging dependency and XML namespace issues

Overall, this project made me more comfortable integrating UI components with API results in a clean, scalable way.

License

Copyright 2025 Cameron Smith

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License.
