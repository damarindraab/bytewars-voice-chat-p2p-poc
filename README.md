# Byte Wars P2P Voice Chat PoC

This change set adds Unreal Engine Legacy Voice Channel to the Byte Wars listen-server P2P tutorial. AGS Sessions V2 manages membership, and AccelByte Network Utilities establishes the gameplay connection through ICE. Unreal captures, encodes, sends, and plays voice through that connection.

## Baseline

| Component | Version |
| --- | --- |
| Unreal Engine | 5.7.4 |
| Byte Wars Tutorial Modules | 2.19.7 |
| AccelByte Unreal SDK | 28.10.0 |
| AccelByte Unreal OSS | 0.13.16 |
| AccelByte Network Utilities | 5.1.0 |

Start with a licensed Byte Wars checkout with these plugins installed. Configure a game namespace, a game IAM client, and an open Sessions V2 P2P session template in your own AGS environment. Use your project's existing P2P settings. [Set up P2P transport using OSS](https://docs.accelbyte.io/gaming-services/modules/multiplayer/peer-to-peer/configure-P2P-matchmaking-oss/) ? [Set up a Byte Wars P2P session template](https://docs.accelbyte.io/gaming-services/tutorials/byte-wars/unreal-engine/learning-modules/play/module-match-session-p2p/unreal-module-joinable-session-p2p-set-up-game-session/)

## Apply the changes

Run these commands in PowerShell from the Byte Wars project root. Point `$patches` to the `patches` directory in this repository. Run the apply commands after all three checks succeed.

```powershell
$patches = 'C:\Path\To\bytewars-voice-chat-p2p-poc\patches'
git apply --check "$patches/01-bytewars.patch"
git apply --check --directory=Plugins/AccelByte/AccelByteNetworkUtilities "$patches/02-network-utilities.patch"
git apply --check --directory=Plugins/AccelByte/OnlineSubsystemAccelByte "$patches/03-online-subsystem.patch"
git apply "$patches/01-bytewars.patch"
git apply --directory=Plugins/AccelByte/AccelByteNetworkUtilities "$patches/02-network-utilities.patch"
git apply --directory=Plugins/AccelByte/OnlineSubsystemAccelByte "$patches/03-online-subsystem.patch"
```

If the plugins are separate Git checkouts, run each plugin patch from that checkout with the same absolute patch path and omit `--directory`.

- **Byte Wars** wires hold-to-talk on **V** and closes capture on release, focus loss, and travel. It also includes an optional host open-mic mode, a UI teardown fix, and Device ID and session rendezvous helpers for lab testing.
- **Network Utilities** filters ICE candidates and verifies the selected pair before reporting the lab connection. On Linux, state handling runs after the libjuice callback releases its connection lock.
- **Unreal OSS** initializes the legacy voice interface and adds packet diagnostics. On Linux, it reads signed 16-bit microphone audio from SDL3's recording stream before passing it to Unreal's voice encoder.

## Build and test

1. Build the **Development** game target for Windows x64 or Linux x86_64. The Linux network library supplied with the baseline requires glibc 2.34 or newer.
2. Launch both clients with these arguments. Keep your environment settings and credentials in your local SDK configuration.

   ```text
   -P2PVoiceLab
   -ini:Engine:[OnlineSubsystem]:bHasVoiceEnabled=true
   -ini:Engine:[Voice]:bEnabled=true
   -ini:Game:[/Script/Engine.GameSession]:bRequiresPushToTalk=true
   ```

   Direct mode requires a direct UDP route between peers. For a relay approved to carry voice, also supply `-P2PVoiceRelayLab`, `-P2PVoiceRelayBaseUrl=<your-AGS-base-URL>`, `-P2PVoiceRelayNamespace=<your-game-namespace>`, and `-ini:Engine:[AccelByteNetworkUtilities]:UseTurnManager=true`. The base URL and namespace must match the SDK configuration on both clients. Use `-P2PVoiceLabInput="<device display name>"` to select an input, or use the system default.

3. Sign in with two distinct test users. Create a P2P custom match on the host and join it from the other machine. Use headphones on both machines.
4. Hold **V** and speak on one client. Listen on the other client, then swap roles. Release **V** and confirm transmission stops. The sender should log `first local voice packet queued for networking` and the listener should log `first remote voice packet received`. Check for a verified ICE pair in both logs.
5. To try the relay lab's open-mic mode, pass `-P2PVoiceLabOpenMic` only on the listen host. The mic starts when a guest joins.

Windows-to-Linux speech playback was verified over a permitted development relay. The Linux microphone correction built successfully and passed synthetic PCM capture checks. Retest spoken audio in both directions on your devices. Validate reconnection, session size, and relay suitability in the intended deployment before production use.
