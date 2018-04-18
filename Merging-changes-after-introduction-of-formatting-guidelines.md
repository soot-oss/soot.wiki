If you forked and modified Soot before the introduction of our coding-style guidelines, you might want to take this in to account before merging:

Git should be able to automatically merge all formatting changes to files that weren't touched in your version of Soot's codebase. Also, files with small changes should be easy to merge. However, if you made huge changes to some files, it might make more sense to throw away the remote files, keep your own versions and apply the auto formatting to your files afterward.

1. Pull the commit previous to our formatting commit: `git pull b5c7880a3d04bf694e6fc72c793ba43ff4b66e1a`
2. Merge your code with the remote code using a merge tool 
3. Pull our formatting changes `git pull xxx` and manually merge small changes but throw away remote files with a large number of changes (keeping your own).
4. Apply formatting as stated in our formatting tutorials ([Eclipse](https://github.com/Sable/soot/wiki/Formatting-for-Eclipse), [IntelliJ Idea](https://github.com/Sable/soot/wiki/Formatting-for-IntelliJ))
5. Validate the state of your revision with `mvn validate` and fix potential styling issues
6. Pull and merge changes after the formatting commit `git pull`
