This is an alternative qBittorrent WebUI, read more about it [here](https://github.com/qbittorrent/qBittorrent/wiki/Alternate-WebUI-usage).

To install this custom WebUI follow steps below:

1. From [releases page](/aminpaks/qbittorrent-web-ui/releases) download and extract the build artifact `vX.X.X.zip` or `vX.X.X.tar.gz` and you will have a `public` folder containing web app assets
2. Place the `public` folder somewhere that QBT has read access, for example if `/home/user/qbt/webui` is the path that you will set in QBT, the public folder should be inside of that path as in `/home/user/qbt/webui/public`
3. In QBT under `Tools->Preferences->WebUI` enable use alternative WebUI by selecting the following `/home/user/qbt/webui` path
