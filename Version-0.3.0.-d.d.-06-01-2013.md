COPS 0.3.0 

--------------------------------------------------------------------------------

COPS 0.3.0 is out with a lot of changes (First post to download) :

* Add a config item to avoid using Fancyapps (pop-ups). Reported by mcister and Northguy.
* Update documentation of .htaccess. Thanks to Stephane.
* Add a config item to specify a custom icon. Based on a patch by Tyler J. Wagner.
* Better handling of content type for book. Reported by Morg.
* Upped the size of thumbnails for OPDS. They look way better with Mantano.
* Add language in OPDS feed (shown in Mantano for example).
* Update metadata on downloaded epub. Disabled by default (check config item cops_update_epub-metadata).
* New Catalan translation provided by David Ciscar Presas.
* Add a permalink to books, that way direct link to books can be shared. Reported by mcister and Tyler J. Wagner.
* Add checkconfig.php that should allow to better detect the configuration problem (page in english only for now).
* Fix some plural strings / some missing title. Reported by David Ciscar Presas.
* Add an hint about the OPDS catalog in the HTML catalog.

I first wanted to make a release around Xmas but got no time so the number of changes kept getting higher and higher. Even if there is still some things that need polishing I really needed to release.

The biggest change is the update of Epub's metadata when downloading. So far the following information are updated :
* Title
* Author
* Series
* Series Index
* Tags
* Summary

The cover/ISBN/publisher/publishing date will be added in another release. Note that you have to enable config item "cops_update_epub-metadata" to use it. It should be safe (it is for me) but please make sure to have an up to date backup of your epub before using it.

Another important change is that Fancybox can be disabled (should help with PRS-T1)

You can also link directly to a book through a new link icon to the left of the book's title (don't matter if you enabled or disabled Fancybox) 

Special thanks to David Ciscar Presas who added a Catalan language file.

As usual the download link is in the first post.

Happy testing.