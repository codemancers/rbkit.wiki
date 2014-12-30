This Wiki documents things we need to do for first public release:

* Fix and merge handshake Pull request. https://github.com/code-mancers/rbkit/pull/86
* merge https://github.com/code-mancers/rbkit/pull/83
* Merge https://github.com/code-mancers/rbkit-client/pull/134
* There is a bug in GC generation info I think. This information is almost always reset whenever
a snapshot is taken. I also think that Ruby itself keeps track of object's generation btw, so we 
should modify object snapshot protocol to send object's generation as well, rather than ourselves
keeping track of that.
* Fix a crash in desktop client that happens when you disconnect without connecting from a Process.
* Currently when you disconnect and connect, current state of profiler is not entirely cleared. Many things are not cleared when profiler disconnects from Ruby process:
    - Charts rendered via JS (https://github.com/code-mancers/rbkit-chartjs/issues/15)
    - Snapshot counter and snapshots held in Sqlite
We should clear all of this stuff and enable clean slate after user connects again.
* Test and verify rbkit gem installation on various platforms, even without using rbkit method.
* Make Static build for OSX.
* Make static build for Linux.
* Document basic usage at http://rbkit.readme.io/
* Make first public release.
