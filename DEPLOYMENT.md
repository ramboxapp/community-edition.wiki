### Private

These are the steps to deploy a new version of Rambox here.

1. Upload the new release for Windows, Mac and Linux to Github with all the Changelog, and save it as a draft.
2. Change the website and README.md to update if is necessary.
3. Update Wiki if necessary.
4. Release the version in Github.
5. Go to Heroku instance and in Resources tab, disable Dynos and enable it again (if no version detected yet, we have to force it).
6. Go to Firebase and update with the new version to notify users.

# CI

1. Commit all with Github desktop client.
2. Wait until CI finish building successfully.
3. Then in Github Shell, to generate and upload artifacts do:

```powershell
git tag -a 0.4.2 -m " "
git push origin --tags
```

### Extras

- To remove a tag

```powershell
git push --delete origin 0.4.2 # this remove it remotely
git tag -d 0.4.2 # remove it locally
```
