> [!CAUTION]
> **Server Sync is retired.** It gets no new features or fixes. Its successor is **[Zooid](https://github.com/siphonophore-org/zooid)**, part of the [Siphonophore](https://github.com/siphonophore-org/siphonophore) project.
>
> Zooid syncs Content, Metadata, and People between servers that connect with a join code. It does not sync History, Users, or Playlists. See the **[Zooid documentation](https://zooid.siphonophore.org)** to get started.

<img src="docs/assets/icon.png" alt="Server Sync" width="96" align="left">

A Jellyfin plugin that keeps several Jellyfin servers in step. It syncs **Content**, **History**, **Metadata**, **People**, **Users**, and **Playlists** across servers, on a schedule and, between servers that both run the plugin, as changes happen.

<br clear="left">

## Documentation

Installation, setup, every sync type, and the API are covered in the **[Server Sync documentation](https://jpkribs.github.io/jellyfin-plugin-serversync/)**.

Plugin repository URL for Jellyfin:

```
https://raw.githubusercontent.com/JPKribs/jellyfin-plugin-serversync/master/manifest.json
```

## Use At Your Own Risk

This plugin modifies live data on your Jellyfin server. While extensively tested, I maintain this plugin for my personal use case and I do not account for every server configuration. **Always maintain backups of your Jellyfin data and configuration.** By using this plugin, you accept full responsibility for any data loss or issues that may occur.
