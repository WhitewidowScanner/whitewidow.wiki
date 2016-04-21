# Future whitewidow updates

Here we will explain the future updates of whitewidow, and give a version that they will hopefully be released by.

* Blackwidow - blackwidow will be a webcrawler that will scrape a given URL and save all the links within that URL to whitewidows `Log` directory[1](https://github.com/ekultek/whitewidow/tree/master/log). Blackwidow will be used as a flag that will look like this: `whitewidow.rb --spider "<url>`, so for example it will return something along the lines of this:

    whitewidow.rb --spider "http://example.com"
    http://examples.com.php?id=1
    http://examples.com.php?id=2
    http://examples.com.php?id=3

From there it will save the information and attempt to exploit it. Aiming for the release of blackwidow on version 1.0.7

* No batch run - a no batch run will prompt you to save the file within whitewidows `tmp`[2](https://github.com/ekultek/whitewidow/tree/master/tmp) directory. It will be used as a flag that will look like this: `whitewidow.rb -d --no-batch` and will ask you if you want to save the URL inside of a file. Hopefully this will be released by version 1.0.7

* `ads/settings/preferences/hl=` - this is a `known bug`[3](https://github.com/Ekultek/whitewidow/wiki/Known-bugs-and-fixes) and can be fixed (see link for details). How I'm seeing this bug is that Google has an advertisment service that has the same end in it's URL as that. What I'm thinking is that some how whitewidow is picking up on this and saving part of it from `webcache`[4](https://github.com/Ekultek/whitewidow/wiki/References). So my idea is that I will have this saved inside of a `blacklist`[5](https://github.com/Ekultek/whitewidow/wiki/References) of sorts and if the URL is on the black list, it will not be displayed. Hopefully having this released by version 1.0.8 