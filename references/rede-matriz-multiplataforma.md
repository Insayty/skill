# Matriz Multiplataforma - Modulo Redes (v1.0)

Fonte de origem (arquivada localmente): 40 Diagnosticos Visuais de Rede e Internet (`RED-001` a `RED-040`).

## 1. Consolidacao de Sobreposicoes

Para evitar testes duplicados no motor de diagnostico, agrupe estas fichas na coleta mantendo todos os codigos rastreaveis no laudo:

- **Link fisico / Porta sem sinal (`RED-001`, `RED-020`, `RED-026`, `HW-011`):** avaliados pelo mesmo conjunto de testes de presenca de adaptador, estado `carrier/link` e inspecao fisica de cabo/porta/LED.
- **Falha de DHCP / APIPA (`RED-013`, `RED-014`, `HW-108`, `WIN-025`):** detectam ausencia de IP valido ou endereco `169.254.x.x` (link-local).
- **Recusa de senha Wi-Fi (`RED-007`, `RED-040`):** unificar checagem de perfil salvo, teclado/caracteres, WPA2/WPA3, SSID duplicado/clonado, filtro de MAC e relogio do sistema.
- **Wi-Fi ausente / quedas em notebook (`RED-004`, `RED-005`, `HW-109`, `NB-032`, `NB-033`):** incluir tecla Fn/modo aviao, economia de energia e cabo coaxial prensado na dobradica.
- **DNS fora / hosts (`RED-016`, `RED-017`, `RED-018`, `WIN-026`):** ping `8.8.8.8` OK com falha de resolucao por nome e auditoria do arquivo `hosts`.

## 2. Catalogo das 40 Fichas e Nivel de Automacao

Legenda de modo:

