# UK Smart TV & Firestick 4K Streaming Checklist

Technical reference and troubleshooting checklist for UK 50fps Smart TV, Fire TV Stick 4K, 5 GHz Wi-Fi, and XMLTV EPG setup.

### 1. UK 50fps Broadcast Frame Rate Notes

UK broadcasts run at 50Hz PAL (25fps / 50fps). Devices left on 60Hz NTSC output introduce visible judder during panning on live UK sports and news tickers.

- **Fire TV Stick 4K:** Go to **Settings → Display & Sounds → Display → Match Original Frame Rate** and set it to **On** (or lock output to `1080p 50Hz` / `2160p 50Hz`).
- **Android TV / Google TV:** Enable **Match content frame rate** in Display settings and allow your media player to switch refresh rates automatically.
- **Smart TVs:** Turn down aggressive motion smoothing ("TruMotion" / "Picture Clarity") so native 50fps playback stays sharp.

### 2. Behind-TV 5 GHz Wi-Fi vs Ethernet Hardware Checklist

Connecting a streaming stick directly behind a TV traps its Wi-Fi radio against metal shielding and HDMI noise.

- **Attach the HDMI extender:** Moving the stick clear of the rear panel improves 5 GHz signal quality and throughput stability.
- **Use the wall PSU, not the TV USB port:** Built-in TV USB ports typically cap at `0.5A`, causing voltage drops and stalls under 4K HEVC + 5 GHz load.
- **5 GHz Wi-Fi vs Ethernet:** A clean 5 GHz connection handles bursty HLS (`.m3u8`) segment fetches reliably; if walls block 5 GHz, use a USB Gigabit Ethernet adapter instead of `100 Mbps` TV ports.

### 3. UTC to UK GMT/BST XMLTV EPG Offset

UK TV listings shift between Greenwich Mean Time and British Summer Time twice a year.

- **Winter (GMT):** Use `00:00` offset (`UTC+0`).
- **Summer (BST):** Use `+01:00` offset (`UTC+1`) when the XMLTV feed outputs UTC timestamps.
- **Timezone check:** Confirm the device system clock uses `Europe/London` before adjusting app-level EPG offsets, then refresh the guide cache.

### UK Technical Setup References

* [IPTV in UK](https://iptvinuk.net/) — Main UK setup & compatibility hub
* [UK Firestick Setup Guide](https://iptvinuk.net/guides/iptv-firestick/)
* [M3U & XMLTV EPG Guide](https://iptvinuk.net/guides/m3u-epg-setup/)
* [5-Minute UK Buffering Fixes](https://iptvinuk.net/guides/iptv-buffering-down/)
