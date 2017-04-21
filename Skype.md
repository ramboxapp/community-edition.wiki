# Functionality

Video calls do not work and for audio calls you have to initiate it (you can't answer a call, you have to call first). If they call you, it wants you to install a plugin. This is a Skype behavior, can't do anything.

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

# Links

To make links work, you have to follow this steps:

* Enable **Web link Preview** in the Settings of Skype.
* Right click in the _preview-link_ and select "Open" from the context menu.

Check out [THIS VIDEO](https://www.useloom.com/share/188ae121a70345ea93907627702b2a93) to see it working.