- `auto`: detectavel e testavel diretamente pelo coletor no pendrive.
- `hibrido`: o coletor detecta assinatura/sintoma na maquina e o laudo orienta verificacao fisica/externa.
- `assistido`: causa externa ao host; o sistema infere por contexto e exibe checklist tecnico.

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho Principal | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RED-001 | Conexao Cabeada | Hardware | Sem internet pelo cabo | hibrido | Interface Ethernet sem carrier/link | Cabo rompido por dentro |
| RED-002 | Conexao Cabeada | Software | Icone com aviso sem internet | auto | Link UP, IP 169.254 ou gateway/DNS falha | DHCP nao entregou IP |
| RED-003 | Conexao Cabeada | Software | LAN funciona mas nao abre sites | auto | Ping gateway OK, ping 8.8.8.8 ou DNS falha | Link da operadora fora |
| RED-004 | Wi-Fi | Hardware | Wi-Fi nao encontra redes | hibrido | Adaptador Wi-Fi ausente/desligado ou scan vazio | Chave de wi-fi desligada |
| RED-005 | Wi-Fi | Software | Wi-Fi conecta e cai toda hora | hibrido | Quedas frequentes em logs + power saving/canal | Canal de wi-fi disputado |
| RED-006 | Wi-Fi | Hardware | Sinal Wi-Fi fraco perto do AP | hibrido | RSSI ruim mesmo proximo ao AP | Antena solta dentro do notebook |
| RED-007 | Wi-Fi | Software | Wi-Fi recusa senha correta | hibrido | Falha de autenticacao / WPA3 / relogio errado | Perfil salvo com senha antiga |
| RED-008 | Wi-Fi | Software | Rede Wi-Fi sumiu da lista | hibrido | Outros SSIDs visiveis, alvo ausente (5 GHz/oculto) | Radio do ponto desligado |
| RED-009 | Desempenho | Software | Internet lenta so nesta maquina | auto | Consumo alto local, link 10/100 Mbps ou filtro | Programa consumindo a banda |
| RED-010 | Desempenho | Software | Internet lenta em todos aparelhos | assistido | Lentidao generalizada/pico em rede local | Banda dividida por muitos aparelhos |
| RED-011 | Desempenho | Software | Velocidade muito abaixo do plano | hibrido | Speedtest baixo + link negociado vs. cabo | Plano menor que o prometido |
| RED-012 | Desempenho | Software | Internet cai no mesmo horario | hibrido | Padrao temporal em logs / tarefas agendadas | Queda de sinal na operadora |
| RED-013 | Enderecamento IP | Software | Sem IP valido atribuido | auto | Interface sem IPv4 ou IPv4 169.254.x.x | Servidor de IP desligado |
| RED-014 | Enderecamento IP | Software | IP comeca em 169.254 | auto | Endereco APIPA `169.254.0.0/16` ativo | Modem parou de dar numeros |
| RED-015 | Enderecamento IP | Software | Dois aparelhos com mesmo IP | hibrido | Conflito ARP / evento de IP duplicado | IP fixo repetido em dois |
| RED-016 | DNS | Software | Erro de DNS em qualquer site | auto | Ping `8.8.8.8` OK, resolucao DNS falha | Servidor DNS da operadora fora |
| RED-017 | DNS | Software | Alguns sites abrem e outros nao | auto | Entradas em `hosts`, DNS parcial ou filtro | DNS respondendo pela metade |
| RED-018 | DNS | Software | Site abre pelo IP mas nao nome | auto | HTTP/ping por IP OK, `nslookup`/`dig` falha | Tradutor de nomes fora do ar |
| RED-019 | Placa de Rede | Hardware | Placa de rede nao aparece | hibrido | Nenhuma NIC fisica no barramento PCI/USB ou erro driver | Driver ausente ou corrompido |
| RED-020 | Placa de Rede | Hardware | LEDs da porta apagados | hibrido | Sem carrier fisico na porta Ethernet | Cabo rompido ou mal crimpado |
| RED-021 | Rede Sem Fio | Hardware | Roteador precisa reiniciar sempre | assistido | Perda periodica de trafego apos uptime longo | Memoria do aparelho esgotada |
| RED-022 | Estabilidade | Hardware | Roteador trava e reinicia sozinho | assistido | Quedas totais de link e logs recorrentes | Capacitores estufados / calor |
| RED-023 | Desempenho Wi-Fi | Hardware | Wi-Fi lento perto do aparelho | hibrido | RSSI forte + alta densidade de SSIDs no canal | Interferencia de canal sobrecarregado |
| RED-024 | Acesso ao Painel | Software | Nao abre painel do roteador | auto | Gateway inacessivel em HTTP/HTTPS ou outra sub-rede | IP do aparelho digitado errado |
| RED-025 | Acesso e Senha | Software | Esqueceu senha do roteador | assistido | Falha de autenticacao no painel admin | Senha alterada e nao anotada |
| RED-026 | Cabeamento | Hardware | Luz da porta nao acende | hibrido | Sem link fisico em porta especifica | Cabo mal encaixado no conector |
| RED-027 | Cabeamento | Hardware | Cabo falha de forma intermitente | hibrido | Flapping de link / erros CRC/RX/TX na NIC | Fio interno parcialmente rompido |
| RED-028 | Switch de Rede | Hardware | Porta do switch nao funciona | assistido | Sem link apenas em uma porta do switch | Porta interna queimada |
| RED-029 | Rede Local | Software | Pasta da rede nao aparece | auto | Perfil Publico, SMB/descoberta off ou firewall | Opcao de compartilhar arquivos desligada |
| RED-030 | Dispositivos | Software | Impressora de rede some | hibrido | Descoberta off, IP alterado, spooler travado | Aparelhos em redes diferentes |
| RED-031 | Video Chamadas | Software | Chamada de video trava/congela | hibrido | Jitter/perda de pacotes, upload saturado ou Wi-Fi fraco | Muitos aparelhos usando a rede |
| RED-032 | Jogos Online | Software | Ping alto e lag | auto | Latencia alta, jitter ou perda de pacotes em ping continuo | Outro aparelho baixando arquivo grande |
| RED-033 | Streaming | Software | Streaming trava e recarrega | hibrido | Throughput instavel/baixo ou Wi-Fi fraco | Banda contratada abaixo do necessario |
| RED-034 | VPN e Remoto | Software | VPN nao conecta ou cai | hibrido | Timeout de tunel, relogio errado ou firewall/ISP | Internet instavel derruba o tunel |
| RED-035 | Seguranca | Software | Firewall/antivirus bloqueia rede | auto | LAN OK, bloqueio por perfil Publico ou regra local | Antivirus com protecao de rede ativa |
| RED-036 | Modem/Operadora | Hardware | Modem com LED vermelho/piscando | assistido | Gateway responde mas WAN sem conectividade | Falha temporaria na linha externa |
| RED-037 | Sinal Operadora | Hardware | Sem sinal vindo da operadora | assistido | LAN OK em todos os hosts, WAN fora | Interrupcao geral da operadora |
| RED-038 | Wi-Fi | Hardware | Wi-Fi nao pega em um comodo | assistido | RSSI muito baixo em area especifica | Parede grossa entre os comodos |
| RED-039 | Wi-Fi | Hardware | Repetidor nao funciona direito | assistido | Roaming instavel / SSID duplicado / sinal de origem fraco | Aparelho longe demais do ponto |
| RED-040 | Wi-Fi | Software | Rede pede senha errada sempre | hibrido | SSID duplicado/clonado ou perfil antigo corrompido | Rede clonada com o mesmo nome |

## 3. Coleta Automatica Equivalente por Sistema Operacional

Use esta tabela para implementar os coletores nativos no agente do pendrive com saida normalizada.

