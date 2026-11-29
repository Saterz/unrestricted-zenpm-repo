# v1.4.0 · 2026-10-10

### Bug Fixes
- Exclude CI-installed .luarocks/ from luacheck
- Revert bare _ loop vars to _i in gettext-aliasing files
- Make Default Scene / Reading Mode notifications show real values
- Replace "(tap to exit)" with explicit On/Off in Reading Mode label
- Clear Reading Mode's active state when a scene takes over
- Explicitly send sceneId=0 to exit scene mode
- Make Default Scene activation self-heal a missing sceneId
- Brightness/Color Temperature dials show the bulb's true value
- SetColorTemp must exit scene mode to take effect
- Make the UDP transport trustworthy (errors, heartbeats, retries)
- Honour setPilot's success flag in the reply
- Don't describe sceneId=0 as "scene 0"
- Probe must only accept a reply from the address it asked
- Don't claim to restore an empty Reading Mode snapshot
- Don't offer DHCP re-discovery for a bulb that answered and refused
- Let bulb replies back in for ordinary commands, not just discovery
- Snapshot exactly one light mode, and never save an "off" default
- Clear Reading Mode only once the scene replacing it has landed
- After DHCP re-discovery, retry the action the user asked for
- Stop sending sceneId=0; temp/rgb leave a scene on their own
- Connect the command socket to the bulb, so only it can answer
- Ask to turn Wi-Fi on instead of timing out into a DHCP dialog
- Refuse to run without a known plugin directory
### Documentation
- Document Reading Mode toggle, Default Scene, and scene grouping
- Note why retransmitting setPilot is safe
### Features
- Add explicit Default Scene setting (Settings -> Default Scene...)
- Add "Show bulb state…" diagnostic under Settings
- Install plugin updates from Settings -> Check for updates...

# v1.3.0 · 2026-10-10

### Bug Fixes
- Harden the WiZ UDP protocol module
- Replace Fireplace and correct scene override flags
- Route toggleBulb through send(), add Reading Mode/Default Scene
### Features
- Add Reading Mode and Default Scene storage
- Wire up Default Scene, stateful Reading Mode, scene grouping

# v1.2.0 · 2026-03-30

### Features
- Add light by IP, Kindle-only notice, and v1.2.0 release prep

# v1.1.0 · 2026-03-26

### Documentation
- Link WiZ smart bulbs to wizconnected.com in intro
- Add iptables requirement to prerequisites
### Features
- Make discovery timeout configurable, default 10s

# v1.0.0 · 2026-03-26

### Bug Fixes
- Harden bulbs.lua — validate setActive, return from updateIP, init scene_overrides, add close()
- Extract buildSceneParams helper; remove unused logger import
- Update git-cliff-action to v4 (Debian Bookworm)
### Documentation
- Add README, release workflow, and version field for v1.0.0
### Features
- Add bulbs registry module (LuaSettings-backed)
- Add Wiz.blink() and Wiz.setSpeed() to protocol module
- Add ui.lua with all panels, discovery wizard, and scene editor
- Add menu.lua with all menu builders extracted from main.lua
### Improvements
- Thin main.lua to lifecycle only; wire bulbs/ui/menu modules
