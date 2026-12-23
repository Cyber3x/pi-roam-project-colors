# Project colors

A Pi Roam plugin to color projects in the sidebar: the name, the folder icon and, if you like, the sessions too.

![Projects and their sessions in the sidebar, each project in its color](screenshot.png)

## Install

In **Plugins → Add plugin**, paste the following source, review it and install:

```text
git:github.com/Cyber3x/pi-roam-project-colors@main
```

Then right-click a project in the sidebar and choose **Color…**.

- **Requirements:** Pi Roam 1.10 or later in the 1.x series.
- **Updates:** `@main` follows the branch when you update the plugin. To stay on one version, replace `@main` with a
  commit. Install only sources you trust: plugin code runs on the server.

## Use

Right-click a project (or use its ⋯), choose **Color…** and pick one of eight. **None** takes the color away.

- Colors are yours alone: other people on the same Pi don't see them. They follow you to every browser you sign in on.
- To color a project's sessions too, turn on **Your settings → Preferences → Project colors → Color sessions too**. Pinned
  sessions, listed apart from their project, keep their look.
- Where the sidebar shows a chevron in the folder's place (under the pointer, and on phones), only the name is colored.

## After a Pi Roam update

The menu item, the folder icon and the stored colors use Pi Roam's own extension points. Two things rest on the sidebar's
internal markup, so an update may break them: the names' color, and the folder showing as open.

## License

MIT
