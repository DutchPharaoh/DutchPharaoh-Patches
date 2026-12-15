# DutchPharaoh Patches

[Morphe](https://morphe.software) patches for **Gearslip**, **Sofascore** and **Waze**, in one source.

## ➕ How to use these patches

Click the button below, or add this repository to Morphe Manager: https://github.com/DutchPharaoh/DutchPharaoh-Patches

<a href="https://morphe.software/add-source?github=DutchPharaoh/DutchPharaoh-Patches&name=DutchPharaoh%20Patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

Morphe Manager shows each app's patches when you patch that app.

| App | Package | Supported version | APK |
| --- | --- | --- | --- |
| [Gearslip](https://github.com/twinksoftware/Gearslip) | `app.seb3thehacker.gearslip` | `0.4.0-alpha` | official universal APK |
| Sofascore | `com.sofascore.results` | `26.11.23` | APKMirror bundle (`.apkm`) |
| Waze | `com.waze` | `5.27.4.900` | APKMirror bundle (`.apkm`) |

A patched APK has a different signature, so it cannot update an official installation.

> These patches used to live in three repositories: `DutchPharaohGearslip`, `SofaScore` and `De-Waze-Patches`.
> If you added one of those as a source, replace it with this one.

## 🩹 Patches list

<!-- PATCHES_START -->
> **[v2.0.0](https://github.com/DutchPharaoh/DutchPharaoh-Patches/releases/tag/v2.0.0)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`main`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**17 patches** across **3 apps**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Full details](PATCHES.md)

| # | App | Patches | Version | Package |
|---|---|---|---|---|
| 1 | [**Gearslip**](PATCHES.md#gearslip-appseb3thehackergearslip) | 13 | `0.4.0-alpha` | [`app.seb3thehacker.gearslip`](https://play.google.com/store/apps/details?id=app.seb3thehacker.gearslip) |
| 2 | [**Sofascore**](PATCHES.md#sofascore-comsofascoreresults) | 2 | `26.11.09`, `26.11.03` | [`com.sofascore.results`](https://play.google.com/store/apps/details?id=com.sofascore.results) |
| 3 | [**Waze**](PATCHES.md#waze-comwaze) | 2 | `5.27.4.900` | [`com.waze`](https://play.google.com/store/apps/details?id=com.waze) |
<!-- PATCHES_END -->

## 🚗 Gearslip

Based on JohninNL's Gearslip patches from `nl-morphe-patches`.

| Patch | What it does |
| --- | --- |
| **High resolution video** | On cars whose touchscreen reports a smaller size than their best video format, such as the 2025 Hyundai Kona (touch 800x480, video up to 1920x1080), Gearslip picks the 800x480 format and the car upscales it. This patch picks the largest offered format up to 1920x1080; the car sends touches in that format's coordinates, so Gearslip's own touch handling stays as it is. A resolution set in `vehicles.json` still wins. Set **Screen size** to **From the car**. |
| **Nav bar pin limit** | Lets you pin 5 apps to the car's nav bar instead of 3 (option: 4, 5 or 6). |
| **24-hour arrival time** | Shows the arrival time of navigation apps as 21:03 instead of 9:03 p.m. |
| **Waze map buttons** | Keeps Waze's trip bar on the right edge of the map clear. For Waze only, the report button moves to the front of the top row (left of search), the zoom button moves to the bottom right, and the pan button is removed. Dragging the map still works. |
| **Waze hide sound button** | Removes Waze's sound button from the top row. Its place stays free, so the other buttons don't move and the De-Waze alerts bar can start in the top-right corner. |
| **Notifications button** | Adds a bell to the car's nav bar, left of the clock, that opens a screen with only the phone's notifications. It lights up when a notification comes in, until the notifications have been on screen (here or on the dashboard). The dashboard (weather, agenda, notifications) stays as it is. |
| **Audio with a locked phone** | With audio through Gearslip, the car stays silent when the phone is still locked as it connects: Android's audio consent never reaches Gearslip behind the lock screen. Gearslip now shows over the lock screen only for that moment, then steps aside to the lock screen again. |
| **Lanes image** | Shows the lanes image a navigation app sends (as Android Auto does) instead of Gearslip's own drawing of the lane list. Waze puts one placeholder lane, a right arrow, in that list at every turn; the real lanes are only in the image. |
| **No route auto-start** | Removes the 5-second countdown on the Go button of a route preview (alternative routes in Waze), so the route only starts when you tap Go, as in Android Auto. |
| **Wireless video quality** (off by default) | Over a wireless connection Gearslip sends 30 fps at about a third of the cable's bitrate (at most 8 Mbit/s). This sends 60 fps when the car offers it, at 60% of the cable's bitrate (at most 15 Mbit/s). Use it with Adaptive video quality on. |
| **Directions on the car's dashboard** | Shows the directions on the car's instrument cluster, as Android Auto does: claims the car's navigation focus while an app navigates, and sends the turns and distances in the newer messages (0x8006 / 0x8007) that cars on protocol 1.6+ read, such as Hyundai and Kia. |
| **Waze pinch to zoom** | Pinch to zoom works in Waze, as in Android Auto. Gearslip sends both a scroll and a zoom for every pinch step, and every scroll ends Waze's pinch. For Waze only, Gearslip now sends just the zoom while you pinch. Other apps are unchanged. |

### Status of JohninNL's Gearslip-related patches

| Patch (JohninNL) | Status in this repository |
| --- | --- |
| Gearslip: **Keep music player entries** | Ported to `0.4.0-alpha`. Still needed: Gearslip 0.4 shows only the car Settings screen for apps such as YT Music Morphe and drops their music player. |
| Gearslip: **Hide apps from drawer** | Not ported. Built into Gearslip `0.4.0-alpha` (Apps card on the phone). |
| Gearslip: **Control car display density** | Not ported. Built into Gearslip `0.4.0-alpha` (Car display density under Screen). |
| YouTube Music: **Gearslip music browser support** | Not needed. The official Morphe YouTube Music Android Auto patches (third-party apps) already allow any media browser client, Gearslip included (checked on YT Music 9.30.53 with Morphe Patches 2.5.0-dev.7). |
| WuPlay Mobile: **Add Gearslip car interface** | Not included. |

## ⚽ Sofascore

| Patch | Description |
|---|---|
| **Show team logos in full standings** | In *Standings*, the compact view shows the club logo before the team name, but the full view (P, W, D, L, goals, points) and the form view drop it. Sofascore only shows the logo there when the table is at least 580dp wide, which in practice means tablets. This patch shows it in every view. The header row is adjusted the same way, so the columns stay lined up. |
| **Show goal difference in full standings** | Adds the goal difference column (*Diff*) after the goals column in the full view, as in the compact view. Sofascore drops it there for football (it only keeps it for handball, rugby, water polo, basketball and baseball). The column is only shown when the table has goal-difference data; the header row uses the same column list. The values shrink their text (8–12sp) to fit, so the table does not scroll sideways. Column titles are kept on one line, so a title such as *PTS* shrinks a little instead of wrapping to *PT / S* (in the Compose table of the standings tab, `tmm.c` in 26.11.23, by setting `softWrap = false`, `maxLines = 1` and an auto-size of 6–12sp on the title `Text`). |

### How it works

Since 26.11.23 the standings tab is drawn with Compose. Its table (`jmm.invoke` in 26.11.23) computes `showLogo = maxWidth >= 580.dp`; the patch changes that `580f` into `0f`, so the rows show the logo and the header keeps the 32dp for it. The method is found by the `580f` literal followed by the `Dp` compare and `if-ltz`.

Other screens still use the older view-based table. There the row binder (`ha9.F` in 26.11.23) loads the logo with a static `(ImageView, int)` call and then, in the full and form views, calls `logo.setVisibility(GONE)`. The patch sets the logo back to `VISIBLE` right after both of those calls. The header binder (`ha9.E`) makes the team-name column `logoSpace + 108` dp wide, where `logoSpace` is 32 only in the compact view; the patch replaces that sum with the constant 140, so the columns line up. Both methods are found by their shape (static, parameter types) and a string (`"OTL"` for the row, `"#"` for the header), and the patch fails if it does not find exactly two GONE calls and one `+108`.

For the goal difference, the patch removes the `column == SCORE_DIFF -> skip` branch in the method that builds the column lists (`nnm.invokeSuspend` in 26.11.23), found by its `Set.contains` / `if-eq` instruction pattern and the strings `" - "`, `"AFC East"` and `"NFC West"`.

On a very narrow screen with many columns, the logo takes 32dp from the team name; the team name keeps its minimum width of 108dp.



## 🗺️ Waze

- **Favorites on map**: always shows your favorites as stars with their name on the map,
  on the phone and in Android Auto, also when you are not navigating.
  Home and work are left out, because Waze already shows those.
- **Alerts bar in Android Auto** (experimental): a vertical bar on the right of the Android Auto
  map with the reports on your route in the next 10 km (speed cameras, police, accidents, jams,
  hazards, closures). Your car is at the bottom; the higher an icon, the farther away it is, with
  the distance to its left (in steps of 100 m).
  In a section control zone (trajectcontrole) a pill above the speedometer shows the speed limit,
  your average speed so far (green, orange or red) and the distance left.
  The bar's position is tuned for one car screen so far.

The Waze patches rely on obfuscated Waze internals, so every new Waze version needs a check before it is added.

### Development notes

#### Favorites on map

The patch adds three small hooks; all logic lives in
`extensions/extension/src/main/java/app/dutchpharaoh/extension/waze/FavoritesOnMapPatch.java`.
If the stars do not show, check `adb logcat -s WazeFavoritesOnMap`.

#### Alerts bar in Android Auto

Waze's map engine renders and swaps the car map natively, so the bar cannot be drawn into its frames.
Instead the patch hooks Waze's Android Auto `SurfaceCallback` and hands Waze an intermediate surface;
the extension copies each map frame onto the real car surface with the bar on top (one extra GPU copy
per frame; touch input is unaffected). The bar is only shown while navigating, because without a route
Waze puts extra buttons where the bar would go. Its size is in dp, and it follows the right edge of
the visible area that Android Auto reports, so it stays in the button column in split screen too. The reports come from `RtAlertsNativeManager.getRtAlertsOnRoute()`, polled every
2 seconds while the car map is visible; speed cameras (types 1000 and up) are included too.
Code: `RouteAlertsBarPatch.java` (hooks, data and painting) and `BarGl.java` (compositor and layout).
The average speed pill (`AverageSpeedZone.java`) uses Waze's zone callbacks
(`NavigationInfoNativeManagerBase.onAverageSpeedCamZone*JNI` and the segment insights) for the distance
left; Waze does not report the average, so it is the distance driven since the zone started divided by
the time. The speed limit comes from Waze's speedometer state. The compositor draws the pill too.
To simulate a zone: `adb shell setprop log.tag.DeWazeAlertsBar DEBUG`, restart Waze, then
`adb shell am broadcast -a app.dewaze.ZONE_TEST -p com.waze --ei left 5000 --ei limit 100`
(send a lower `left` a few seconds later; `--ez clear true` ends it).
Test without a car with the Android Auto Desktop Head Unit (DHU) from the Android SDK.
Logs: `adb logcat -s DeWazeAlertsBar`.

## 🛠️ Building

Building needs a GitHub token with `read:packages` for the Morphe registry; see the
[Morphe patcher setup](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/2_1_setup.md)
(`gpr.user` and `gpr.key` in `~/.gradle/gradle.properties`, or `GITHUB_ACTOR` and `GITHUB_TOKEN`).
The `Release` workflow builds and publishes a release on every push to `main` or `dev`
using conventional commits (`feat:`, `fix:`); on other branches it only checks that the project builds.

```bash
./gradlew :patches:buildAndroid
```

### Layout

- `patches/src/main/kotlin/app/dutchpharaoh/patches/<app>/<feature>/`: one folder per patch
  (the patch itself plus its fingerprints), per app (`gearslip`, `sofascore`, `waze`).
- `patches/src/main/kotlin/app/dutchpharaoh/patches/shared/Constants.kt`: the supported app versions.
- `extensions/extension/src/main/java/app/dutchpharaoh/extension/<app>/`: the Java code the patches call at runtime.

## 📜 License

GPLv3, see [LICENSE](LICENSE). Based on the [Morphe patches template](https://github.com/MorpheApp/morphe-patches-template);
see [NOTICE](NOTICE) for the Morphe naming notice.
