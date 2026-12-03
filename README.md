# Nord Video

**Native video playback for Nord Software.**

Nord Video is the multimedia playback application
being developed for the Nord Software ecosystem.

Its purpose is to provide a focused viewing experience
with accessible playback controls and integration with
user-owned media.

## Current foundation

The inherited implementation uses libmpv and supports:

- Local video playback.
- Network streams.
- Subtitles.
- Folder playlists.
- Playback resumption.
- Seek-bar previews.
- Automatically hidden overlay controls.

## Design direction

Nord Video will adopt Nord Toolkit and the SoftGlass
design language.

The media itself should remain the primary visual focus,
with discoverable controls that minimize unnecessary
obstruction of the viewing area.

## Architecture

Nord Video should access local and remote media through
the appropriate host-platform and NordOS resource interfaces.

On NordOS, media discovery and document access should
integrate with the User Space architecture.

Future Nord Cloud media services may provide additional
sources without making cloud access necessary for
ordinary playback.

## Development status

The existing implementation retains its inherited
Cutefish Toolkit dependency.

Native integration, independent package identity and
cross-platform application validation remain development work.

## Existing implementation reference

The following documentation describes the inherited
implementation. Commands, executable names, screenshots,
dependencies and installation paths have not yet been
fully migrated to Nord identities.

Use an isolated development environment when testing
system integration or installation instructions.


The video player of Cutefish Desktop. It plays local files and network
streams through libmpv, with subtitles, folder playlists, resume and seek-bar
previews, behind overlay controls that hide while the video plays.

## Dependencies

Video Player uses cutefish-toolkit, libmpv and ICU.

```sh
sudo apt install cmake pkg-config libmpv-dev libicu-dev libgtest-dev
```

The tests make their sample clips with `ffmpeg`.

## Build and install

```sh
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
make
sudo make install
```

## Tests

```sh
cmake -DBUILD_TESTING=ON ..
make
dbus-run-session -- ctest --output-on-failure
```

## License

BSD-3-Clause; see [LICENSE](LICENSE).

## Related Nord projects

- [NordOS](https://github.com/serjykalstryke/NordOS)
- [Nord Toolkit](https://github.com/serjykalstryke/NordToolkit)
- [Nord Framework](https://github.com/serjykalstryke/NordFramework)

Original upstream history, copyright notices and
applicable licensing requirements are retained.
