# Functionality

Video calls do not work and for calls you have to initiate it (you can't answer a call, you have to call first). If they call you, it wants you to install plugin.

I'm currently looking at options to get around this but seems to be a restriction from Skype Web App.

# Audio
## Observed Behavior:

### Outbound

- [x] Web Skype to Web Skype works
- [x] Web Skype to Mac works
- [x] Web Skype to Windows works
- [x] Web Skype to Android works

### Inbound

- [x] Web Skype to Web Skype works
- [ ] Mac to Web Skype requires plugin
- [ ] Windows to Web Skype needs testing
- [ ] Android to Web Skype needs testing

# Video
## Observed Behavior:

### Outbound

- [ ] Web Skype to Web Skype needs testing
- [ ] Web Skype to Mac requires plugin
- [ ] Web Skype to Windows requires plugin
- [ ] Web Skype to Android requires plugin

### Inbound

- [ ] Web Skype to Web Skype requires plugin
- [ ] Mac to Web Skype requires plugin
- [ ] Windows to Web Skype requires plugin
- [ ] Android to Web Skype requires plugin

[Credits](https://github.com/stanfieldr/ghetto-skype/issues/10)

# Files

When you click on a sent file, it will open a new tab in your default browser and maybe will show a text saying **Unauthenticated**.

This is a session problem. For now, you can start a Skype session in your default browser by going to web.skype.com (click on remember checkbox) and wait until loads Skype for Web, then close it.