| Verificacao | Windows (PowerShell / CMD) | macOS (zsh / utilitarios nativos) | Linux (iproute2 / systemd / NetworkManager) |
| :--- | :--- | :--- | :--- |
| Inventario de NICs e status | `Get-NetAdapter \| Select Name,Status,LinkSpeed,MacAddress` | `networksetup -listallhardwareports` e `ifconfig` | `ip -j link show` e `lspci \| grep -iE 'net\|eth\|wifi'` |
| Link fisico / erros de cabo | `Get-NetAdapterStatistics` e `Status/LinkSpeed` | `ifconfig en0` (status, media) e `netstat -I en0` | `ethtool <iface>` e `ip -s link show <iface>` |
| IP, mascara, DHCP e gateway | `Get-NetIPConfiguration` / `ipconfig /all` | `ipconfig getpacket en0` e `route -n get default` | `ip -j addr show` e `ip -j route show default` |
| DNS configurado e teste | `Get-DnsClientServerAddress` e `Resolve-DnsName` | `scutil --dns` e `dig` / `nslookup` | `resolvectl status` ou `/etc/resolv.conf` e `dig`/`getent hosts` |
| Cache DNS / renovacao (acao) | `Clear-DnsClientCache` / `ipconfig /renew` | `dscacheutil -flushcache` / `ipconfig set en0 DHCP` | `resolvectl flush-caches` / `nmcli con up <id>` |
| Arquivo `hosts` | `C:\Windows\System32\drivers\etc\hosts` | `/etc/hosts` | `/etc/hosts` |
| Wi-Fi (SSID, RSSI, canal, seguranca) | `netsh wlan show interfaces` e `show networks mode=bssid` | `wdutil info` ou `system_profiler SPAirPortDataType` | `nmcli -t dev wifi list` e `iw dev <iface> link` |
| Ping em camadas e perda | `Test-Connection -Count 10` (GW, `8.8.8.8`, dominio) | `ping -c 10 <alvo>` | `ping -c 10 <alvo>` |
| Proxy e VPN ativos | `netsh winhttp show proxy`, registro `Internet Settings`, `Get-VpnConnection` | `scutil --proxy` e `scutil --nc list` | `env \| grep -i proxy`, `nmcli con show --active` |
| Perfil de rede e Firewall | `Get-NetConnectionProfile` e `Get-NetFirewallProfile` | `socketfilterfw --getglobalstate` | `ufw status` / `firewall-cmd --state` / `nft list ruleset` |
| Tabela ARP / conflito IP | `Get-NetNeighbor` e eventos `Tcpip` (Event ID 4199) | `arp -a` e `log show` | `ip neigh show` e `dmesg` / `journalctl` |
| Relogio e sincronismo NTP | `w32tm /query /status` e `Get-Date` | `sntp` / `systemsetup -getusingnetworktime` e `date` | `timedatectl status` |
| Uso de banda local | `Get-Counter` / `Get-NetTCPConnection` | `nettop -P -L 1` e `lsof -i` | `ss -tunap` e `/proc/net/dev` |
| Compartilhamento / Spooler | `Get-SmbShare` e `Get-Service Spooler,Dhcp,Dnscache` | `sharing -l` e `lpstat -p` | `testparm -s` / `smbstatus` e `lpstat -p` |

## 4. Regras de Inferencia do Motor (Arvore Rapida)

1. **Sem NIC fisica listada** -> Acionar `RED-019` (Hardware/Driver/BIOS).
2. **NIC presente, `Status != Up` / sem carrier (Ethernet)** -> Acionar `RED-001` / `RED-020` / `RED-026`.
3. **NIC Ethernet Up com `LinkSpeed <= 100 Mbps` em porta GbE ou erros RX/TX crescentes** -> Acionar `RED-009` / `RED-011` / `RED-027`.
4. **IPv4 ausente ou `169.254.x.x`** -> Acionar `RED-013` / `RED-014` (verificar servico DHCP cliente e adaptadores virtuais).
5. **Conflito de IP nos logs/ARP** -> Acionar `RED-015`.
6. **Ping gateway falha (com IP valido)** -> Suspeita de gateway errado, firewall local ou rede/switch (`RED-002`, `RED-024`, `RED-035`).
7. **Ping gateway OK + Ping `8.8.8.8` falha** -> Verificar proxy/VPN/firewall local (`RED-003`, `RED-035`, `WIN-025`); se limpo, apontar link/modem/operadora (`RED-003`, `RED-036`, `RED-037`).
8. **Ping `8.8.8.8` OK + Resolucao DNS falha** -> Acionar `RED-016` / `RED-018` / `WIN-026`; se falha parcial, inspecionar `hosts` (`RED-017`).
9. **Wi-Fi ativo com RSSI < -75 dBm ou canal congestionado** -> Acionar `RED-005`, `RED-006`, `RED-023`, `RED-038`.
10. **Relogio dessincronizado (> 5 min)** -> Alertar impacto em `RED-007`, `RED-034` e `RED-035`.
11. **Perfil de rede = Publico** -> Alertar bloqueio de descoberta/SMB/firewall (`RED-029`, `RED-030`, `RED-035`).
12. **Ping continuo com perda > 1% ou jitter alto** -> Acionar `RED-031`, `RED-032`, `RED-033`, `RED-034`.
