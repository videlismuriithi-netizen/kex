# Kex (no root)
keX( no root))
Kex is a Kali NetHunter installer for Termux / Android (no root required). It installs the official Kali NetHunter distribution released by Offensive Security.

## Requirements

- 1 GB RAM (minimum)
- 2 GB free storage (recommended)
- wget (try: `pkg install wget`)
- Termux or any Android terminal emulator
- A VNC viewer (for the desktop experience)
- Internet access

## Installation

To download and run the installer:

```bash
wget -O kex.sh https://raw.githubusercontent.com/LevelUpInc/kex/refs/heads/main/kex.sh; chmod +x kex.sh; ./kex.sh
```

Tip: Inspect the script before running it:
- `wget -O kex.sh https://raw.githubusercontent.com/LevelUpInc/kex/main/kex.sh`
- `less kex.sh` or `sed -n '1,200p' kex.sh`


## Kali NetHunter cheat sheet

<table>
  <tr>
    <th>Command</th>
    <th>What it does</th>
  </tr>
  <tr>
    <td><code>nethunter</code></td>
    <td>Start Kali NetHunter command line interface</td>
  </tr>
  <tr>
    <td><code>nethunter kex passwd</code></td>
    <td>Configure the KeX password (only needed before first use)</td>
  </tr>
  <tr>
    <td><code>nethunter kex &</code></td>
    <td>Start Kali NetHunter Desktop Experience user session</td>
  </tr>
  <tr>
    <td><code>nethunter kex stop</code></td>
    <td>Stop Kali NetHunter Desktop Experience</td>
  </tr>
  <tr>
    <td><code>nethunter [command]</code></td>
    <td>Run a command inside the NetHunter environment</td>
  </tr>
  <tr>
    <td><code>nethunter -r</code></td>
    <td>Start Kali NetHunter CLI as root</td>
  </tr>
  <tr>
    <td><code>nethunter -r kex passwd</code></td>
    <td>Configure the KeX password for root</td>
  </tr>
  <tr>
    <td><code>nethunter -r kex &</code></td>
    <td>Start Kali NetHunter Desktop Experience as root</td>
  </tr>
  <tr>
    <td><code>nethunter -r kex stop</code></td>
    <td>Stop root KeX sessions</td>
  </tr>
  <tr>
    <td><code>nethunter -r kex kill</code></td>
    <td>Kill all KeX sessions</td>
  </tr>
  <tr>
    <td><code>nethunter -r [command]</code></td>
    <td>Run [command] in NetHunter environment as root</td>
  </tr>
</table>

## License

This project is released under the MIT License. See the LICENSE file for details.
