SNAP package steps:

1. Go to www.rambox.pro and download the snap file for Linux.
2. Then open a Terminal in the folder that is the downloaded file.
3. Type: `snap install --dangerous Rambox-0.7.3-linux-amd64.snap` (replace Rambox-0.7.3-linux-amd64.snap with the name of the downloaded file).

Zip package steps:

1. Go to https://github.com/ramboxapp/community-edition/releases and download zip file for Linux.
2. Unzip downloaded file. Be sure to extract all the files inside a new folder called **Rambox** for example.
3. In a Terminal, type: `chmod +x Rambox`.
4. Then, we have to install a library (probably missing) to allow tray icon. So type `sudo apt-get install libappindicator1`.
5. Last, in the same Terminal type: `./Rambox`.
