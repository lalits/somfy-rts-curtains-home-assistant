# Somfy RTS curtains on Home Assistant, made reliable

Home Assistant configuration that drives twelve old Somfy RTS curtain motors through a Somfy myLink hub, with voice control and schedules through Google Home.

The motors and the hub are roughly ten years old. Out of the box, commands often did nothing: a curtain stayed shut, or half a room moved. This repository is the configuration that fixed that, and the notes on why each part exists.

## The problem

Three separate things made commands unreliable, and they looked identical from the sofa:

1. **The hub handles one connection at a time.** The myLink speaks JSON-RPC over TCP and accepts a single connection. "Close the living room" fans out to six covers at once; the extra connections time out and their commands are never transmitted.
2. **RTS is one-way radio.** A motor never acknowledges a command. A frame lost to range or interference is simply gone, and nothing upstream knows.
3. **A hung call blocks everything behind it.** The integration has a code path with no timeout. Once it hung, every later command queued behind it for two days.

## How it works

```mermaid
flowchart LR
    G[Google Home<br/>voice and routines] --> W[Template wrapper covers<br/>and room scripts]
    W --> Q[script.curtain_send<br/>queued, one at a time]
    Q --> R[script.curtain_send_raw<br/>15 second cap]
    R --> H[Somfy myLink hub]
    H -. RTS radio .-> M[Curtain motors]
    Q -- on hang --> X[Stop the call,<br/>reload the integration,<br/>drop the command]
```

| Layer | What it does | Why |
| --- | --- | --- |
| Wrapper covers | One template cover per curtain, plus up/down/stop scripts per room. These are the only things Google can see. | Nothing can reach the hub except through the queue. The raw myLink covers are hidden from Google. |
| `curtain_send` | Runs in `queued` mode with room for 40 commands. | Serialises every command, so the hub only ever sees one connection. |
| Triple send | Open and close are sent three times, two seconds apart. | A repeated open or close is harmless, and it rescues frames the radio dropped. |
| Single stop | Stop is sent once. | On an RTS motor that is not moving, stop means "go to the favourite position". Repeating it would move the curtain. |
| Watchdog | The hub call runs in `curtain_send_raw`, started without blocking and awaited for at most 15 seconds. | If the call hangs, the script stops it, reloads the myLink integration, waits 10 seconds, drops that one command and lets the queue continue. |

Schedules (close the living room in the morning sun, open everything in the evening) are Google Home routines. Home Assistant has no automations of its own here; it is the reliable transport.

## Files

| File | Contents |
| --- | --- |
| [`homeassistant/configuration.yaml`](homeassistant/configuration.yaml) | Wrapper covers, device classes, Google Assistant exposure rules |
| [`homeassistant/scripts.yaml`](homeassistant/scripts.yaml) | `curtain_send`, `curtain_send_raw` and the per-room scripts |
| `homeassistant/automations.yaml`, `scenes.yaml` | Empty, kept so the includes resolve |

## Setup

1. Run Home Assistant (this setup uses the official Docker image on a NAS).
2. Add the **Somfy myLink** integration from the UI and give it the hub's address. Name the covers to match the entity ids used here (`cover.living_1` and so on), or edit the files to match yours.
3. Copy the two YAML files into your Home Assistant config directory.
4. For Google Assistant, follow Home Assistant's manual setup: create a Google Cloud project, enable the HomeGraph API, download a service account key as `SERVICE_ACCOUNT.json` next to `configuration.yaml`, and set `project_id` to your project. The key file is ignored by git and must never be committed.
5. Home Assistant must be reachable by Google over HTTPS. This setup uses a tunnel in front of it; that is why `http:` trusts a local proxy.
6. Give the hub a fixed address on your router. When its address changed, everything broke until the reservation was added.

## Things learned the hard way

- **One connection at a time.** Concurrent commands fail with timeouts or incomplete reads and are not retried by the hub.
- **The hub gets sluggish after many rapid connections.** Power cycling it clears that.
- **Never double-send stop.** See the table above.
- **Pairing is a toggle.** Sending the programming frame to a motor that is already paired removes the pairing.
- **Hub placement matters more than anything in software.** One motor had far worse reception than the rest. Moving the hub next to it fixed a whole class of "random" failures.
- **Test one channel at a time.** The breakthrough in diagnosis was firing each channel alone and watching which curtain moved. That exposed scrambled pairings (a channel labelled for one room was driving a curtain in another), dead pairings and one dead motor, all hidden behind the concurrency problem.
- **Wrapper covers show `unknown` after a restart** until their first command. They are optimistic covers; this is harmless.

## Two outages

**The queue that never drained (September 2026).** The hub timed out in the middle of a room command. One integration call then never returned, so `curtain_send` stayed "running" with 18 commands queued behind it. For two days every voice command and routine did nothing, with no error anywhere visible. The hub itself was healthy and answered direct requests in under a second. Clearing the script was not enough: the next send hung too, until the integration was reloaded. The watchdog in `scripts.yaml` is the permanent fix. Quick check for next time: if `script.curtain_send` has been `on` for more than a minute, it is stuck.

**Google stopped calling (the next day, different cause).** Home Assistant, the queue and the hub were all fine, but no commands arrived. The public hostname used for Google's requests had stopped resolving on public DNS, although it still resolved from inside the home network, which made local tests pass. The fingerprint was a HomeGraph sync request returning a 500 and no Google commands in the logbook. Order of checks that came out of it: is the queue stuck, has any Google command arrived since the last routine, and does the public hostname resolve from an outside DNS server.

## Limitations

- RTS gives no feedback, so Home Assistant never knows a curtain's real position. A motor that is physically stuck looks the same as one that worked.
- The triple send adds about six seconds per curtain, so a six-curtain room takes over half a minute to finish.
- When the watchdog fires, that one command is dropped, not retried.

## History

This configuration has run at home since July 2026 and was published in December 2026. It was never in version control before that. The three configuration commits carry the real modification dates of the files and their dated backup copies (July 26, July 29 and September 20, 2026). Identifiers for the home network and the Google Cloud project were replaced with placeholders before publishing.

## License

MIT. See [LICENSE](LICENSE).
