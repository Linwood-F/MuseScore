# Building customized MuseScore on Windows

Baseline: MuseScore 4.7.7, tested December 2026. This is a private build for MIDI playback on PianoDisc through MusicalPi. The procedure starts from an official release tag and reapplies the small customizations, rather than merging the historical 4.1 branch.

## 1. Known working environment

- Windows x64; Visual Studio Community 2026 with Desktop development with C++ and Windows SDK. CMake generator: `Visual Studio 18 2026`.
- Qt 6.10.2, MSVC2022 64-bit package (`C:\Qt\6.10.2\msvc2022_64`); Qt Creator 21.
- Git for Windows **2.56.1.windows.1** (`C:\Program Files\Git\cmd\git.exe`) and standalone CMake **4.4.4** (`C:\Program Files\CMake\bin\cmake.exe`). These are on PATH in PowerShell. Do not inadvertently select an older CMake bundled with Qt. Install the Visual Studio C++ desktop workload and Windows SDK; use an x64 Visual Studio Developer PowerShell if needed.
- Qt installation: select MSVC2022 64-bit, Qt 5 Compatibility Module (Core5Compat), and Qt Network Authorization, in addition to the base Qt kit. See the [upstream Qt installation guide](https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator) for release-specific modules. The full installed component list was not inventoried.
- Build configuration: `RelWithDebInfo`; source folder: `%USERPROFILE%\Documents\MusescoreMyRepository\MuseScore-4.7.7`; external build folder: `C:\MSBuilds\4.7.7`. The working CMake cache has `CMAKE_GENERATOR_PLATFORM` empty (default architecture); the Qt kit and actual build are 64-bit. Do not change generator/platform inside an existing build cache.
- A short build path avoids Windows path-length problems. Follow the **target release's** build requirements for future versions rather than assuming the same Qt or compiler version is appropriate.

## 2. Source and Git

The fork is `https://github.com/Linwood-F/MuseScore.git` (`origin`); official MuseScore is `https://github.com/musescore/MuseScore.git` (`upstream`). `custom-4.7.7` contains two functional commits on top of `v4.7.7`:

| Commit | Purpose |
| --- | --- |
| `b62ceac94e` | Relative note velocity, centered at 64 |
| `a33c8d9c95105d2afa9ed2290f9dd8002f77a42e` | Export measure markers in playback order |

The legacy `master` branch contains older customizations; do not merge it into a new release. The active 4.7.7 checkout is an independent clone, not a linked worktree.

For a future release (example only: `v4.8.0`), from a parent directory, create an independent checkout. Substitute the real tag and version:

```powershell
git clone --branch custom-4.7.7 https://github.com/Linwood-F/MuseScore.git MuseScore-4.8.0
cd MuseScore-4.8.0
git remote add upstream https://github.com/musescore/MuseScore.git
git fetch upstream --tags
git switch -c custom-4.8.0 v4.8.0
```

First install the new release’s dependencies, configure, build and run the unmodified release using sections 3 and 6 (back up the development profile before launching). Then apply the two functional commits, in order:

```powershell
git cherry-pick b62ceac94e
git cherry-pick a33c8d9c95
git log --oneline v4.8.0..HEAD
git diff --stat v4.8.0
```

If a cherry-pick conflicts, inspect and adapt the changed source to the new APIs. Do not blindly accept an old file wholesale. `git cherry-pick --abort` returns to the state before that cherry-pick if necessary. Use `git cherry-pick --continue` after resolving and staging conflicts. Keep the functional commits separate. For later upgrades, use the two validated commits from the most recent customized branch if they have been adapted.

## 3. Configure, build and install

### Dependencies (fresh checkout)

