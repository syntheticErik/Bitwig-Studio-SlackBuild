# Bitwig Studio SlackBuild

This is the SlackBuild for Bitwig Studio pulled from SlackBuilds.org and repackaged for -current and for newer versions of Bitwig Studio (the slackbuild for stable has been locked at 5.1.9 for some time now)

# Changes from the build for -stable

In addition to a simple version number change, one line of the SlackBuild for -stable required alteration for building newer versions of Bitwig.

Line 37 in the build from Slackbuilds.org reads

```
bsdtar -xf bitwig-studio/data.tar.xz -C $PKG
```
This file was changed within the .deb at some point; line 38 in my repack reads

```
bsdtar -xf bitwig-studio/data.tar.zst -C $PKG
```

My repack is otherwise unchanged from the SlackBuilds.org version, all credit for the original to Antonio Leal and Martin Bångens.
