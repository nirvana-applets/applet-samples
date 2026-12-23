# Sample HN

An applet over https://news\.ycombinator\.com. The current state is in [.specs/current.md](.specs/current.md).

## Build

```sh
npm install
npm run check
npm run build
npx hacklet applet dev install . --device <serial>
```

This applet has not been ported to the Moksha SDK yet. Its build uses the retired `hacklet` package from npm. New work follows [MStack](../../../mstack/START.md).
