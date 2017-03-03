- [x] ~~DONTBUILD~~ `***NO_CI***` in the commit message doesn't trigger a rebuild 
- [x] trigger other rebuilds; if F* is updated, double-check that Kremlin and mitls-fstar are not affected
      (This is taken care of by Project Everest)
- [ ] performance regressions over time with graphs
- [x] regenerate hints ~~if the number of failed hints goes above a certain threshold~~ nightly
- [x] post build log to Slack as ~~an attachment~~ a link in case of a failure
- [ ] ideally receive push notifications from GitHub instead of actively polling
- [ ] branches without a .travis.yml file are not built
