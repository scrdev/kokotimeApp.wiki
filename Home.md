<img src="http://kokotime.tv/img/logo/logo-alpha.png" width="20%">

# **Introducing Kokotime**

## What is Kokotime ?
Kokotime is the new media-center app currently in development but released for use. 
Kokotime is still in its early stages but already has the main features you would expect a media-center to have. With a simple design and clean UI, Kokotime will guaranty you the best media experience on an Android device, after all Kokotime was designed specifically for Android so everything from basic navigation to performance was taken into account whilst developing the app.

## Why should I use it ?
Well Kokotime is equipped with a lot of features, some of which you might find elsewhere but some not, in the end what users appreciate the most is the clean UI, the speed and liability of Kokotime. 
Kokotime can do a lot, but to get a general idea, here are a few features :
* Support for 3rd party add-ons.
* Indexes your local media and organizes by genre, recently added, top rated but also display rich media such as posters/backdrops for your local files without having to download, get summaries, reviews and cast actors for all your media, Kokotime will do it all.
* Built in videoplayer with support for live streams HLS and DASH and multiple video extensions optimized for local and online streaming.
* Filemanager
* M3u playlist parser, add your m3u playlists or play them directly.
* Chromecast support (Premium).
* Universal Cast (Premium), which is a unique service that lets you cast any media to any device without the need of an external device.
* Continue watching where you left off
* Automatic subtitles loading with custom subtitle styling

***

# Installation

Installing Kokotime is a pretty straight forward process but it is important to note that your Android device needs to
be running **Android 4.1 or later**.

Kokotime is available for download through any of the app stores noted on our website at http://kokotime.tv .
If you are downloading Kokotime from an external app store make sure you have unknown services activated in your android device's security setting or else you wont be able to install.

***

# Usage

In this section we will walk you through the main features of the app, how to use them and the common issues users encounter.

## Media Organizer

Kokotime is after all a media-center, so the first thing it's going to do when you install it is try and index your media files, this can be anything from your local storage to files on your external memory or USB drive etc... Kokotime will detect and index two types of files : 

* Movies
* TV-Shows (Any season based content)

After indexing the files, Kokotime will be able to display your media in app with poster, descriptions, cast, genres and more rich content that will give a unique look to your media. The content will then be organized by last added, top rated, genre and more. The best part about this is that you wont have to tell Kokotime where to find your files, all you have to do is use the indicated naming convention when naming your files and the file indexer will do the rest !

To get your media ready for indexing there are a few things that need to be done first, these are described by media type in the following section.

### Movies

Kokotime will use a complex algorithm to identify which of your videos are movies and which are not, but for faster results it's always better to keep your movies in a path with the word _movies_ or _movie_ in it, for example : 

* `/sdcard/movies/2017/Big_Buck_Bunny.mp4`
* `/sdcard/movies/Big_Buck_Bunny.mp4`
* `/sdcard/movies/2017/Big_Buck_Bunny.mp4`
* `/sdcard/2017/Big_Buck_Bunny_Movie.mp4`

All these are valid paths, and will optimize movie indexing on Kokotime. Choosing not to use these naming conventions can cause your files to not be indexed or for longer indexing times.

Kokotime will also load artwork, cast, genres, reviews and more for your movies, for the best results it is always better to have the release year of the movie in the title but you are not obligated to do so. However avoid adding extra info in the name like `1080p` or `DivX` etc... It is also best to avoid putting any numbers in movie names except for the release date.

### TV Shows (In Progress)

TV shows are indexed quite like Movies but there are some differences. To optimize tv show indexing it is better to keep your shows in a path containing the word `shows` , if not done your shows should still be found however it is always better to do so as this will speed up the indexing process and avoid unnecessary network usage. Again here are a few examples : 

* `/sdcard/media/shows/My_Little_Margie/My_Little_Margie_S1_E1.mp4`

The file name must at all times contain the show name, the season and the episode, without this info your show will not be indexed. Episode and season indicators can be formatted in various ways : 

* `My_Little_Margie_S1_E1.mp4`
* `My_Little_Margie_Season_1_Episode_1.mp4`
* `My_Little_Margie_Season1_Episode1.mp4`

This way Kokotime will be able to organize your shows by grouping the episodes of each season together for easier navigation and streaming.
Here is what **NOT** to do : 

* `/sdcard/media/shows/My_Little_Margie/My_Little_Margie.mp4`
* `/sdcard/media/shows/My_Little_Margie/S1_E1.mp4`

If you follow these conventions Kokotime will be able to index and organize your content successfully and fast.