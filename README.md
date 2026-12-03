# Youer 1.21.1 PufferPanel template

PufferPanel 3.x template for [Youer 1.21.1](https://mohistmc.com/downloadSoftware?project=youer&projectVersion=1.21.1), the NeoForge + Bukkit/Spigot hybrid. It installs that download on Java 21.

This repository does not install Forge Mohist 1.20.1.

## Repository layout

PufferPanel clones the branch, then loads each first-level `*.json` file (except `data.json`) and uses the filename as the template name.

```
.
├── LICENSE
├── README.md
└── youer/
    ├── youer.json
    └── README.md
```

## Add this as a template repository

1. In PufferPanel, open **Templates** and click **Add Template Repository**.
2. Fill in the dialog:

   - **Repository Name:** `Youer`
   - **Repository URL:** `https://github.com/YourLovelyFox/mohist.git`
   - **Repository Branch:** `main`

3. Save the repository and import **Youer 1.21.1 - Minecraft** (`youer`).
4. Set the EULA to true, then click **Install** and **Start**.

PufferPanel caches a cloned repository for about 5 minutes. If this repository was already added while it still contained Mohist 1.20.1, remove it and add it again, or wait 5 minutes and refresh the templates. The old Mohist template is gone.

## License

Apache License 2.0, the same license as the official PufferPanel templates.
