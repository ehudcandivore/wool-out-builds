# Wool Out: test builds

The newest Android and web build, on one page: https://ehudcandivore.github.io/wool-out-builds/

`play/`, `wool-out.apk` and `build.json` are made by `tools/make-builds.sh` in the game's own repository. Push them
here to publish them. `index.html` is the page around them, and is changed by hand.

Links to `level/` open in the app where it is installed. For that, Android reads
https://ehudcandivore.github.io/.well-known/assetlinks.json, which is in the repository `ehudcandivore.github.io`.
