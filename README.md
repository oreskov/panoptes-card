# Panoptes Card

A Home Assistant card for go2rtc camera streams. HD/SD switching, PTZ, a control panel you build yourself, digital zoom, several cameras in one card and a visual editor.

![Focus layout with a strip of cameras](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/overview.png)

- One or many cameras in one card: a large main camera with a strip of thumbnails, a grid, or one camera at a time.
- HD on the main camera and in fullscreen, SD on thumbnails and in the grid.
- Camera switching with 16 effects (plus random). The old picture stays until the new camera plays.
- Fullscreen for the whole card, with camera switching by arrows, thumbnails, swipe or arrow keys.
- A control panel per camera that you build yourself: switches, lights, selects, buttons, numbers and sensors, and buttons that run any action, in the panel or directly on the picture.
- PTZ with arrows you can style (look, size, color and placement), and a privacy mode with animated covers.
- Digital zoom with wheel, double click, drag and pinch.
- Picture fit (contain, fill or cover) for the card, for each camera and for fullscreen, also separately for phones and tablets.
- Startup animation, accent color, a camera label in nine styles, title and technical readout.
- A visual editor in English and Danish, following the Home Assistant language.

## Previews

| | |
|---|---|
| ![Grid layout](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/grid.webp) | ![Single camera with label](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/single.webp) |
| Grid | Single camera with a camera label |

The pictures use made-up scenes instead of real camera feeds.

**Camera label styles**

![Camera label styles](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/labels.webp)

## Requirements

