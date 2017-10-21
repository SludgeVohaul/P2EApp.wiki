Welcome to the P2EApp wiki!

Constraints for P2EApp to work correctly.
* The Plex Server must allow anonymous access (username/password is not supported)
* The Emby Server must have at least one user (password can be empty)
* The Plex Server must be accessible via HTTP (HTTPS is not supported)
* All movie files should have already been imported into the Emby Server. 
* In Plex a movie entry can contain multiple movie files. This is not supported.
* The Emby Server should not contain any collections (boxsets), only the movie files. See https://emby.media/community/index.php?/topic/50514-apiclient-how-to-check-whether-an-arbitrary-string-matches-an-existing-boxset/

Implementation notes:
* P2EApp tries to import the Plex' Poster- and Background-images to Emby (Primary and Backdrop), in case any of the two exists. Due to an issue in Emby Server with reindexing added images of a movie (as of 3.2.32) there is currently no other way (I know of) to make the imported images visible than deleting all existing Primary- and Backdrop-images ahead of adding a Plex-image. See
https://emby.media/community/index.php?/topic/50794-apiclient-server-3230-cannot-reindex-the-backdrop-image-of-a-movie/

Known issues:
* After creating a new collection the server immediately tries to fetch it's metadata. This seems to fail sometimes when a collection is created and new movies are moved into it. See
https://emby.media/community/index.php?/topic/50493-apiclient-getting-a-boxsets-collection-metadata-programmatically/?p=483388

Movie (meta)data currently imported into Emby:
* All collections the movie is in.
* Poster- and Background-image
* Title
* Sort Title
* Watched (incl. LastPlayedDate and PlayCount)

Planned TODOs:
* Reworking the command line options (it's a mess).

  Use -b PlexIP -y EmbyIP -l "PlexLibName" -m "EmbyLibName"
* Use Emby's item Locks
    * Backdrops
    * Images
    * Title


Possible TODOs:
* Genres
* Tagline
* https://emby.media/community/index.php?/topic/51528-developing-a-plex-metadata-exporter-emby-importer-tool-for-movies/?p=501337
    * Summary/Description
    * Cast (Actors, director, producer,...)
