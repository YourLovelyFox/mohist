# Mohist PufferPanel template

PufferPanel 3.x template for [Mohist](https://mohistmc.com/downloadSoftware?project=mohist), the Forge + Bukkit/Spigot hybrid. The default server is Minecraft **1.20.1** on Java **17**.

This repository is only Mohist. It does not install Youer or NeoForge.

## Repository layout

PufferPanel clones the branch, then loads each first-level `*.json` file (except `data.json`) and uses the filename as the template name.

```
.
├── LICENSE
├── README.md
└── mohist/
    ├── mohist.json
    └── README.md
```

## Add this as a template repository

1. In PufferPanel, open **Templates** and click **Add Template Repository**.
2. Fill in the dialog:

   - **Repository Name:** `Mohist`
   - **Repository URL:** `https://github.com/YourLovelyFox/mohist.git`
   - **Repository Branch:** `main`

3. Save the repository and import **Mohist - Minecraft** (`mohist`).
4. Set the EULA to true. If you change the Minecraft version, set Java to match, then click **Install** and **Start**.

| Minecraft version | Java version |
| --- | --- |
| 1.18.2, 1.19.2, 1.19.4, 1.20.1, 1.20.2 | 17 |
| 1.16.5 | 11 |
| 1.12.2, 1.7.10 | 8 |

## License

Apache License 2.0, the same license as the official PufferPanel templates.
