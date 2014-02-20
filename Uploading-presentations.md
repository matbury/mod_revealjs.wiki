Presentations should be uploaded to the Moodle File System repository.

It is not necessary to enable the File System repository in Moodle admin.

The default directory structure is as follows:
* `/moodledata/repository/revealjs/_revealjs_/`

The directory structure of presentations should be:
* `/moodledata/repository/revealjs/_revealjs_/[yournamespace]/[presentation_name]/presentation.html`

Any media should be stored in subdirectories, e.g.:
* `/moodledata/repository/revealjs/_revealjs_/[yournamespace]/[presentation_name]/img/myimage.jpg`
* `/moodledata/repository/revealjs/_revealjs_/[yournamespace]/[presentation_name]/audio/myaudio.mp3`
* `/moodledata/repository/revealjs/_revealjs_/[yournamespace]/[presentation_name]/video/myvideo.ogg`
* `/moodledata/repository/revealjs/_revealjs_/[yournamespace]/[presentation_name]/animation/myanimation.svg`

Links to media files in the presentation.html file should be:
* `src="_revealjs_/[yournamespace]/[presentation_name]/img/myimage.jpg"`

The `_revealjs_/` part will automatically be replaced by the correct URL to the media file when the presentation is played, e.g.:
* `http://yourmoodle/mod/revealjs/content.php/_revealjs_/[yournamespace]/[presentation_name]/img/myimage.jpg`