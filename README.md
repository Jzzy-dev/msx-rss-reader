# MSX RSS reader

PicoAmp's news reader as a standalone program, for any MSX with a TCP/IP UNAPI network and for openMSX. The MSX does all of the work itself:

- the HTTP requests, with TLS for https (TCP/IP UNAPI 1.1);
- RSS 2.0, RSS 1.0 (RDF) and Atom, read as they come in;
- HTML to text, entities and UTF-8;
- the full article: the feed's `<content:encoded>`, or the `<p>` text of the story's web page.

It comes as three programs:

| File | For | Notes |
|---|---|---|
| `RSS.COM` | MSX-DOS 1, MSX-DOS 2, Nextor | Run `RSS`. |
| `RSS.ROM` | a 32 KB cartridge (plain, no mapper) | It starts once the disk system is ready, so RSS.INI is read from and saved to the boot disk. **Q** or **ESC** returns to BASIC. |
| `RSSW.ROM` | the MSX Pico+ menu (v2.13), started from the SD browser | RSS.ROM packed into 16 KB, so the menu loads it in WIFI+Telnet mode with its Wi-Fi BIOS. See [The MSX Pico+](#the-msx-pico). |

**Screen modes:**
- **MSX2, MSX2+ and turbo R:** 80 columns (TEXT 2, 26 rows), with the selection bars in the blink colours. Accents are shown in the MSX character set (é, ü, ñ, ...) on international machines.
- **MSX1:** 40 columns (TEXT 1, 24 rows), with inverted characters for the bars, plain ASCII, and fewer stories (16 KB VRAM).

The stories and the article are stored in VRAM (24 KB and 32 KB on an MSX2), so the ROM needs no RAM beyond page 3.

It starts in My feeds (Enter or 1-9 reads a feed), after a start screen while it looks for the network.

<img width="1810" height="1356" alt="0  looking for the network" src="https://github.com/user-attachments/assets/fae4a97e-f2cb-400b-acf1-e67bca7dff36" />
<img width="2000" height="1500" alt="1  MSX RSS on PicoVerse" src="https://github.com/user-attachments/assets/a17f48da-65a9-4185-8f72-382c49a3348e" />
<img width="2000" height="1500" alt="2  MSX RSS on MSXPICO" src="https://github.com/user-attachments/assets/475b0045-a1c6-48d6-8bf0-4ee117a6b660" />
<img width="962" height="747" alt="3  MSX RSS on OpenMSX" src="https://github.com/user-attachments/assets/7d1398a7-0cb9-4bd1-aea7-122df54be473" />

![MSX1, 40 columns](images/rss_msx1.png)

## Networks

Any TCP/IP UNAPI implementation works. The reader finds it through EXTBIO, wherever it lives: in a ROM, in a mapper segment through the RAM helper (as with the TSRs), or in page 3.

| Network | https |
|---|---|
| ESP8266 Wi-Fi with the UNAPI firmware (MSX-SM, SM-X and others, TCP/IP UNAPI 1.1 with TLS) | yes |
| openMSX 21 with [openMSXnet-tls](https://github.com/Jzzy-dev/openMSXnet-tls) (`UNAPINET.COM` under Nextor) | yes |
| PicoVerse 2350 over its USB cable ([msx-usb-network-and-speedtest](https://github.com/Jzzy-dev/msx-usb-network-and-speedtest): no PC program, about twice the ESP-01's speed) | yes |
| openMSXnet (without TLS), GR8NET, Obsonet, DenYoNet, other implementations without TLS | http only, or https through the proxy (below) |

How https is handled:
- **The network has TLS:** https URLs use it. The host name goes along for SNI, and the certificate is not checked.
- **The network has no TLS:**
  - A `proxy=` line in RSS.INI sends https requests to [tools/rss_proxy.py](tools/rss_proxy.py), a small proxy that runs on a PC on your network.
  - Without a proxy, the reader tries the same URL over http. Many feeds still answer there; the BBC and DW feeds do. A site that sends you back to https gets the message "it needs https, the network has no TLS".

Stock openMSX has no network emulation. Use openMSXnet(-tls) for that.

To see what a network gives MSX programs, SPEED.COM from [msx-usb-network-and-speedtest](https://github.com/Jzzy-dev/msx-usb-network-and-speedtest) uses this reader's network code (`src/net.asm`: `NET_RX_1K` for 1 KB receives, `NET_NO_DATE` to leave out the Date header).

## The MSX Pico+

The Pico+'s ESP8266 is only reachable when the menu starts a ROM in its **WIFI+Telnet** mode, which also puts its Wi-Fi BIOS (the TCP/IP UNAPI) in the slot. RSS.ROM started from the SD browser runs as a plain ROM, without that BIOS, so it finds no network. The menu uses WIFI+Telnet for a file of exactly 16 KB that has "UNAPI" in it, so RSSW.ROM is made to be one:

- It holds RSS.ROM packed with ZX0 (25 KB to 15 KB) and a small loader.
- Its INIT asks Nextor for Disk BASIC 2 (USRTAB), so FAT16 SD cards work, and hooks H.STKE.
- At H.STKE it unpacks RSS into the RAM of pages 1 and 2 (through VRAM), runs it from there, and gives the pages back to BASIC when you quit.

Copy RSSW.ROM to the SD card and start it from the menu's SD browser. RSS.INI is read from and saved to the SD card. After a boot through "Nextor+WIFI", RSS.COM works too.

## Keys

| View | Keys |
|---|---|
| Headlines | **Up/Down** choose, **Left/Right** a page, **Enter** the story, **1-9** a feed of My feeds, **F** or **BS** My feeds, **R** fetch again, **S** newest first / the feed's order, **I** info, **ESC** quit |
| A story | **Up/Down** a line, **Left/Right** a page, **Enter** the full article / back to the summary, **N/P** next/previous story, **ESC** the headlines |
| My feeds (the start) | **1-9** read that feed, **Left/Right/TAB** the side, **Up/Down** choose, **Enter** read (left) / open a topic, add a feed (right), **D** or **DEL** remove, **U/J** move up/down, **BS** back, **ESC** the headlines |
| Info (I) | the network, TLS, the machine, the feed's state and error, memory, RSS.INI, the time zone; **ESC** back |

The stories are shown newest first; stories without a date follow the dated ones, in the feed's order. Press **S** for the feed's own order, for example the editorial order of BBC News; the choice is kept in RSS.INI. When memory is full, the oldest story makes room for a newer one, so a long feed that lists the oldest first still shows its newest stories.

The full article comes in while you read it. The status bar shows the KB read, plus a percentage when the server gives a size.

## RSS.INI

On a computer with no disk, the reader starts with the default feeds and changes are not saved.

```
feeds=bbcw,alj,dw,guardw,nos
feed1=My own site|https://example.com/rss.xml
proxy=192.168.1.10:8088
tz=+60
sort=date
```

- **`feeds=`** My feeds, in order (at most 20). The codes are those of the catalogue (`src/feeds_cat.c`: 111 feeds in 11 topics, as in PicoAmp plus Tweakers nieuws). `#1`..`#9` refer to `feed1=`..`feed9=` lines with your own feeds. The reader rewrites this line when you change My feeds in the program. Without it, the default feeds apply, plus any `feedN=` lines.
- **`proxy=`** host:port of `rss_proxy.py`, used for https when the network has no TLS.
- **`sort=`** `date` (newest first, the default) or `feed` (the feed's order). The S key sets it.
- **`tz=`** local time minus UTC, in minutes. Without it, an MSX2 works it out from its clock chip and the web's Date header. Times are shown in local time: "20:15" for today, "29 Oct" for an earlier day.

## The https proxy

```
python3 tools/rss_proxy.py 8088
```

It needs only the Python standard library. It fetches `GET https://...` requests over TLS and returns them as plain HTTP; redirects are passed on to the reader. Use it on your own network only, because it fetches whatever it is asked for.

## Building

```
./build.sh                      # sjasmplus: RSS.COM and RSS.ROM (src/gen_cat.py makes cat.inc from feeds_cat.c)
ZX0=zx0 sh tools/build_rssw.sh  # then RSSW.ROM from RSS.ROM (needs ZX0 v2.2)
```

The source is Z80 assembly for sjasmplus. It is assembled twice: at 0100h with variables at 8000h (COM), and at 4000h with variables at C000h (ROM). Nothing passed to the network is ever in page 1. These are the modules:

| File | |
|---|---|
| `rss.asm` | the start (COM, ROM header and H.STKE start), the main loop |
| `rssw.asm` | RSSW.ROM: the 16 KB loader with the packed RSS.ROM and a ZX0 decoder |
| `sys.asm` | BIOS, VDP/VRAM, text output, numbers, the clock, dates |
| `net.asm` | TCP/IP UNAPI (discovery, calls), the HTTP client (DNS, TLS, redirects, proxy) |
| `parse.asm` | the feed parser, HTML to text, the VRAM writer, dates |
| `text.asm` | word wrap and the line index |
| `feeds.asm` | RSS.INI, My feeds, the catalogue, fetching feeds and articles |
| `ui.asm` | the screens and keys |

## Tests

- **`test/z80_rss.c`** runs RSS.COM or RSS.ROM in a Z80 emulator with a small MSX around it. It provides the BIOS calls, FCB disk calls, a V9938 or TMS9918, the RTC, and a TCP/IP UNAPI answering from the fixture feeds in `test/fix`. The implementation can sit in a ROM, in page 3 or in a mapper segment, with or without TLS, and with a proxy.
- **`test/regress.sh`** runs 25 checks with it: every feed format, sorting and a long oldest-first feed, redirects, both kinds of full article, no TLS, the proxy, the three implementation kinds, the ROM, MSX1, My feeds saved, and the time zone. `test/vram2png.py` draws the screen.
- **`test/test_rssw.c`** runs RSSW.ROM's INIT and H.STKE start on an MSX1 or MSX2 with an expanded slot like the Pico+'s, and checks that RSS is unpacked byte for byte, runs from RAM, and that BASIC gets its pages back.
- **`test/omsx/`** has a Tcl TCP/IP UNAPI implementation for openMSX (`unapi.tcl`, with `FAKEUNAPI.ROM`). It was used to test both programs on a real MSX2 BIOS with Nextor and with disk BASIC (the ROM's H.STKE start, RSS.INI saved on the disk).

This work is licensed under a "Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License", as PicoAmp is.
