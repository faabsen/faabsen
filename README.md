<div align="center">

```
  ███████╗ █████╗  █████╗ ██████╗ ███████╗███████╗███╗   ██╗
  ██╔════╝██╔══██╗██╔══██╗██╔══██╗██╔════╝██╔════╝████╗  ██║
  █████╗  ███████║███████║██████╔╝███████╗█████╗  ██╔██╗ ██║
  ██╔══╝  ██╔══██║██╔══██║██╔══██╗╚════██║██╔══╝  ██║╚██╗██║
  ██║     ██║  ██║██║  ██║██████╔╝███████║███████╗██║ ╚████║
  ╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝ ╚══════╝╚══════╝╚═╝  ╚═══╝
```

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=620&lines=%24+whoami+%E2%86%92+Fabian+Knaack;Home+Assistant+tinkerer+%F0%9F%8F%A0;Rooting+cameras+so+the+cloud+can't+%F0%9F%93%B7;Printing+things+layer+by+layer+%F0%9F%A7%B1;%F0%9F%9A%80+Out+of+space..." alt="Typing SVG" />

</div>

---

```console
fabian@berlin:~$ neofetch
                 .--.          fabian@berlin
                |o_o |         -------------
                |:_/ |         OS ........... macOS (dotfiles-managed, obviously)
               //   \ \        Location ..... Berlin, DE 🐻
              (|     | )       Shell ........ zsh + homebrew
             /'\_   _/`\       Smart Home ... Home Assistant ⟷ MQTT
             \___)=(___/       Printer ...... Elegoo Centauri Carbon 2 🧱
                               Uptime ....... 99.9 % (minus coffee reboots ☕)
                               Status ....... 🚀 Out of space...

fabian@berlin:~$ ls ~/projects
aqara-e1-local/   dotfiles/   tresor-broker/   ideas-that-need-more-weekends/

fabian@berlin:~$ cat ~/.motto
"If it has an IP address, it should talk MQTT."
```

### 🏠 `about_me.yaml`

```yaml
automation:
  - alias: "Fabian – Daily Routine"
    mode: single
    trigger:
      - platform: state
        entity_id: sensor.coffee_level
        to: "empty"
    action:
      - service: coffee_machine.brew
        data: { strength: "maximum" }
      - service: brain.boot
      - choose:
          - conditions: "{{ is_state('device.something_new', 'has_firmware') }}"
            sequence:
              - service: fabian.root_it        # see aqara-e1-local 😉
          - conditions: "{{ is_state('printer.centauri_carbon_2', 'idle') }}"
            sequence:
              - service: printer.print
                data: { file: "yet_another_bracket.3mf" }
        default:
          - service: shell.tweak_dotfiles
```

### 📌 Featured

<div align="center">

<a href="https://github.com/faabsen/aqara-e1-local">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=faabsen&repo=aqara-e1-local&theme=tokyonight&hide_border=true" alt="aqara-e1-local" />
</a>
<a href="https://github.com/faabsen/dotfiles">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=faabsen&repo=dotfiles&theme=tokyonight&hide_border=true" alt="dotfiles" />
</a>

</div>

### 🧰 Stack

<div align="center">

![Shell](https://img.shields.io/badge/Shell-121011?style=for-the-badge&logo=gnubash&logoColor=white)
![Zsh](https://img.shields.io/badge/Zsh-F15A24?style=for-the-badge&logo=zsh&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Homebrew](https://img.shields.io/badge/Homebrew-FBB040?style=for-the-badge&logo=homebrew&logoColor=black)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![3D Printing](https://img.shields.io/badge/3D%20Printing-FF6F00?style=for-the-badge&logo=prusa&logoColor=white)

</div>

### 📊 Telemetry

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=faabsen&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=faabsen&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

</div>

### 🐍 Contribution snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/faabsen/faabsen/output/github-snake-dark.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/faabsen/faabsen/output/github-snake.svg" />
</picture>

</div>

---

<div align="center">

```
$ exit
logout — but the MQTT broker never sleeps. 📡
```

<img src="https://komarev.com/ghpvc/?username=faabsen&color=38bdf8&style=flat-square&label=visitors+since+boot" alt="profile views" />

</div>