Read the [upstream developer setup](https://github.com/musescore/MuseScore/wiki/Set-up-developer-environment) and [Windows dependency instructions](https://github.com/musescore/MuseScore/wiki/Install-dependencies#dependencies-archive) for the target release. In 4.7.7 we downloaded the official 64-bit precompiled dependencies archive and extracted it with 7-Zip into the source checkout. The resulting layout was:

```text
MuseScore-4.7.7/
  dependencies/
    include/
    libx64/
    libx86/
```

Do not nest `dependencies/dependencies`. The specific archive filename used in 2026 was not recorded; get the appropriate archive from the linked upstream instructions, not an old copy chosen blindly. Dependencies are ignored by Git and are not restored by cloning. They are not submodules. Keep the currently working dependencies until the replacement is tested.

### Local overrides

In the source root, create the ignored local file `build_overrides.cmake`. These are the exact working 4.7.7 settings; adjust the Qt and build folder for a new release:

```cmake
set(ENV{QTDIR} "C:/Qt/6.10.2/msvc2022_64")
set(CPUS 16)
set(ALL_BUILDS_PATH "C:/MSBuilds")
set(BUILD_FOLDER "4.7.7")
```

### First build

The upstream `build.cmake` script is unmodified. For a **new, empty build directory**, the following is the proposed shortened procedure, based on the verified 4.7.7 script's support for configure arguments. It enables Qt deployment from the beginning:

```powershell
cmake -P build.cmake install "-DMUE_RUN_WINDEPLOYQT=ON"
```

This single invocation configures, builds and installs. Check `$LASTEXITCODE` (zero means success). The script chooses `Visual Studio 18 2026` automatically with CMake 4.4.4, and defaults to `RelWithDebInfo`. It also sets the Qt executable path from `QTDIR`. The combined first-build command is derived from source, not a separately tested clean build.

The sequence actually used successfully in 2026 was:

```powershell
cmake -P build.cmake configure
cmake -P build.cmake install
# After the build succeeded, correct the missing Qt DLL deployment:
cmake -S . -B C:/MSBuilds/4.7.7 "-DMUE_RUN_WINDEPLOYQT=ON"
cmake -P build.cmake install
```

`MUE_RUN_WINDEPLOYQT=ON` fixed the missing Qt6NetworkAuth.dll at launch. A critical detail: `build.cmake` only explicitly configures when no `CMakeCache.txt` exists. To change an option in an existing cache, use the direct `cmake -S ... -B ... -D...` command as above, not merely an extra argument to `build.cmake install`. Check the release's script and options if these have changed. Do not delete a working cache without a reason.

Verify the important cached settings:

```powershell
Select-String -Path C:\MSBuilds\4.7.7\CMakeCache.txt `
    -Pattern '^(CMAKE_GENERATOR|CMAKE_GENERATOR_PLATFORM|CMAKE_BUILD_TYPE|CMAKE_INSTALL_PREFIX|MUE_RUN_WINDEPLOYQT|Qt6_DIR):'
```

Expected: generator `Visual Studio 18 2026`, platform empty, build type `RelWithDebInfo`, install prefix `C:/MSBuilds/4.7.7/install`, deployment `ON`, and Qt6_DIR `C:/Qt/6.10.2/msvc2022_64/lib/cmake/Qt6`.

Back up the development application profile (section 6) **before first launching a newer version**. Run the installed executable:

```powershell
& 'C:\MSBuilds\4.7.7\install\bin\MuseScore4.exe'
```

## 4. Qt Creator and routine development

Open the source root's `CMakeLists.txt` in Qt Creator. Use the Desktop Qt 6.10.2 MSVC2022 64-bit kit, x64 MSVC compiler, `RelWithDebInfo` configuration, and import the existing external build folder `C:\MSBuilds\4.7.7`. Select the detected x64 C and C++ MSVC compilers explicitly if Qt Creator reports missing compiler warnings. Do not create a second unrelated build just for the IDE. Consult the [upstream Qt Creator guide](https://github.com/musescore/MuseScore/wiki/Compile-in-Qt-Creator) if needed; exact clicks for importing the existing build were not recorded. Local IDE settings are not committed.

After a C++ implementation edit, no clean or manual reconfiguration should be necessary. Save files, close the running MuseScore executable (Qt Creator may stay open), and run from the source root:

```powershell
cmake -P build.cmake install
```

This is the preferred routine command: it builds incrementally with 16 jobs and installs the updated files. If compilation alone is desired, the tested alternative is:

```powershell
cmake --build C:\MSBuilds\4.7.7 --config RelWithDebInfo --parallel
```

Compilation alone is not a guarantee that the installed executable is refreshed. Run the install command before testing the installed copy.

Test the executable in `install\bin`, not a stale executable from a different build. Keep build folders, `dependencies/`, generated headers, local IDE files and `build_overrides.cmake` out of the functional commits.

## 5. Regression tests and backup

- `src/engraving/dom/note.cpp`: `Note::customizeVelocity()` scales explicit user velocity relative to 64, using `(velo * userVelocity() + 32) / 64` for integer rounding. Preserve neutral/unset behavior, the existing percentage-offset branch and clamping. Export a test score and inspect it with `midicsv.exe`. At underlying dynamics p = 49 and pp = 33, settings 32/64/96/127 gave 25/49/74/97 and 17/33/50/65 respectively. A setting of 65 on upper notes gave a one-unit increase in the tested passages. Check ordinary desktop playback and physical PianoDisc playback.
- `src/importexport/midi/internal/midiexport/exportmidi.cpp`: insert `META_MARKER` events (`Measure N`) on the first MIDI track in expanded repeat-list order, using playback ticks adjusted for pauses. Measure numbers use `no() + 1`. The single-track implementation worked with MusicalPi. Test ordinary measures, rests, repeats, alternate endings and numbering offsets; the latter edge cases were not exhaustively tested in 4.7.7.
- Export to a known filename: MuseScore may append `-piano` when exporting the piano part rather than the entire score. Inspect the file just generated, not an older export.

```powershell
.\midicsv.exe C:\junk\dynamicstest-piano.mid | Select-String 'Note_on_c|Marker_t'
```

Once tested, confirm the new branch and push it to the fork:

```powershell
git status --short
git log --oneline v4.8.0..HEAD
git push -u origin custom-4.8.0
git ls-remote --heads origin custom-4.8.0
```

Use the actual version. Git Credential Manager handles HTTPS authentication through the browser; GitHub does not accept ordinary passwords for Git pushes. Keep the previous working version until the replacement has been tested. GitHub backs up committed source, not local configuration or the installed binary.

## 6. Application configuration and cleanup

The custom development builds of 4.1 and 4.7.7 used the same `MuseScore4Development` profile, separate from the official `MuseScore4` profile. A new release using the same development channel may migrate those settings. Before launching it, close MuseScore and back up these locations if present:

```text
%APPDATA%\MuseScore\MuseScore4Development.ini
%LOCALAPPDATA%\MuseScore\MuseScore4Development
%USERPROFILE%\Documents\MuseScore4Development
```

Preserve the live development profile when deleting old source or build directories. Keep a known-good installed binary if rollback is important. Retain older GitHub branches as passive historical backups; there is no requirement to retain their local development environments.

## 7. Final state and scope

As of December 2, 2026, both functional commits were pushed and verified on GitHub. The old local 4.1 source tree and build were removed after confirming the new independent repository, rebuild and launch. The old `master` remains on GitHub; do not merge it into a newer release. Qt 5.15.2 was retained pending review of the separate MusicalPi project.

**Documentation status:** Tool versions, override file, cache settings, build/install sequence, incremental build, Git commits and ordinary playback tests are recorded from the working setup. The dependency extraction was performed, but the exact archive filename and full IDE import sequence were not recorded. The proposed one-command initial configure/build/install with deployment enabled is supported by the 4.7.7 script but not separately clean-build tested. Recheck upstream requirements at the next upgrade; unusual repeat/measure-number cases and extreme velocity clamping were not exhaustively tested.