- One of these integrations, installed and set up in Home Assistant. The card gets its streams through Home Assistant, so it also works from outside your home network (for example over Tailscale):
  - **Panoptes go2rtc** ([`oreskov/panoptes-go2rtc`](https://github.com/oreskov/panoptes-go2rtc)), the companion integration. Every user must be logged in to Home Assistant; administrators can see all go2rtc streams, and you choose which streams each of the other users may see. Needs only go2rtc. See [Panoptes go2rtc](#panoptes-go2rtc).
  - **WebRTC Camera** ([`AlexxIT/WebRTC`](https://github.com/AlexxIT/WebRTC)). Without any of them the card shows "Could not connect".
- go2rtc with your streams (the same stream names you use today, for example `front_door_hd`).
- **WebRTC Camera 3.7.0 or later:** from this version only Home Assistant **administrators** can open streams by name (`url:`) or use `server:`. This is a security change in the integration. Other users need Panoptes go2rtc or a camera entity (`entity: camera.front_door`). Use Panoptes Card 1.3.0 or later with WebRTC Camera 3.7.0.

## Installation

### With the Marketplace (Home Assistant 2026.11 or later)

[![Open your Home Assistant instance and show this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=oreskov&repository=panoptes-card&category=plugin)

Or do it by hand:

1. Open **Settings → Marketplace**.
2. Choose **Add from link** and enter `https://github.com/oreskov/panoptes-card`. Adding a repository this way requires signing in to GitHub with a device code. It only reads public information.
3. Find **Panoptes Card** and install it.
4. Reload the page with the cache cleared (Ctrl+F5). In the mobile app: Settings → Companion app → Clear frontend cache.

### With HACS (older Home Assistant versions)

1. Open HACS, open the menu (⋮) and choose **Custom repositories**.
2. Add `https://github.com/oreskov/panoptes-card` with the category **Dashboard**.
3. Download **Panoptes Card** and reload the page with the cache cleared.

Both place the file in `/config/www/community/panoptes-card/` and register the resource themselves. If you manage dashboard resources in YAML, they cannot add it for you. The install dialog then shows what to add manually, or follow the manual steps below.

### Manually

1. Copy `panoptes-card.js` to `/config/www/` (or a folder under it).
2. Go to **Settings → Dashboards → ⋮ (top right) → Resources → Add resource**
   - URL: `/local/panoptes-card.js`
   - Type: **JavaScript module**

   If the menu item is missing, turn on *Advanced mode* in your user profile.
3. Reload the page with the cache cleared.

When you update the file later, change the resource URL to for example `/local/panoptes-card.js?v=2`, so the browser fetches the new version.

### Add the card

Edit the dashboard, choose **Add card**, and search for **Panoptes**. Or add a manual card with YAML:

```yaml
type: custom:panoptes-card
cameras:
  - name: Front door
    streams:
      - url: front_door_hd
        name: HD
      - url: front_door_sd
        name: SD
```

Use the stream names from your own go2rtc. More examples are in [`example.yaml`](example.yaml).

## Panoptes go2rtc

Panoptes go2rtc is a small companion integration that sends your go2rtc streams to the card through Home Assistant, with the user's Home Assistant login:

- Administrators can see every stream in go2rtc.
- For each of the other users you tick the streams they may see (**Settings → Devices & services → Panoptes go2rtc → Configure**). A new stream in go2rtc is not shown to them until you tick it.
- The card can only ask for a stream by name, never for an address, another server or a template.
- It only needs go2rtc (started by WebRTC Camera, the go2rtc add-on, Docker or another machine). WebRTC Camera can stay installed next to it.

The card's setting **Connection** (`connection`, under **Advanced**) chooses the way:

| Value | What happens |
|---|---|
| `auto` (default) | Panoptes go2rtc when it is installed, otherwise WebRTC Camera. |
| `webrtc` | Always WebRTC Camera. |
| `panoptes` | Always Panoptes go2rtc. The card says so if it is not installed. |

Cameras with `entity:` always use WebRTC Camera. Panoptes go2rtc opens streams by name only. The go2rtc address is set in the integration, so `server:` is not used, and HLS is not available yet (MSE and WebRTC work).

A stream with an address (for example `rtsp://…`) or a camera with `server:` needs WebRTC Camera. Set `connection: webrtc` for it, because `auto` uses Panoptes go2rtc whenever it is installed. WebRTC Camera 3.7.0 and later only allows this for administrators.

## Several cameras

- **`layout`:** `auto` (default: focus + strip with several cameras, single with one), `focus` (one large camera and the others as thumbnails), `grid` (all the same size) or `single` (only the first camera).
- **Focus + strip:** click a thumbnail to make it the main camera. The cameras slide into place (turn off with `animations: false`). The strip sits to the right or at the bottom (`strip: auto` chooses from the card width and the number of thumbnails).
- **Grid:** `grid_columns` 1 to 4 (automatic from the width). Clicking a tile opens it in fullscreen.
- **HD only where it matters (`auto_quality`, on by default):** the main camera, single and fullscreen use the first stream (HD). Thumbnails and grid use the last (SD). Write HD first and SD last. The quality button on the main camera can override this.
- Thumbnails and grid tiles show only the picture and the title. Buttons, PTZ and zoom are on the main camera and in fullscreen.
- Every camera has its own `ptz:`. A `ptz:` at the top of the card applies to the first camera.

## Switching camera and quality

![Switch effects: cube, glitch, ripple, mosaic, color wash and roll](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/effects.webp)

When you switch camera, the old picture stays frozen until the new camera plays, and then the card changes with the chosen effect. The same goes for switching between HD and SD: the picture stays frozen until the new quality plays and then fades over, while the quality button pulses briefly. The speed follows `intro_speed`.

The effect is chosen under **Layout** and applies to both Single and Focus + strip. In Single, Slide pushes the picture out to the side. In Focus + strip, Slide moves the tiles into their new places. All other effects change the tiles at once and play the effect on the new main camera. `animations: false` turns off all switch effects in Focus + strip.

Values for `switch_effect`:

| Value | Effect |
|---|---|
| `soft` | Soft transition |
| `slide` | Slide |
| `zoom` | Zoom |
| `flip` | Flip |
| `pixel` | Pixel |
| `cube` | Cube (3D): both cameras on the sides of a rotating cube |
| `push` | Push: the new camera slides in over the old one |
| `spin` | Spin and zoom |
| `roll` | Roll: the old camera rolls up |
| `blur` | Blur |
| `glitch` | Glitch with color shift and disturbed stripes |
| `mosaic` | Mosaic: squares flip in random order |
| `noise` | Noise: a short burst of TV noise with scanlines |
| `wash` | Color wipe: bands in the accent color sweep across (color) |
| `tint` | Color filter: the picture is tinted in the accent color and fades over (color) |
| `ripple` | Ripple: water waves with colored rings (color) |
| `random` | Random: a new effect at every switch |
| `none` | No effect |

The color effects follow the accent color (`accent_color`). The effects use still frames of the cameras, so the live video is never rotated or distorted. If a new frame cannot be taken, Soft is used.

## Carousel

With `carousel: true` the card switches between the cameras by itself. It pauses while you use the card (hover, touch, zoom or an open panel) and starts again after a few seconds without activity. It also pauses when the tab is hidden or the card is out of view. Cameras with privacy turned on are skipped. In the grid layout nothing happens. Turn it on under **Layout** in the editor.

The pause button (`carousel_pause`, on by default) lets you hold the carousel yourself. It sits in the top right by default, in the same row as the panel button and the quality button (HD/SD). `carousel_pause_position` moves it to any of the nine places (see "Placing things on the picture"). Press it again to continue. It is also available in fullscreen, and the pause is not saved when the page reloads.

## Fullscreen

Fullscreen covers the whole card, so you can switch camera without leaving fullscreen. It works in all layouts, including Grid and Focus + strip, and opens on the camera you pressed. Under **Layout** you choose how to switch (several can be combined):

- **Arrows and dots:** a pill at the bottom center.
- **Thumbnails along the edge:** small pictures with names. The pictures refresh every 4 seconds, and cameras that are not running right now show their latest picture.
- **Swipe** sideways on touch (not while zoomed in).
- **Arrow keys** left and right on a computer.

Switching uses the chosen switch effect. The carousel continues in fullscreen by default (`fullscreen_carousel`) and pauses as usual on zoom or an open panel. In the multi-camera layouts you can also close the connection to the cameras you cannot see while fullscreen is open (`fullscreen_pause_others`, off by default). That saves network and power, and the setting has no effect while the carousel runs in fullscreen. Not tested on iPhone and iPad: where the browser does not allow fullscreen for the whole card, only the video's own fullscreen is used, and switching camera in fullscreen is then not available.

## Control panel and privacy

Every camera can get a `control:` section with entities. A small button at the top right, next to HD/SD, opens a panel over the picture (on narrow cards it opens from the bottom). The panel is shown only on the large camera and only with the entities you chose. Choose the entities in the editor under **Cameras**, and panel and cover under **Control**. If you choose one entity, the editor suggests the others from the name.

![The standard control panel open over the picture](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/panel.webp)

```yaml
cameras:
  - name: Driveway
    streams: [{name: HD, url: driveway_hd}]
    control:
      privacy: switch.camera_driveway_privacy
      preset: select.camera_driveway_move_to_preset
      patrol: switch.camera_driveway_preset_patrol_mode
      patrol_mode: select.camera_driveway_patrol_mode
      light: light.camera_driveway_floodlight_timed
```

- **Privacy:** a switch. When it is on, the other controls in the panel are hidden, the PTZ ring is hidden, and the picture is covered. The cover is chosen with `privacy_cover`: `black` (default), `blur`, `network`, `stream`, `radar`, `cams`, `clock` or `none`. The animations use the startup color and only run while the camera is in view. Small cameras (thumbnails and grid) animate too, unless `privacy_cover_small: false`.
- **Presets:** optional. `preset_style`: `auto` (buttons up to six, then a dropdown), `buttons` or `dropdown`.
- **Patrol:** a switch and a direction (Horizontal/Vertical). While the patrol runs, the PTZ ring is hidden.
- **Light:** turns the floodlight on and off.
- `control_panel: false` hides the panel button completely (the cover still works).

### Your own panel elements

By default the panel shows the five controls above. With `panel_mode` on the camera you can build the panel yourself, per camera. In the picture below the panel is a grid, and three elements sit directly on the picture (the lamp and the siren as icons, the temperature with its value):

![Your own panel as a grid, with elements on the picture](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/custom.webp)

The options:

- `panel_mode: default` is the standard panel from `control:` (nothing to set).
- `panel_mode: extra` is the standard panel plus your own elements.
- `panel_mode: custom` is only your own elements.

The elements are listed in `panel_items`. In the editor, "Insert standard elements" recreates the standard panel as editable rows, and the copy button copies the list to other cameras.

```yaml
cameras:
  - name: Driveway
    streams: [{name: HD, url: driveway_hd}]
    panel_mode: custom
    panel_items:
      - type: privacy                       # the privacy switch (uses control.privacy)
      - entity: light.driveway_floodlight   # a switch, light, select, button, number ...
        name: Floodlight
        icon: mdi:lightbulb
        display: light-slider               # how it looks (see below)
        color_on: "#ffb000"
        on_picture: top-left                # also directly on the picture (nine places, see below)
        pic_show: name_icon_value           # what the picture shows (see below)
      - entity: select.driveway_mode
        display: chips
        hide_ptz: true                      # hide the PTZ ring while this is on
```

- **Entities:** `switch`, `input_boolean`, `light`, `fan` (toggle), `select`, `input_select` (choose an option), `button`, `input_button` (press), `script`, `scene` (run), `number`, `input_number` (slider) and read-only `sensor`, `binary_sensor`.
- **display:** `auto` (the card chooses), `toggle`, `light-slider`, `select`, `chips`, `dropdown`, `button`, `slider` or `value`.
- **Item settings:** `name`, `icon`, `color` and `color_on` (a color), `in_panel` (default `true`), `on_picture` (`none` or one of nine places, see below), `pic_show` and `hide_ptz`.
- **pic_show:** what an element shows on the picture. Default: only the icon on switches and buttons, icon and value on read-outs. Other choices: `icon`, `value` (status only), `icon_value`, `name_icon_value` and `name`. Buttons have no status, so they keep their icon.
- **Status text:** the status is shown in Home Assistant's own wording and language (for example "Off" or "Slukket").
- **Copy a whole panel:** under the element list, "Copy panel" stores the camera's panel and "Paste panel" puts it on another camera, also on another dashboard. If pasting does not work in your browser, a text box appears where you paste the copied text. A camera with the standard panel has nothing to copy until you press "Insert standard elements". The entity names follow along, so change them on the new camera.
- **On the picture:** `on_picture` puts an element directly on the picture, on the large camera and in fullscreen. The places are `top-left`, `top`, `top-right`, `middle-left`, `center`, `middle-right`, `bottom-left`, `bottom` and `bottom-right` (`top-center` and `bottom-center` also work, and `left` and `right` mean `top-left` and `top-right`). Select and slider elements on the picture are read-only.
- **Several elements in one place:** they stand together, in a column at the sides and in the middle, and in a row at the top and bottom. They share the place with the title, the buttons and everything else placed there, and nothing overlaps (see "Placing things on the picture"). If there is no room, the rest moves into the panel.
- **Services:** without an action the card only calls a few services: switch on/off, select option, button press, script and scene on, number set value and light brightness. Anything else comes from an action you choose (see below).

### Actions

An element can run an action when you tap it. It is set with `tap_action`, in the editor under **Action on tap**. An element does not need an entity if its action does not use one, so a button can just do something.

```yaml
panel_mode: custom
panel_items:
  - name: Say hello                   # no entity, just a button
    icon: mdi:bullhorn
    on_picture: top-left
    tap_action:
      action: perform-action
      perform_action: tts.speak
      target: {entity_id: tts.home_assistant_cloud}
      data: {media_player_entity_id: media_player.hall, message: "Hello"}
  - name: Garage
    icon: mdi:garage
    display: button                   # one button with icon and name
    tap_action:
      action: navigate
      navigation_path: /lovelace/garage
  - name: Vacuum
    icon: mdi:pause
    button_text: Pause                # text on the small button in the row
    tap_action:
      action: perform-action
      perform_action: vacuum.pause
      target: {entity_id: vacuum.hall}
  - entity: sensor.driveway_temperature
    tap_action: {action: more-info}   # tap to open the entity's history
```

- **action:** `perform-action` (call a service, with `perform_action`, `data` and `target`), `toggle`, `more-info` or `navigate` (with `navigation_path`). `call-service`, `service` and `service_data` are also accepted.
- **Without an entity:** only `perform-action` and `navigate` work. `toggle` and `more-info` need the element's entity.
- **With an entity:** the action replaces the automatic behavior of switches, lights, buttons and sensors. The element is then a button, but it is still shown as on when the entity is on, so `color_on` works. Selects and numbers keep their own list or slider.
- **Icon:** without an `icon`, an element with `perform-action` and no entity uses the icon Home Assistant has for that action (for example the dock icon for `vacuum.return_to_base`). `toggle`, `more-info` and `navigate` get a fixed icon. If Home Assistant has no icon for the action, the card shows a neutral one. An `icon` you set always wins.
- **display:** how an element with an action looks in the panel. `row` (default) is a row with its name and a small button, `button` is one button with the icon and name, and `icon` is a round icon button. In the editor it is under **Shown as**.
- **button_text:** the text on the small button in the row (default "Press"). It is not used with `button` and `icon`.
- **On the picture:** an element with an action is an icon button, like a switch. `pic_show` can add its name.

### Panel look

These settings apply to the whole card (the Panel tab in the editor).

| Setting | Default | What it does |
|---|---|---|
| `panel_open` | `auto` | `auto` (under the button on wide cards, at the bottom on narrow ones), `under_button` or `bottom`. |
| `panel_layout` | `list` | `list` (one row per element) or `grid` (small tiles). |
| `panel_bg` | `glass` | `glass`, `solid` or `clear`. |
| `panel_opacity` | `0.82` | How see-through the glass is (0.3 to 1). |
| `panel_radius` | `14` | Corner radius in px (0 to 32). |
| `panel_width` | `230` | Width in px when the panel opens under the button (160 to 360). |
| `panel_color_on` | `accent` | Color for "on" in the panel and on the picture: `accent` or `custom` (see `panel_color_on_custom`). An element's own color wins. |
| `panel_color_on_custom` | | Your own color, for example `"#ff00ff"`. |
| `privacy_hides_others` | `true` | While privacy is on, hide all other elements. Set `false` to keep them visible. |

### Placing things on the picture

Everything on the picture stands in one of nine places: top, middle and bottom on the left, in the center and on the right. The names are `top-left`, `top-center`, `top-right`, `middle-left`, `center`, `middle-right`, `bottom-left`, `bottom-center` and `bottom-right`.

| What | Setting | Default |
|---|---|---|
| Title and status | `title_position` | `top-center` |
| Camera label | `cam_label_pos` (also `_small` and `_fs`) | `top-left` |
| HD/SD button | `quality_position` | `top-right` |
| Carousel pause button | `carousel_pause_position` | `top-right` |
| Panel button | `panel_button_position` | `top-right` |
| Button row (fullscreen, screenshot, picture-in-picture, sound) | `controls_position` | bottom, full width |
| Technical readout | `readout_position` | bottom, full width |
| Camera switch | `nav_position` | `bottom` |
| PTZ arrows | `ptz.pos` | `right` (middle right) |
| Panel elements on the picture | `on_picture` (per element) | |

Things in the same place stand after each other in a fixed order, and nothing overlaps: title, camera label, pause button, panel button, HD/SD button and camera switch in a row, then the readout, the button row, the PTZ arrows and the panel elements below (or above, at the bottom). A place that holds nothing takes no space, so an element placed top left sits in the corner when nothing else is there, and moves down when the title is placed there too.

Fine-tuning the distances: `title_offset` sets how far the top row stands from the top edge (default 14 px), and `cam_label_offset` and `cam_label_side` move the whole row the camera label stands in, so the label and everything beside it follow. Without `cam_label_offset` the label follows `title_offset`, so everything in the top row lines up. If the label stands lower than the HD/SD and pause buttons, a value in `cam_label_offset` is the reason: remove it to bring it back in line.

The places share the height of the picture. When there is no room for all panel elements on the picture, the rest go into the panel. The button row and the readout stay at the bottom over the full width until you give them a place.

`top`, `bottom`, `left` and `right` also work as names.

## Startup animation

When the card loads, a short startup plays. The picture appears only when the stream is actually running, and with several cameras they start one after another. Choose it in the editor under **Startup** (everything can be turned off):

- **Focus in** (default): the picture goes from blurred to sharp with a short light change. No text.
- **Boot text:** small lines of text with the camera name, stream and connection type, for example `PANOPTES // FRONT DOOR`, `CONNECTING front_door_hd ...`, `RTC OK`. Then the picture blinks in.
- **Frame draw:** a thin line draws itself around the edge of the camera and fades out while the picture appears.
- **Light bar:** a glowing line slides down over the picture and reveals it.
- **Circle:** the picture opens like an iris from the center.
- **TV on:** a glowing line in the middle expands like on an old tube TV.
- **Blinds:** horizontal blinds open and show the picture.
- **None:** no startup.

The color is chosen between the Home Assistant primary color (the default), ice blue, white, green, amber, red, violet or your own color (for example `#4fd8ff`). The speed is fast, normal or slow. The startup is not played if the operating system is set to reduced motion. If the camera has no connection, the picture (and the error message) is shown after at most 9 seconds.

---

## Settings

Everything can be set in the visual editor. Default values are not written to the YAML.

### Cameras and layout

| Setting | Default | What it does |
|---|---|---|
| `cameras` | | List of cameras. Each camera has `name`, `streams` and optionally `ptz` and `control`. An optional `label` is your own text for the camera label (max. 24 characters). Optional `video_fit` and `video_fit_fs` override the card's picture fit for that camera only (see below). |
| `layout` | `auto` | `auto`, `focus`, `grid` or `single`. See "Several cameras". |
| `switch_effect` | `soft` in Single, `slide` in Focus + strip | Effect when switching camera. See the list under "Switching camera and quality". |
| `camera_nav` | `true` | With `layout: single` and several cameras: arrows at the sides and dots at the bottom to switch camera. On touch you can also swipe. |
| `nav_position` | `bottom` | Placement of the camera switch: `sides` (one arrow on each side) or one of the nine places (`top-left` to `bottom-right`), where arrows and dots stand together in a pill. `bottom` is the bottom center. |
| `carousel` | `false` | Carousel: switches the shown camera automatically (layout Single, and the main camera in Focus + strip). |
| `carousel_interval` | `10` | Seconds between switches (3 to 600). The editor offers 5, 10, 15, 30 and 60. |
| `carousel_bar` | `true` | A thin line at the bottom that fills up toward the next switch. |
| `carousel_pause` | `true` | Pause button for the carousel, so you can hold it yourself. Only shown when the carousel is on. |
| `carousel_pause_position` | `top-right` | Placement of the pause button. |
| `fullscreen_nav` | `true` | Switch camera in fullscreen. When off, fullscreen shows only the camera you opened. |
| `fullscreen_nav_modes` | `[arrows, swipe, keys]` | How to switch in fullscreen: `arrows` (arrows and dots), `thumbs` (thumbnails), `swipe`, `keys` (arrow keys). |
| `fullscreen_carousel` | `true` | The carousel also switches camera in fullscreen. |
| `strip` | `auto` | Where the thumbnails sit in the focus layout: `auto`, `right` or `bottom`. |
| `grid_columns` | automatic | Columns in the grid (1 to 4). |
| `gap` | `8` | Space between the cameras in pixels (0 to 40). |
| `auto_quality` | `true` | HD only on the large camera, SD in thumbnails and grid. |
| `animations` | `true` | Gliding change when another camera becomes the main camera. |
| `aspect_ratio` | `16/9` | The shape of the picture box on the card: `16/9`, `4/3`, `21/9`, `3/2`, `1/1`, `9/16`, or your own such as `16/10` (choose **Custom** in the editor). The camera's own picture is not changed. |
| `video_fit` | `contain` | How the picture fills its box on the card (large camera, single view and grid tiles): `contain` shows the whole picture, with black bars if the shapes differ; `fill` stretches the picture to fill the box (it is distorted if the shapes differ); `cover` fills the box without distortion but cuts off the edges. Thumbnails always use `cover`. Can be set per camera, see below. |
| `video_fit_fs` | `contain` | The same choices, for fullscreen only. `fill` and `cover` make the picture fill the whole screen. |
| `video_fit_fs_touch` | `follow` | Fullscreen on phones and tablets (touch screens) only, for example `cover` to always fill the screen there while a PC keeps `video_fit_fs`. `follow` means the same as `video_fit_fs`. A camera's own `video_fit_fs` still wins over this card setting. Per camera, `video_fit_fs_touch` overrides everything else on touch screens. |
| `corner_radius` | the Home Assistant default | Corner radius in pixels (0 to 32) on the card and the camera frames. |

#### Picture fit per camera

Every camera can have its own picture fit (in the editor: open the camera, **Picture fit**). The first choice is **Follow the card**.

```yaml
type: custom:panoptes-card
aspect_ratio: 16/9
video_fit: contain          # the card default
video_fit_fs: cover         # fullscreen fills the screen
cameras:
  - name: Robot
    video_fit: fill         # this 4:3 camera fills the 16:9 box
    streams:
      - {url: robot, name: HD}
  - name: Front door
    streams:
      - {url: front_door_hd, name: HD}
```

### Playback

| Setting | Default | What it does |
|---|---|---|
| `streams` | | (Short form) A list of streams directly on the card, without `cameras:`. Each stream has `url` (go2rtc name; an address only with WebRTC Camera and only for administrators), `name`, `mode`, `media` and optionally `entity`. |
| `mode` | automatic | How the stream is fetched: leave empty for automatic (tries WebRTC, then MSE, HLS and MJPEG), or choose `webrtc`, `mse`, `hls` or `mjpeg`. Can also be set on a single stream. Under **Advanced** in the editor. |
| `muted` | `true` | Sound off by default. |
| `ui` | `own` | Buttons on the picture: `own` (the card's own buttons: fullscreen, screenshot, picture-in-picture, play, sound; the same on every device), `browser` (the browser's own player controls, only on the large camera, never on small tiles; they look different in every browser) or `none` (a clean picture, the browser's picture-in-picture button is hidden too). |
| `pip` | `auto` | Only with `ui: own`. Picture-in-picture: `auto` (the card's button only on a computer), `always`, `never` (hides only the card's own button), `own` (keeps the card's own button and hides the browser's, for example Firefox's small PiP button) or `off` (turns PiP off completely on the video). |
| `controls_position` | `auto` | Only with `ui: own`. Placement of the button row (fullscreen, screenshot, picture-in-picture, play, sound). `auto` is the bottom, over the full width. With one of the nine places the buttons stand together there. |
| `digital_zoom` | `true` | Zoom and pan with wheel, double click, drag and pinch. |
| `double_tap_zoom` | `true` | Double click (computer) and double tap (touch) zoom in and out. Can be turned off without losing wheel, drag and pinch. |
| `pause_offscreen` | `true` | Stops the stream when the card is out of view or the tab is hidden. Turned off, it keeps running out of view but still stops in a hidden tab. |
| `fullscreen_pause_others` | `false` | Multi-camera layouts: in fullscreen the cameras you cannot see close their connection and reconnect when they are needed. Saves network and processing power, but switching camera can take a moment longer, and the thumbnails in the bar stay still. Does not work together with the carousel in fullscreen. |
| `intersection` | `0.5` | How much of the card must be visible. `0` turns the pause off. |
| `background` | `false` | The stream never stops, not even out of view, in a hidden tab or hidden in fullscreen. Overrides `pause_offscreen` and `fullscreen_pause_others`. Uses more network and power. Picture-in-picture turns it on by itself while it is open. |
| `poster` | | go2rtc stream name or image URL shown while the stream loads. |
| `server` | | Another go2rtc address (rarely needed). Only with WebRTC Camera. |
| `connection` | `auto` | Which integration the streams come through: `auto`, `webrtc` or `panoptes`. See [Panoptes go2rtc](#panoptes-go2rtc). |

### Look

| Setting | Default | What it does |
|---|---|---|
| `accent_color` | `primary` | The accent color, used everywhere: startup, color effects, active buttons, markers and the number in the camera label. `primary` (the Home Assistant primary color, so the card follows your theme), `ice` (ice blue), `white`, `green`, `amber`, `red`, `violet` or `custom`. |
| `accent_color_custom` | | Your own color, used when `accent_color: custom`. Chosen with the color picker in the editor and saved as `#rrggbb` (YAML can also have `rgb(79 216 255)`). |
| `intro` | `focus` | Startup: `focus`, `boot`, `frame`, `scan`, `iris`, `tv`, `blinds` or `none`. |
| `intro_speed` | `normal` | `fast`, `normal` or `slow`. |
| `title_position` | `top-center` | Placement of the title: one of the nine places or `hidden`. |
| `quality_position` | `top-right` | Placement of the HD/SD button. |
| `readout_position` | `auto` | Placement of the technical readout. `auto` is the bottom, over the full width, above the button row. |
| `title_offset` | `14` | Distance of the title from the edge in pixels (0 to 100). |
| `readout` | | Technical readout at the bottom of the large camera. A list with `connection`, `resolution`, `fps`, `bitrate`, `clock`. The default is `connection`, `resolution`, `clock`. `readout: []` hides it. |
| `show_status` | `false` | Shows the connection type (RTC, MSE and so on) next to the name. |
| `still_size` | `medium` | Size of the still frames used by switch effects: `medium` (1280 px wide), `small` (640 px, lightest) or `full` (the video's full resolution). Under **Advanced** in the editor. |

### Camera label

A small label next to the title, by default `CAM 01` (the camera's place in the list). Off by default.

| Setting | Default | What it does |
|---|---|---|
| `cam_label` | `false` | Shows the label. |
| `cam_label_style` | `pill` | `pill` (dark rounded background), `tab` (filled tab in the accent color), `line` (text with a thin accent line below), `bar` (a short accent stroke in front), `text` (text only), `outline` (thin accent frame), `corners` (small corner brackets), `glass` (translucent and blurred) or `dot` (accent dot in front of the text). |
| `cam_label_color` | `auto` | Text color: `auto` (the style chooses), `white`, `accent` or `custom` (see `cam_label_color_custom`). With `accent` or `custom` the filled tab gets a dark background. |
| `cam_label_color_custom` | | Your own color (for example `"#ffb000"`) when `cam_label_color: custom`. |
| `cam_label_text` | `number` | What the label shows: `number` (CAM number) or `name` (the camera's name, so the label can replace the title; hide the title with `title_position: hidden`). A `label` on the camera always wins. |
| `cam_label_pos` | `top-left` | Placement on the large camera and in Single: one of the nine places or `hidden`. |
| `cam_label_pos_small` | `top-left` | The same for small tiles (strip and grid). |
| `cam_label_pos_fs` | `top-left` | The same for fullscreen. |
| `cam_label_offset` | follows `title_offset` | Distance from the top edge in px (0 to 100), and from the bottom edge when the label is at the bottom. Moves the whole row the label stands in, so everything beside it follows. |
| `cam_label_side` | `10` | Distance from the left or right edge in px (0 to 100) when the label is at a side. Moves the whole row the label stands in. |
| `cam_label_readout` | `false` | The technical readout at the bottom gets the same style and color as the label. |
| `cam_label_readout_color` | `own` | `own` (the readout uses the style's own colors) or `label` (the same text color and background as the label). Only relevant together with `cam_label_color`. |

`visibility` and `grid_options` (for example `columns: full`) are handled by Home Assistant and work as on any other card.

### Control panel

| Setting | Default | What it does |
|---|---|---|
| `control_panel` | `true` | Panel button for camera control (see "Control panel and privacy"). |
| `panel_button_position` | `top-right` | Placement of the panel button. |
| `preset_style` | `auto` | `auto`, `buttons` or `dropdown`. |
| `panel_*` and `privacy_hides_others` | | The look of the panel, see "Panel look". |
| `privacy_cover` | `black` | Cover while privacy is on: `black`, `blur`, `network`, `stream`, `radar`, `cams`, `clock`, `none`. |
| `privacy_cover_small` | `true` | Animation in the privacy cover also on thumbnails and grid tiles. |
| `privacy_cover_quality` | `normal` | Sharpness of the animated covers: `low` (saves memory), `normal` or `high` (follows the screen). Higher is sharper on sharp screens but uses more memory while privacy is on. |

## PTZ

PTZ is shown only if you set it up. The card calls a Home Assistant service when you press the arrows. For Tapo cameras these are the button entities:

```yaml
ptz:
  service: button.press
  data_left:
    entity_id: button.camera_driveway_move_left
  data_right:
    entity_id: button.camera_driveway_move_right
  data_up:
    entity_id: button.camera_driveway_move_up
  data_down:
    entity_id: button.camera_driveway_move_down
```

In the editor you choose one button, and the card suggests the other three if they are named `..._move_left/right/up/down`. `ptz.enabled: false` turns PTZ off without deleting the setup. `ptz.opacity` (0 to 1) controls how visible the arrows are.

### PTZ look

The arrows can be styled per camera, inside the camera's `ptz:`. All of it is also in the editor.

![PTZ arrows: ring, cross, and four large buttons in the theme color](https://raw.githubusercontent.com/oreskov/panoptes-card/main/images/ptz.webp)

| Setting | Default | Description |
|---|---|---|
| `style` | `ring` | `ring` (round plate), `cross` (only the arrows) or `buttons` (each arrow in its own round button). |
| `size` | `medium` | `small`, `medium` or `large`. |
| `pos` | `right` | Where the arrows sit: `top-left`, `top`, `top-right`, `left`, `center`, `right` (middle right), `bottom-left`, `bottom`, `bottom-right`. Top starts below the name row, bottom sits above the button row. |
| `color` | `white` | `white`, `accent` (the theme color) or `custom` (then set `color_custom`, for example `'#4fd8ff'`). |
| `opacity` | `0.4` | How visible the arrows are until you point at them (0 to 1). |

```yaml
ptz:
  service: button.press
  data_left: {entity_id: button.camera_driveway_move_left}
  data_right: {entity_id: button.camera_driveway_move_right}
  data_up: {entity_id: button.camera_driveway_move_up}
  data_down: {entity_id: button.camera_driveway_move_down}
  style: buttons
  size: large
  pos: bottom-right
  color: accent
```

Elements on the picture make room for the arrows. If they do not fit, the rest goes to the panel.

## Performance

A camera card runs live video, so it is worth keeping the load down. The defaults are chosen for that:

- Only the main camera and fullscreen use HD (`auto_quality`). Thumbnails and the grid use the SD stream.
- The stream stops when the card is scrolled out of view or the tab is hidden (`pause_offscreen`). In fullscreen the cameras behind the visible one keep running unless you turn on `fullscreen_pause_others`. It is off by default, because switching camera can then take a moment longer.
- Switch effects work on still frames, so the live video is never transformed. The frames are limited to 1280 px wide (`still_size`). On a weak device, use `small`, turn off `animations` or set `switch_effect: none`.
- The animated privacy covers only run while the camera is in view. `privacy_cover_small: false` keeps the small tiles still, and `privacy_cover_quality: low` uses less memory.
- The startup animation is skipped when the operating system is set to reduced motion.

If a tablet or an old phone stutters: use a grid with fewer cameras, keep the SD stream last in the list, set `switch_effect: none`, and `intro: none`.

## Known limitations

- Not yet: motion sensor highlight, automatic HD/SD pairing, microphone/talk to the camera.
- PTZ: the arrows turn the camera (directions only). Optical zoom, home position and press-and-hold are not supported. Digital zoom in the picture works separately (`digital_zoom`).
- The stream list is not fetched from go2rtc. You type the names in the editor.
- With `pip: own` in Firefox, the browser's own picture-in-picture button comes back after the first use of the card's button, until the page is reloaded.

## Troubleshooting

**"Could not connect"**
Check that Panoptes go2rtc or WebRTC Camera is installed and that the stream name exists in go2rtc. If Panoptes go2rtc is installed and the stream is an address (`rtsp://…`), use a stream name instead, or set `connection: webrtc` (this works for administrators only).

**"Since WebRTC Camera 3.7, only administrators can open go2rtc streams by name"**
From WebRTC Camera 3.7.0, only administrators can use `url:` and `server:` (see Requirements). For other users, install Panoptes go2rtc and tick their streams, or use a camera entity (`entity:`).

**"No access to this stream (Panoptes go2rtc → Configure)"**
The user is not allowed to see that stream. Tick it for the user under Panoptes go2rtc → Configure. Changes work at once.

**"go2rtc is not responding" / "Panoptes go2rtc is not installed"**
Check that go2rtc runs and that the address in Panoptes go2rtc is right, or choose another **Connection** under Advanced.

**The card does not exist ("Custom element doesn't exist")**
The resource is not added, or the cache must be cleared (Ctrl+F5). Open F12 → Console. It should say `PANOPTES-CARD v1.3.0` when the card is loaded.

**It works at home but not from outside**
The card gets its streams through Home Assistant (Panoptes go2rtc or WebRTC Camera). If Home Assistant itself works from outside (for example over Tailscale), the cameras do too. A direct `server:` address to go2rtc (WebRTC Camera only) works only where that address can be reached.

**Reporting a problem, or measuring load**
Add `debug: true` to the card's YAML (there is no editor switch for it). A small box appears on the card with the version, uptime, memory use, how many streams are running and how many videos and canvases exist. Include its text if you open an issue on GitHub. Remove the line again when you are done.

**Sound or picture-in-picture does not work**
Browsers only allow sound after a tap on the page, and picture-in-picture needs a click on the button.

---

## For those who want to edit the code

The file is divided into sections with comments:

1. **PanoptesPlayer:** fetches and plays the stream (WebRTC, MSE, HLS, MJPEG).
2. **PanoptesTile and PanoptesCard:** the card itself: layouts with one or more cameras, buttons, PTZ, digital zoom, effects and fullscreen.
3. **STRINGS:** all texts in English and Danish.
4. **PanoptesCardEditor:** the form in the visual editor, built from tabs.
5. **Registration:** makes the card known to Home Assistant.

Defaults for all settings are collected in one place. Start there to add a new setting, and add it to the editor schema and to `STRINGS`.

### Translations

All texts are in the `STRINGS` object, with the keys `label.*`, `help.*` and `o.<setting>.<value>` for dropdown choices. To add a language, copy the whole `en` block, give it the language code (for example `de`), and translate the values. A missing text falls back to English. Pull requests with new languages are welcome.

---

## Release notes

**1.3.0**

- New companion integration **Panoptes go2rtc**: users who are not administrators can see the go2rtc streams you allow them, with their Home Assistant login and without camera entities.
- New setting **Connection** (`connection`, under Advanced): automatic, WebRTC Camera or Panoptes go2rtc. Automatic uses Panoptes go2rtc when it is installed.
- Clear messages when Panoptes go2rtc refuses a stream, when go2rtc is not responding, or when the integration is missing.
- Only stream names work with Panoptes go2rtc. Addresses and `server:` need `connection: webrtc` (administrators only).
- Works with WebRTC Camera 3.7.0. The card now signs the stream name, `server:` and the poster together with the address (before, every connection was refused). Users who are not administrators get a clear message instead of an endless spinner when WebRTC Camera 3.7.0 refuses `url:` (see Requirements).

**1.2.0**

*Placement*
- Everything on the picture stands in one of nine places and makes room for the rest, so nothing overlaps: title, camera label, HD/SD button, pause button, panel button, button row, readout, camera switch, PTZ arrows and panel elements. New settings: `quality_position`, `carousel_pause_position`, `panel_button_position`, `controls_position` and `readout_position`; `title_position`, `cam_label_pos` and `nav_position` accept all nine places.

*Control panel*
- Panel elements can run an action on tap (`tap_action`): call a service, toggle, open more info or go to a page. Chosen in the editor under **Action on tap**.
- An element with an action and no icon of its own uses the icon Home Assistant has for that action (for example the dock icon for `vacuum.return_to_base`).
- An element no longer needs an entity: with an action that does not use one, it is a plain button with a name and an icon, in the panel or on the picture.
- Elements on the picture can be placed in nine places (top, middle and bottom on each side and in the center, `on_picture`), not just in a left or right column. `left` and `right` still work.
- Elements with an action can look like a row with a small button (default), one button with icon and name (`display: button`) or just a round icon (`display: icon`). The text on the small button can be changed (`button_text`).

**1.1.0**

*Control panel*
- Build your own panel per camera: add any switch, light, select, button, number or sensor (`panel_mode`, `panel_items`), choose how it looks, its icon and colors, and place it in the panel or directly on the picture (`on_picture`, `pic_show`).
- Elements can hide the PTZ ring (`hide_ptz`). The standard panel can be recreated as elements you can edit.
- Copy the list to other cameras, or copy and paste a whole panel with the card's own clipboard.
- The status is shown in Home Assistant's own wording and language.
- New look settings for the whole card (`panel_open`, `panel_layout`, `panel_bg`, `panel_opacity`, `panel_radius`, `panel_width`, `panel_color_on`) and `privacy_hides_others`.
- The carousel pause button now sits in the top-right row next to the panel button.

*Picture*
- Picture fit: `video_fit` and `video_fit_fs` (contain, fill or cover) on the card and in fullscreen, also per camera, so a 4:3 camera can fill a 16:9 box or the whole screen. `video_fit_fs_touch` sets the fullscreen choice for phones and tablets only.
- The aspect ratio is now a menu (with a custom option). Switch effects follow the chosen fit.
- PTZ arrows can be styled per camera: `style` (ring, cross or four buttons), `size`, `color`, `opacity` and `pos` (nine places) inside `ptz:`, also in the editor.
- During the startup animation only the animation is shown. Buttons, title, elements and PTZ fade in afterwards.

*Editor*
- The Layout and Look tabs are split into collapsible groups.
- New help texts for several settings (camera switching position, carousel interval and progress line, thumbnail strip, grid columns, smooth switching, intro speed, custom aspect ratio, digital zoom, double tap zoom, muted).

**1.0.0** First public release.

## License

MIT. See [LICENSE](LICENSE). The stream handling is adapted from `video-rtc.js` in [AlexxIT/WebRTC](https://github.com/AlexxIT/WebRTC) (MIT). See [NOTICE](NOTICE).
