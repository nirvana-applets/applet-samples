# Applet samples

A multi-applet repository: two web applets in nested folders, released independently from one repository. It shows the layout and gives [Moksha](https://github.com/nirvanacp/moksha) something to install from a repository, a folder or a file link.

These samples have not been ported to the Moksha SDK. They build with the retired `hacklet` package from npm. For a new applet run `npm create moksha-app@latest` and follow [MStack](mstack/START.md).

| Applet | Folder | Website |
| --- | --- | --- |
| `sample-example` | [web/sample-example](web/sample-example) | https://example.com |
| `sample-hn` | [web/news/sample-hn](web/news/sample-hn) | https://news.ycombinator.com |

## Layout

- The root holds git, `.github/workflows/`, `package.json` (which names `hacklet` and lists the applet folders in `workspaces`) and the one `package-lock.json`.
- Each applet folder holds its `applet.json`, `package.json`, `src/` and `published/`.
- Each applet is tagged `<id>/v<version>`, such as `sample-hn/v0.1.0`. A push to `main` releases every applet whose version has no tag yet.

## Install in Moksha

In Moksha, add an applet from any of these links:

- `https://github.com/nirvana-applets/applet-samples` offers both applets.
- `https://github.com/nirvana-applets/applet-samples/tree/main/web/news` offers `sample-hn`.
- `https://github.com/nirvana-applets/applet-samples/blob/main/web/sample-example/applet.json` offers `sample-example`.

## Build

```sh
npm install
npx hacklet applet applets .
npx hacklet applet check web/news/sample-hn
npx hacklet applet build web/news/sample-hn
```

## License

[MIT](LICENSE)
