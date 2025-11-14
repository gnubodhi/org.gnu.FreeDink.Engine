# org.gnu.FreeDink.Engine (Flatpak)

Flatpak packaging for [GNU FreeDink](https://www.gnu.org/software/freedink/), a free and portable game engine for the classic action RPG **Dink Smallwood**.

This Flatpak:

- builds the GNU FreeDink engine from source
- includes the free replacement game data
- enables Ogg Vorbis, FLAC, MOD and MP3 music via SDL2_mixer
- lets users drop original Dink data and D-Mods into their home directory

Maintainer: **gnubodhi**

---

## Build & Install (locally)

```bash
# Clone this repository
git clone https://github.com/YOUR-USER/org.gnu.FreeDink.Engine.git
cd org.gnu.FreeDink.Engine

# Build and install to your user Flatpak repo
flatpak-builder --user --install --force-clean build-dir org.gnu.FreeDink.Engine.yml

# Run the game
flatpak run org.gnu.FreeDink.Engine
