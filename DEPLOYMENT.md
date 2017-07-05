### Private

For branch steps:

1. Define Rambox version editing **app/package.json** and **appveyor.yml**.
1. Be sure to have the same dependencies from **package.json** and **app/package.json**.
1. Define Electron version in **package.json** and Travis CI Environment Variables.
1. Define **electron-builder** version in **package.json**.
2. Clean and build the project:

 > `npm run sencha:clean`

 > `npm run sencha:compile:build`
6. Go to the **rambox-build** repo and commit and push changes.
2. Pull Request to _master_ using Github Desktop Client and change the name of the PR to "X.X.X". Then check in GitHub page if the pull request was pushed.
4. In this moment, you can see in the new PR that Travis is deploying the new version and pushed as Draft.
5. Once Travis finished successfully, merge the PR to master changing the title and description to "X.X.X". (TODO: at this time maybe Travis will start building again but it will fail, please prevent)
6. Change the release to pre-release to start AppVeyor.
6. In the meantime, edit the Release and define the **Changelog** and save it (still **Pre-Release**).
7. Change the [index.html](https://github.com/saenzramiro/rambox/blob/gh-pages/index.html) of the Website and [README.md](https://github.com/saenzramiro/rambox/blob/master/README.md) to update if is necessary.
8. Update Wiki if necessary.
9. Add new version in [Wiki CHANGELOG](https://github.com/saenzramiro/rambox/wiki/CHANGELOG).
10. Edit artifacts names for Linux and Windows x64, adding "-x64". Ex: "Rambox-0.4.2-x64.deb".
11. Publish release in Github.
11. Go to **Heroku** instance and in Resources tab, disable Dynos and enable it again (if no version detected yet, we have to force it).
12. Go to [Rambox API](https://github.com/saenzramiro/rambox/tree/gh-pages/api) and update with the new version to notify users.
13. Publish a message to social networks mentioning new services and send emails.