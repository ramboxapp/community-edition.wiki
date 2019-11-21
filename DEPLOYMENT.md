### Private

For branch steps:

1. Define Rambox version editing **package.json**.
2. Download the latest languages from Crowdin.
3. Build the project:

 > `sencha app build`

4. Go to the **rambox-build** repo, commit and **push** changes.
5. Here you can push/merge all to `community-edition` repo.
6. Create a release draft with "X.X.X" in the title and tag.
7. Go to Travis CI and trigger a manual build with title "X.X.X".
8. Go to AppVeyor and run a "New build".
9. In the meantime, edit the Release and define the **Changelog** and save it (still **Draft**).
10. Change the [README.md](https://github.com/saenzramiro/rambox/blob/master/README.md) to update if is necessary.
11. Update Wiki if necessary.
12. Add new version in [Wiki CHANGELOG](https://github.com/saenzramiro/rambox/wiki/CHANGELOG).
13. Publish release in Github.
14. Go to [Rambox API](https://github.com/saenzramiro/rambox/tree/gh-pages/api) and update with the new version to notify users.
15. Upload the snap file to the Snap Store.
16. Publish a message to social networks mentioning new services and send emails or Tooltip.io.