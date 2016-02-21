There are differences in performance of `httpstress` built with different versions of Go runtime:

* On OS X and Windows I recommend using Go 1.3.3 for maximum performance.
* On Linux Go 1.6 outperforms Go 1.3.3. I was reported, 1.5 also outperforms 1.3, probably same for 1.4. That is: get the recent version of Go.

Check your `httpstress` runtime with `httpstress -v`. At this moment (22.02.16) the official binary downloads for latest `httpstess` are built with the recommended runtime.