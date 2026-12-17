# ✈️ Project Plane Sight

> **Merry Christmas, Mr. Buns! 🎄**
>
> You're holding a box of parts that don't do anything yet. That's on purpose.
> I know you'd rather build something than unwrap something finished, so here's a
> little side project: a picture frame that shows the planes flying over our neighborhood,
> and it can be updated to show the planes over our next home too!
>
> Everything you need is in the box and in this repo. The rest is up to you:
> solder-free, but not challenge-free. I can't wait to see what you make it do.
>
> Love, Mrs. Buns
> *Christmas 2026*

![Example display](example.png)
*Example output from the original project (Texas edition). Yours will say San Francisco.*

---

## What it does

Every minute, the Pi asks a free community flight-tracking API which aircraft are
within 25 nautical miles of San Francisco, looks up the airline and route for each one,
and draws the details on a 7.3" color e-ink screen in a frame:

- Flight callsign and airline
- Altitude and ground speed
- Distance from home
- Origin and destination airports
- Airline logo (maybe; see [Challenges](#-engineering-challenges))

E-ink only uses power while it changes, and it keeps the last image even when unplugged.

---

## 📦 Hardware inventory

Check these off as you unbox:

- [ ] **Raspberry Pi 4 Model B, 1 GB** (CanaKit)
- [ ] **Pimoroni Inky Impression 7.3"** color e-ink display
- [ ] **Samsung EVO Plus 32 GB microSD card** (comes with Raspberry Pi OS preloaded)
- [ ] **CanaKit 3.5 A USB-C power supply**
- [ ] **CanaKit Raspberry Pi 4 case** (premium black)
- [ ] **IKEA RÖDALM 5×7" (13×18 cm) frame**

You'll also want, from your own stash:

- [ ] A computer with a microSD card reader (to flash the OS)
- [ ] Your Wi-Fi name and password
- [ ] Optional: a small screwdriver, and a craft knife if the frame backing needs trimming

---

## 🔧 Assembly

1. **Mount the Pi on the display.** The Inky Impression has a 40-pin socket on its back.
   The display needs those 40 GPIO pins, so the Pi can't sit closed inside the case while
   it's plugged in. Mount the bare Pi on the display, or work out how to keep the case
   (that's a puzzle for you). Line up the Pi's header with it (pin 1 to pin 1; check the board markings) and press
   it on gently and evenly. If standoffs came with the display, use them so the Pi isn't
   just hanging off the pins.
2. **Don't power it yet.** Flash the SD card first (next section).
3. **Fit it in the frame.** Remove the mat. The display board sits behind the glass;
   the Pi on the back makes the stack thicker than a photo, so you may need to trim or
   notch the frame's backing board, or skip it and use the frame's stand differently.
   Leave a path for the power cable.
4. **Portrait or landscape?** The code draws in portrait by default. See the
   challenges if you want to change that.

> The frame fit has not been tested yet. Measure before you cut anything.

---

## 💻 Software installation

### 1. Flash the SD card

1. Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your computer.
2. Choose **Raspberry Pi 4** → **Raspberry Pi OS Lite (64-bit)** → your SD card.
   The card already has Raspberry Pi OS on it, but reflashing it this way is the easiest
   way to preset Wi-Fi and SSH.
3. In the customization settings, set:
   - Hostname: `planesight`
   - A username and password
   - Your Wi-Fi network
   - Enable SSH
4. Write it, put the card in the Pi, plug in power, and wait a couple of minutes for the first boot.

### 2. Connect

```bash
ssh <your-username>@planesight.local
```

### 3. Enable the display interfaces

```bash
sudo raspi-config nonint do_spi 0
sudo raspi-config nonint do_i2c 0
```

The Inky library controls the SPI chip-select pin itself, so tell the kernel not to
claim it. Add this line to the end of `/boot/firmware/config.txt`:

```
dtoverlay=spi0-0cs
```

Then reboot:

```bash
sudo reboot
```

### 4. Install the project

```bash
sudo apt update
sudo apt install -y git python3-venv fonts-dejavu-core
git clone https://github.com/iamabrickwall/project-plane-sight.git
cd project-plane-sight
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Recent Raspberry Pi OS won't let `pip` install into the system Python, which is why
this uses a virtual environment (`.venv`). The first install can take a few minutes. Go eat a cookie.

### 5. Run it

```bash
python3 flight_tracker.py
```

The screen takes a while to refresh and will flash a few times. That's normal for color e-ink.
Press `Ctrl+C` to stop.

### 6. Optional: start it on boot

Right now it only runs while your SSH session is open. Making it start on boot
(for example with a `systemd` service) is left as your first challenge. 😉

---

## 🛠 Troubleshooting

| Symptom | Things to try |
|---|---|
| `planesight.local` not found | Wait longer on first boot; check the Wi-Fi details you entered in Imager; find the Pi's IP in your router's device list. |
| `Chip Select Line 0 on GPIO8 is already in use` | The `dtoverlay=spi0-0cs` line is missing from `/boot/firmware/config.txt`, or you haven't rebooted. |
| Script asks you to pick a display type | The display wasn't auto-detected. Check the Pi is fully seated on the header and I2C is enabled. You can pick the 7.3" Impression from the list to keep going. |
| `error: externally-managed-environment` | You're outside the virtual environment. Run `source .venv/bin/activate` first. |
| `No valid aircraft` in the log | Either no planes are nearby (rare over SF!) or the flight API is down. Try the API URL from the next row in a browser. |
| Want to check the APIs by hand | Aircraft: `https://api.adsb.lol/v2/point/37.77/-122.42/25` · Route: `https://api.adsbdb.com/v0/callsign/UAL1` |
| No airline logos | Expected: the logo service the code uses no longer responds. See the logo challenge below. |
| Route looks wrong (e.g. a plane over SF "flying" Salt Lake → Milwaukee) | Routes are looked up by callsign and the database is sometimes stale or wrong. Not your code! |
| Screen doesn't change at all | Check the logs in the terminal. E-ink keeps the old image without power, so a frozen screen can mean the script stopped. |
| Colors look a bit off | The panel has a small fixed palette and mixes colors by dithering. That's how it looks. |

---

## 🧩 Engineering challenges

None of these are needed to get it working. Pick whatever sounds fun.

**Warm-up**
- [ ] **Run on boot.** Make it survive a power cut with a `systemd` service.
- [ ] **Closest plane.** The code shows `aircraft[0]`, which is just whatever the API returned first. Show the nearest one instead.
- [ ] **Don't redraw for nothing.** Skip the refresh when it's still the same flight.
- [ ] **More of the Bay.** Add SFO, Oakland or San José to `LOCATIONS` and let it rotate.

**Medium**
- [ ] **Fix the logos.** The code fetches logos from Clearbit's logo service, which no longer responds. Find another source, or keep a small folder of local logo files.
- [ ] **Use the empty space.** Most of the screen is blank. Add a mini map, a plane silhouette rotated to its heading (the `track` field), or a little altitude bar.
- [ ] **Buttons!** The Inky Impression has four buttons on the side. Use them to switch cities, change views or force a refresh.
- [ ] **Landscape mode** to suit how it sits on the shelf.
- [ ] **Quiet hours.** Show something calm overnight and stop hitting the API.

**Big**
- [ ] **Your own receiver.** Add a cheap RTL-SDR USB dongle and antenna, decode ADS-B yourself, and feed the data back to the community.
- [ ] **Interesting planes only.** Highlight helicopters, military aircraft, or anything unusual (the API returns aircraft type info).
- [ ] **Flight history.** Log what flies over and show a "today's busiest airline" stat.

---

## 🔒 A note on privacy

`HOME_COORDS` is set to generic San Francisco city-center coordinates. If you change it to
your real location, keep that change on the Pi and don't commit it to a public repo.
Same for any API keys you add later.

---

## 🙏 Credits and license

Project Plane Sight is a lightly customized copy of
**[inky_flight_display](https://github.com/timmead/inky_flight_display)** by
[@timmead](https://github.com/timmead). All the original work, including the display code, is theirs.
Their original README is kept in [`ORIGINAL_README.md`](ORIGINAL_README.md).

The original project says it is licensed under the **MIT License**, which applies to this copy too.
Flight data comes from:

- [ADS-B.lol](https://adsb.lol): real-time community aircraft tracking
- [ADSBdb](https://www.adsbdb.com): free flight route and airline database

The original project asks for attribution to ADS-B.lol and ADSBdb when redistributing. Please keep these credits.
