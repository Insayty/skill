# Matriz Multiplataforma - Modulo Notebooks e Portateis (v1.0)

Fonte de origem (arquivada localmente): +40 Diagnosticos Visuais para Notebooks (`NB-001` a `NB-040`).

## 1. Ativacao Condicional e Integracao

O motor do pendrive deve detectar se a maquina e um notebook antes de ativar as checagens `NB-001` a `NB-040`:

- **Windows:** `(Get-CimInstance Win32_SystemEnclosure).ChassisTypes` (valores portateis: `8, 9, 10, 11, 12, 14, 18, 21, 30, 31, 32`) ou presenca de `Win32_Battery`.
- **macOS:** `sysctl -n hw.model` (prefixo `MacBook`) ou presenca de `AppleSmartBattery` em `ioreg`.
- **Linux:** `/sys/class/dmi/id/chassis_type` (valores `8, 9, 10, 14, 30, 31, 32`) ou presenca de `/sys/class/power_supply/BAT*`.

**Consolidacao com modulos existentes:**

- **Novos cenarios exclusivos (22 fichas):** `NB-001`, `NB-003` a `NB-015`, `NB-018`, `NB-025`, `NB-027`, `NB-028`, `NB-030`, `NB-031`, `NB-037`, `NB-040`.
- **Enriquecem fichas existentes (6 fichas):** `NB-002` (`HW-022`: conectada sem carregar + ACPI), `NB-017` (`HW-048`: turbina 0 RPM / modo silencioso), `NB-021` (`HW-007`: chave M.2 SATA vs NVMe), `NB-024` (`HW-009`: drenagem 30 s), `NB-033` (`RED-005`: cabo antena na dobradica), `NB-034` (`HW-102`: modulo combo M.2).
- **Sobreposicao direta (12 fichas):** `NB-016` (`HW-048`), `NB-019` (`HW-004`), `NB-020` (`HW-005`), `NB-022` (`HW-063`), `NB-023` (`HW-058`), `NB-026` (`HW-084`), `NB-029` (`HW-022`), `NB-032` (`RED-004`), `NB-035` (`HW-010`), `NB-036` (`HW-106`), `NB-038` (`HW-101`), `NB-039` (`HW-012`).

