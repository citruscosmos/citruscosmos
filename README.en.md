# Akihiko Shimizu / 清水 章彦

[日本語](https://github.com/citruscosmos/citruscosmos/blob/main/README.md) | English

I am an embedded, automotive and measurement engineer in Japan. I spent about ten years developing the engine section of multifunction printers and copiers, then about nine years on automotive ECUs for ADAS (advanced driver-assistance systems), before going freelance. I now run Citrus Cosmos LLC, a one-engineer company.

## Main fields

- **Embedded**: engine section of multifunction printers and copiers, microcontroller firmware, embedded Linux
- **Automotive**: ECUs for ADAS
- **Measurement**: GNSS and inertial measurement data, time synchronization (PTP, PPS), analysis of recorded data (such as ROS 2 rosbag)

## Current work and published projects

### AI agents

- [abw](https://github.com/citruscosmos/abw) — A workspace for handing work over to AI agents. It keeps the background, decisions and progress of each job, so work can be picked up again at any time.
- [abw-memory](https://github.com/citruscosmos/abw-memory) — A tool that keeps what was decided, when and why in Markdown, drawn from finished work and GitHub discussions, so that AI agents can look it up. Each record holds the text itself along with where it came from (a URL or file path), so it stays readable even if the original is gone. I am building it as the memory part of abw, but it also works on its own. Search and import run on the local CPU, and the records never leave the PC.
- [my-voice-input](https://github.com/citruscosmos/my-voice-input) — A Japanese dictation app that types only your enrolled voice. I made it for talking to AI agents. Speech recognition runs on the local CPU alone, and neither audio nor text leaves the PC (prototype for Windows).
- [amcp](https://github.com/citruscosmos/amcp) — A proposed protocol for recording work done with AI as intent, evidence, delta and insight, with a CLI for keeping the records (early stage).

### Efficiency for small businesses

As someone who runs a small company, I also work on ways to lighten the paperwork of small businesses and freelancers. As part of this, I am building a system on top of abw (above) that automates back-office work. I am trying it out in my own company first and improving it as I go.

### Embedded

- [tiny_pps](https://github.com/citruscosmos/tiny_pps) — An earlier prototype of a small adjustable power supply using USB PD PPS: firmware, wiring diagram and 3D-printed case.

## Contact

For work inquiries, email akihiko.shimizu@citruscosmos.jp. For bugs and questions about a repository, please open an issue there. Issues in English are welcome.
