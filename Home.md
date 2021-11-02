This repository was converted from our mercurial source repo and slightly modified to meet github's filesize limits (we had a few files that were > 100M).

Creating this repo was a matter of using `hg-fast-export` to convert the hg repository to git:

```shell
$ hg-fast-export.sh -r ../invest-natcap.invest-3-hg.bundle --ignore-unnamed-heads
```

And then using BFG Repo Cleaner to remove larger files:

```shell
$ java -jar ~/Downloads/bfg-1.14.0.jar --strip-blobs-bigger-than 100M --no-blob-protection --massive-non-file-objects-sized-up-to 10M invest-natcap.invest-3.git
$ git reflog expire --expire=now --all && git gc --prune=now --aggressive
```

The resulting repository was then pushed here to github.

Out of the 16,147 commits in the original repository, 271 were stripped as a result of this cleaning.  I'm calling this 'good enough' for the time being.