## 2. Catalogo Completo (`NB-001` a `NB-040`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum | Relacionados |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| NB-001 | Energia/Carga | Hardware | Nao liga com a fonte conectada | assistido | LED energia apagado, inerte (testar drenagem 30 s) | Fonte externa com defeito | HW-001 |
| NB-002 | Bateria | Hardware | Liga mas nao carrega a bateria | auto | Status "conectada, sem carregar" / driver ACPI | Bateria gasta | HW-022 |
| NB-003 | Bateria | Hardware | Bateria descarrega muito rapido | auto | Queda > 30% em 30 min, ciclos altos, processo/calor | Celulas desgastadas por ciclos | HW-039 |
| NB-004 | Energia/Carga | Hardware | LED de carga pisca sem avancar | assistido | Codigo de piscadas fixo, fonte fora do padrao | Fonte fora do padrao do aparelho | - |
| NB-005 | Tela e Video | Hardware | Liga e a tela fica preta | assistido | Fans/LED OK, tela preta (teste lanterna + externo) | Memoria RAM mal encaixada | HW-002 |
| NB-006 | Tela e Video | Hardware | Tela com listras, manchas ou linhas | assistido | Fixas (painel) vs variam ao mover tampa (cabo flat) | Painel LCD danificado | HW-029 |
| NB-007 | Tela e Video | Hardware | Tela escura com imagem contra a luz | assistido | Lanterna mostra imagem (backlight/sensor tampa/fusivel) | LEDs de backlight queimados | - |
| NB-008 | Tela e Video | Software | Imagem aparece so no monitor externo | auto | Modo de projecao errado / tecla Fn / tela desativada | Modo de projecao errado | HW-101 |
| NB-009 | Tela e Video | Hardware | Tela piscando ou brilho oscilando | hibrido | Brilho adaptavel, taxa Hz, ou flat desgastado na tampa | Cabo flat da tela desgastado | HW-028 |
| NB-010 | Tela e Video | Software | Brilho da tela nao ajusta | auto | Driver basico / Monitor Generico PnP / app teclas Fn | Driver de video generico | HW-085 |
| NB-011 | Estrutura | Hardware | Desliga ao mover a tela | hibrido | Acao de fechar tampa / sensor Hall (ima) / flat prensado | Sensor de tampa desalinhado | - |
| NB-012 | Teclado/Touch | Hardware | Teclas do teclado nao respondem | hibrido | Grupo de teclas falha no BIOS (matriz/flat) ou Filtro Teclas | Cabo flat do teclado solto | - |
| NB-013 | Teclado/Touch | Software | Teclado digita caracteres errados | auto | Layout diferente de ABNT2, NumLock ativo, idioma trocado | Layout errado no Windows | WIN-018 |
| NB-014 | Teclado/Touch | Hardware | Touchpad nao responde ao toque | hibrido | Atalho Fn, bloqueio de canto, mouse USB desativando, flat | Cabo flat do touchpad solto | - |
| NB-015 | Teclado/Touch | Software | Gestos do touchpad pararam | auto | Driver de precisao substituido por generico / opcoes off | Driver de precisao removido | - |
| NB-016 | Temperatura | Hardware | Esquenta e desliga sozinho | hibrido | CPU > 90 C, base quente, fluxo fraco | Pasta termica ressecada | HW-048 |
| NB-017 | Temperatura | Hardware | Cooler nao gira e aquece | hibrido | Rotacao 0 RPM sob carga / modo silencioso na BIOS | Ventoinha travada por poeira | HW-048 |
| NB-018 | Temperatura | Hardware | Ventoinha com ruido alto ou raspando | assistido | Raspagem/chiado que muda ao inclinar o notebook | Poeira acumulada nas aletas | - |
| NB-019 | Temperatura | Hardware | Reinicia sozinho durante o uso | hibrido | Reinicio sem BSOD sob carga (calor, bateria, fonte, RAM) | Superaquecimento do processador | HW-004 |
| NB-020 | Armazenam. | Hardware | Extremamente lento apos ligar | auto | Disco 100%, HDD mecanico, SMART alerta | Disco mecanico em fim de vida | HW-005 |
| NB-021 | Armazenam. | Hardware | SSD M.2 nao e reconhecido | assistido | Ausente na BIOS; checar chave M.2 (SATA vs NVMe) | SSD mal encaixado no slot | HW-007 |
| NB-022 | Armazenam. | Hardware | Ruido de clique vindo do disco | hibrido | Cliques ritmados + congelamentos (backup imediato) | Braco atuador travado | HW-063 |
| NB-023 | Memoria | Hardware | Nao reconhece o segundo pente | auto | Metade da RAM visivel, limite da placa ou slot | Pente mal encaixado no soquete | HW-058 |
| NB-024 | Inicializacao | Hardware | Trava na tela do fabricante | live | Travado no logo (remover USBs, drenagem 30 s, disco) | Periferico USB travando o boot | HW-009 |
| NB-025 | BIOS/UEFI | Software | Nao entra no setup da BIOS | auto | Fast Startup ativo / tecla errada (Shift+Reiniciar) | Partida rapida ativa no Windows | - |
| NB-026 | BIOS/UEFI | Software | Nao da boot pelo pendrive | assistido | Midia fora de UEFI, Secure Boot ou ordem | Pendrive gravado no padrao errado | HW-084 |
| NB-027 | Inicializacao | Software | Nao sai da suspensao | auto | LED aceso, tela preta ao acordar (video/Fast Startup/USB) | Driver de video com falha | HW-089 |
| NB-028 | Conectores | Hardware | Conector de energia folgado | assistido | Carga oscila ao mexer, aquecimento no DC jack | Solda do DC jack rompida | - |
| NB-029 | Bateria | Hardware | Desliga ao tirar a fonte | auto | Apaga na hora, 0% fixo ou bateria nao detectada | Bateria no fim da vida | HW-022 |
| NB-030 | Bateria | Hardware | Bateria estufada empenando carcaca | assistido | Base nao apoia reta, touchpad preso/clicando sozinho | Celula inchada por idade | HW-022 |
| NB-031 | Energia/Carga | Hardware | Nao reconhece carregador original | hibrido | Aviso de fonte nao reconhecida + throttling de CPU | Pino de leitura sem contato | HW-077 |
| NB-032 | Rede/Wi-Fi | Hardware | Wi-Fi nao encontra nenhuma rede | hibrido | Lista vazia, cabo ok (antena, Fn, modo aviao, driver) | Antena solta no modulo | RED-004 |
| NB-033 | Rede/Wi-Fi | Hardware | Wi-Fi conecta e cai constantemente | hibrido | Cai ao inclinar a tela (cabo coaxial na dobradica) | Antena com mau contato | RED-005 |
| NB-034 | Rede/Wi-Fi | Software | Bluetooth nao aparece no sistema | auto | Icone sumiu, servico BT parado, modulo combo M.2 | Servico do bluetooth parado | HW-102 |
| NB-035 | Audio | Hardware | Sem som nos alto-falantes | hibrido | Fone toca, falantes mudos (saida, jack, conector, bobina) | Saida de som errada | HW-010 |
| NB-036 | Audio | Software | Audio sai apenas pelo fone | hibrido | Chave interna do jack P2 presa / deteccao painel | Deteccao do conector travada | HW-106 |
| NB-037 | Webcam | Hardware | Webcam nao e detectada | hibrido | Ausente no SO, obturador fisico, tecla privacidade, flat | Cabo flat solto | - |
| NB-038 | Tela e Video | Hardware | Saida HDMI sem imagem na TV | hibrido | Cabo, fonte da TV, projecao, solda conector HDMI | Cabo HDMI com defeito | HW-101 |
| NB-039 | Conectores | Hardware | Portas USB sem resposta | hibrido | Carga residual 30 s, economia energia, fusivel/solda | Controle USB travado | HW-012 |
| NB-040 | Estrutura | Hardware | Dobradica solta e carcaca trincando | assistido | Rangido, carcaca abre ao mover tela, cabo em risco | Buchas da carcaca arrancadas | - |

