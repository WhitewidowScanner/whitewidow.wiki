# Known whitewidow bugs.

There is technically one known bug within whitewidow itself, this bug is due to the way the search queries react when parsing the URLs. The bug pulls a string that looks something like this: `settings/ads/preferences?hl=en`[1](https://github.com/Ekultek/whitewidow/issues/8). This bug will do one of two things.
* Whitewidow will take this as a non exploitable webpage, and log it into the non-exploitable LOG file.
* Whitewidow will completely error out with an `ArguementError`[2](https://github.com/Ekultek/whitewidow/wiki/References). 

To fix this bug there is as of right now only one method.
* Manually go into the SQL sites to check text file and remove all four traces of this URL. After that rerun whitewidow, you will keep all the URLs that have already been saved inside of the file and whitewidow will attempt to find vulnerabilities within the newly found URLs plus the already saved URLs.

If you have any information regarding what this link maybe, or regarding how to prevent it, please see this page[3](https://github.com/Ekultek/whitewidow/issues/8), and provide all information. To see how the bug is being worked on see the Future Updates page[4](https://github.com/Ekultek/whitewidow/wiki/Future-updates-and-version-they-will-be-released-in) for more information. 