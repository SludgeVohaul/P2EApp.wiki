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

Movie (meta)data currently imported into Emby:
* All collections the movie is in.
* Poster- and Background-image
* Title
* Sort Title
* Watched (incl. LastPlayedDate and PlayCount)

Planned TODOs:
* Reworking the command line options (it's a mess).
  Use -b <<plexIP>> -y <EmbyIP> -l "<plexLibName>" -m "<embyLibName>"
* Use Emby's item Locks
    * Backdrops
    * Images
    * Title


Possible TODOs:
* Import genres