## 3. Telemetria Portatil Especifica por Sistema Operacional

| Verificacao Portatil | Windows | macOS | Linux |
| :--- | :--- | :--- | :--- |
| Saude bateria, ciclos e status carga | `powercfg /batteryreport /xml`, `Win32_Battery` (`BatteryStatus`) | `ioreg -rn AppleSmartBattery` (CycleCount, MaxCapacity, DesignCapacity, IsCharging) | `upower -i ...`, `/sys/class/power_supply/BAT*/{status,cycle_count,energy_full,energy_full_design}` |
| Fast Startup e acao fechar tampa | `powercfg /q` (LIDACTION), registro `HiberbootEnabled` | `pmset -g` (`hibernatemode`, `lidwake`) | `/etc/systemd/logind.conf` (`HandleLidSwitch`), `/sys/power/mem_sleep` |
| Brilho e painel PnP | `Get-CimInstance -Namespace root\wmi WmiMonitorBrightness`, `Get-PnpDevice -Class Monitor` | `system_profiler SPDisplaysDataType`, `ioreg -c AppleBacklightDisplay` | `/sys/class/backlight/*/brightness`, `xrandr --verbose` |
| Teclado (layout/Filtro) e Touchpad | `Get-WinUserLanguageList`, `Get-PnpDevice -Class HIDClass,Mouse` | `defaults read ~/Library/Preferences/com.apple.HIToolbox.plist`, `ioreg -p IOUSB` | `localectl status`, `xinput list` / `libinput list-devices` |
| Servico Bluetooth e Webcam | `Get-Service bthserv`, `Get-PnpDevice -Class Bluetooth,Camera,Image` | `system_profiler SPBluetoothDataType SPCameraDataType` | `systemctl status bluetooth`, `v4l2-ctl --list-devices`, `lsusb` |
| Rotacao da ventoinha (0 RPM) | LibreHardwareMonitor / WMI OEM | `powermetrics --samplers smc` | `sensors -j` / `/sys/class/hwmon/hwmon*/fan*_input` |

## 4. Checklists Fisicos Padrao de Bancada (Notebooks)

- **Drenagem de carga residual (`NB-001`, `NB-005`, `NB-024`, `NB-039`):** remover fonte e bateria, segurar botao liga/desliga por 30 segundos, testar somente na fonte.
- **Teste da lanterna + monitor externo (`NB-005`, `NB-006`, `NB-007`):** separa em 1 minuto falha de placa-mae, falha de painel LCD/flat e falha de backlight (LEDs/driver/sensor Hall).
- **Teste de inclinacao da tampa (`NB-006`, `NB-009`, `NB-011`, `NB-033`, `NB-040`):** listra, piscada, queda de Wi-Fi ou desligamento que varia com o angulo aponta cabo flat/coaxial prensado na dobradica ou sensor Hall.
- **Parada imediata por bateria estufada (`NB-030`):** se a base nao apoia reta ou o touchpad esta empurrado/preso, desligar imediatamente, remover a bateria e encaminhar para descarte adequado.
