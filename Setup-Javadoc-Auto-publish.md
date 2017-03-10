To enable (almost) automatic publishing of Javadoc to Github pages, I did the following:

1. `git checkout --orphan gh-pages`
2. `git rm -rf .` (and cleaned up remaining ignored files)
3. `touch index.html`
4. `git add index.html`
5. `git commit -am "Initial commit"`
6. `git push github gh-pages`
7. Added a new `docs` profile for easy publishing--run it with `mvn clean javadoc:javadoc scm-publish:publish-scm -P docs`

In the future, I would like to tie this to Maven's site lifecycle (see https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).