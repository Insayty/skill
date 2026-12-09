# Matriz Multiplataforma - Modulo Hardware e Software (v1.0)

Fonte de origem (arquivada localmente): 120 Diagnosticos Visuais para Hardware e Software (`HW-001` a `HW-120`).

Prefixo padronizado na base: `HW-001` a `HW-120` (correspondente as fichas `001/120` a `120/120` do material original).

## 1. Consolidacao de Sobreposicoes e Integracao com Outros Modulos

Para evitar redundancia no motor de diagnostico mantendo rastreabilidade completa:

- **Rede cabeada / sem IP:** `HW-011` integra-se com `RED-001`, `RED-002`, `RED-013`, `RED-014`.
- **Wi-Fi conectado sem internet:** `HW-108` integra-se com `RED-002`, `RED-003`, `RED-013`, `RED-014`, `RED-016`, `WIN-025`.
- **Sem redes Wi-Fi / cabo ok sem Wi-Fi:** `HW-109` e `HW-112` integram-se com `RED-004`, `RED-007`, `RED-008`, `NB-032`.
- **Quedas e velocidade de internet:** `HW-110` integra-se com `RED-005`, `RED-012`, `RED-021`, `NB-033`; `HW-111` integra-se com `RED-009`, `RED-011`.
- **Descoberta local / pastas / impressora:** `HW-113` integra-se com `RED-029`, `RED-030`.
- **Rede some apos suspensao (`HW-089`):** complementa `NB-027` (falha ao sair da suspensao).
- **Loop direto para o setup da BIOS:** `HW-082` e `HW-114` compartilham a mesma arvore de checagem (disco, cabo, CMOS, tecla presa, UEFI/Legacy).
- **Bateria CMOS / data e hora:** `HW-013` e `HW-080` compartilham checagem de relogio e tensao da CR2032 (< 2,8 V).
- **Reinicia/desliga sob carga ou jogos:** `HW-004`, `HW-008`, `HW-020`, `HW-031`, `HW-037`, `HW-038`, `NB-016`, `NB-019` compartilham telemetria termica (> 85-95 C), linha 12 V (< 11,4 V) e `Kernel-Power 41`.
- **Beeps e erros de POST:** `HW-002`, `HW-006`, `HW-118`, `HW-119`, `HW-120` compartilham fluxo assistido de POST.

## 2. Catalogo Completo das 120 Fichas e Nivel de Automacao

Legenda de modo:

- `auto`: coletavel diretamente pelo agente no SO (Windows/macOS/Linux).
- `live`: requer ou se beneficia de boot Live no pendrive (SO nao sobe ou teste offline de RAM/disco).
- `hibrido`: agente coleta telemetria/evidencias + laudo guia inspecao fisica ou teste externo.
- `assistido`: maquina nao liga, sem video ou falha puramente fisica/eletrica (checklist guiado de bancada).

### 2.1 Energia, Fonte e Nao Liga (`HW-001`, `HW-016` a `HW-025`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-001 | Energia/Fonte | Hardware | Computador nao liga e nao emite sinal | assistido | Sem LED, sem fan, sem POST | Fonte ATX sem saida |
| HW-016 | Energia/Fonte | Hardware | Fonte liga e desliga em ciclo curto | assistido | Fans giram 1 s e param em loop | Fonte em protecao contra curto |
| HW-017 | Energia/Fonte | Hardware | Cheiro de queimado ao ligar | assistido | Odor/fumaca, disjuntor desarma | Fonte com componente queimado |
| HW-018 | Energia/Fonte | Hardware | Fonte com ruido alto ou assobio | assistido | Zumbido/coil whine variando com carga | Rolamento da ventoinha gasto |
| HW-019 | Energia/Fonte | Hardware | Liga sozinho ao conectar na tomada | assistido | Parte sem apertar botao | Retorno de energia ativado na BIOS |
| HW-020 | Energia/Fonte | Hardware | Fonte nao sustenta sob carga | hibrido | Apaga em carga + 12 V < 11,4 V | Fonte com potencia insuficiente |
| HW-021 | Nao Liga | Hardware | Nao liga depois de queda de energia | assistido | Inerte apos apagao/surto | Fusivel da fonte aberto pelo surto |
| HW-022 | Nao Liga | Hardware | Notebook nao liga com bateria, so tomada | auto | Capacidade real < 50% ou 0% travado | Bateria no fim da vida |
| HW-023 | Nao Liga | Hardware | LED da placa acende e nada acontece | assistido | Standby OK, sem partida/fans | Conector EPS de 8 pinos ausente |
| HW-024 | Nao Liga | Hardware | Nao liga apos limpeza ou remontagem | assistido | Funcionava antes de abrir | Painel frontal ligado nos pinos errados |
| HW-025 | Nao Liga | Hardware | So liga com a placa fora do gabinete | assistido | Curto ao montar no chassi | Espacador metalico fora do furo |

### 2.2 Video e Monitor (`HW-002`, `HW-026` a `HW-030`, `HW-101`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-002 | Video | Hardware | Liga mas nao exibe imagem no monitor | assistido | Fans/LEDs ligam, tela sem sinal, sem Num Lock | Memoria RAM mal encaixada |
| HW-026 | Video | Hardware | Sem video apos instalar placa dedicada | assistido | Tela preta com GPU dedicada instalada | Cabo na saida errada (placa-mae) |
| HW-027 | Video | Hardware | Imagem so aparece depois de minutos | assistido | Tela preta a frio, sobe ao aquecer | Capacitores da fonte do monitor |
| HW-028 | Video | Hardware | Monitor pisca e perde o sinal | hibrido | Apagao rapido com audio ativo / Hz alto | Cabo de video com mau contato |
| HW-029 | Video | Hardware | Imagem com faixas e quadrados na tela | hibrido | Artefatos na tela (checar se aparece na BIOS) | Memoria de video (VRAM) com defeito |
| HW-030 | Video | Hardware | Video integrado parou de funcionar | assistido | Saida onboard sem imagem (checar CPU linha F) | Video integrado desativado na BIOS |
| HW-101 | Perifericos | Hardware | Monitor externo nao e detectado | hibrido | 2a tela ausente no SO, cabo ligado | Modo de projecao so na tela interna |

### 2.3 Reinicia ou Desliga Sozinho (`HW-004`, `HW-008`, `HW-031` a `HW-040`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-004 | Temperatura | Hardware | Reinicia sozinho durante o uso | hibrido | Reinicio sem BSOD + CPU > 90 C + KP41 | Superaquecimento do processador |
| HW-008 | Temperatura | Hardware | Desliga sozinho apos alguns minutos | hibrido | Corte total sem reinicio + CPU > 95 C | Dissipador sem contato com a CPU |
| HW-031 | Reinicia | Hardware | Reinicia ao abrir jogos/programas pesados | hibrido | Corte sob carga + GPU/CPU > 90 C + KP41 | Fonte sem potencia para o pico |
| HW-032 | Reinicia | Hardware | Reinicia ao conectar dispositivo USB | assistido | Desarma instantaneo ao plugar USB | Curto na porta USB |
| HW-033 | Reinicia | Hardware | Reinicia em ciclo antes do sistema | assistido | Loop de boot antes do logo/BIOS | Memoria RAM com mau contato |
| HW-034 | Reinicia | Software | Reinicia depois de atualizacao do sistema | auto | Falha coincide com update + estavel em Safe Mode | Driver fora da versao suportada |
| HW-035 | Reinicia | Hardware | Reinicia quando o disco e acessado | hibrido | Queda ao copiar + SMART alerta/cliques | Setores defeituosos no disco |
| HW-036 | Desliga | Hardware | Desliga ao mover ou encostar no gabinete | assistido | Corte seco por vibracao mecanica | Botao do painel com curto |
| HW-037 | Desliga | Hardware | Desliga apenas ao rodar jogos | hibrido | Corte total em jogo + GPU > 90 C | Placa de video superaquecendo |
| HW-038 | Desliga | Hardware | Desliga e so volta depois de minutos | hibrido | Botao morto ate esfriar + KP41 | Protecao termica da fonte atuando |
| HW-039 | Desliga | Hardware | Notebook desliga com bateria pela metade | auto | Corte em % fixo + desgaste > 50% | Celulas da bateria gastas |
| HW-040 | Desliga | Hardware | Desliga ao conectar impressora/periferico | assistido | Corte ao encostar cabo + choque carcaca | Curto no cabo do periferico |

### 2.4 Tela Azul / Kernel Panic (`HW-003`, `HW-041` a `HW-046`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-003 | Sistema Op. | Software | Tela azul logo apos iniciar o sistema | live | Loop BSOD no boot (ex: `0x7B`, `.sys`) | Driver recem-instalado incompativel |
| HW-041 | Tela Azul | Hardware | Tela azul com erro de memoria | live | Stop code de RAM + erros MemTest86 | Pente de memoria com defeito |
| HW-042 | Tela Azul | Software | Tela azul ao usar a placa de video | auto | `VIDEO_TDR_FAILURE` / driver GPU / > 90 C | Driver de video corrompido |
| HW-043 | Tela Azul | Software | Tela azul aleatoria sem padrao | hibrido | Stop codes diferentes a cada queda | Driver de terceiros com falha |
| HW-044 | Tela Azul | Software | Tela azul depois de instalar programa | auto | `SYSTEM_SERVICE_EXCEPTION` / `.sys` novo | Driver instalado junto com o programa |
| HW-045 | Tela Azul | Software | Tela azul ao conectar dispositivo USB | auto | Queda logo apos enumerar USB especifico | Driver do dispositivo com defeito |
| HW-046 | Tela Azul | Hardware | Tela azul com erro de disco de boot | live | Stop code volume de boot + SMART/AHCI | Setores defeituosos no disco |

### 2.5 Superaquecimento e Termica (`HW-047` a `HW-051`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-047 | Superaquec. | Hardware | Processador quente mesmo em repouso | hibrido | CPU > 70 C em idle com uso baixo | Pasta termica seca |
| HW-048 | Superaquec. | Hardware | Notebook esquenta e trava em minutos | hibrido | CPU > 95 C + fluxo de ar fraco | Aletas obstruidas por poeira |
| HW-049 | Superaquec. | Hardware | Placa de video esquenta e jogo engasga | hibrido | GPU > 85 C + queda de FPS/clock | Aletas da placa com poeira |
| HW-050 | Superaquec. | Hardware | Gabinete quente e ventoinhas no maximo | hibrido | Todos sensores altos + RPM maximo | Filtros e ventoinhas com poeira |
| HW-051 | Superaquec. | Hardware | Disco aquecendo e perdendo desempenho | auto | SSD > 70 C + queda de taxa na copia | SSD M.2 sem dissipador |

### 2.6 Lentidao e Desempenho (`HW-005`, `HW-052` a `HW-057`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-005 | Lentidao | Hardware | Extremamente lento em tarefas simples | auto | Disco 100%, SMART alerta, < 15% livre | Disco rigido com setores defeituosos |
| HW-052 | Lentidao | Software | Demora muito para abrir area de trabalho | auto | Logon > 2 min, muitos itens no startup | Muitos programas na inicializacao |
| HW-053 | Lentidao | Hardware | Trava ao abrir o navegador | auto | RAM > 90% + paginacao alta em disco | Memoria RAM insuficiente |
| HW-054 | Lentidao | Software | Programas demoram e ficam sem resposta | auto | Disco saturado, RAM > 90%, plano economico | Disco de sistema saturado |
| HW-055 | Lentidao | Software | Ficou lento depois de uma atualizacao | auto | Lentidao coincide com data de update | Tarefa de pos-atualizacao rodando |
| HW-056 | Lentidao | Hardware | Lento so com arquivos grandes | auto | Taxa cai apos alguns GB / USB 2.0 / cheio | Cache de gravacao esgotado |
| HW-057 | Lentidao | Hardware | Lentidao com o disco sempre em uso | auto | Disco 100% em idle + latencia > 1000 ms | Disco velho e lento (HDD) |

### 2.7 Memoria RAM (`HW-006`, `HW-058` a `HW-062`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-006 | Memoria RAM | Hardware | Placa emite beeps no POST e nao inicia | assistido | Padrao de beeps repetidos, sem video | Memoria RAM mal encaixada |
| HW-058 | Memoria RAM | Hardware | Reconhece menos memoria que a instalada | auto | RAM utilizavel << instalada (32b/msconfig/slot) | Pente mal encaixado no slot |
| HW-059 | Memoria RAM | Hardware | Instavel depois de adicionar um pente | live | Travamentos apos upgrade / kits mistos | Pentes de modelos diferentes |
| HW-060 | Memoria RAM | Hardware | Memoria nao roda na frequencia anunciada | auto | Clock JEDEC base (ex: 2133 vs 3200 MHz) | Perfil XMP/EXPO nao ativado |
| HW-061 | Memoria RAM | Hardware | Travamentos com erro apontando memoria | live | Logs de erro de memoria + MemTest86 (4 passes) | Pente com celula defeituosa |
| HW-062 | Memoria RAM | Hardware | Placa nao aceita a memoria nova | assistido | LED DRAM aceso, sem POST com pente novo | Memoria fora da lista suportada (QVL) |

### 2.8 Armazenamento - SSD e HD (`HW-007`, `HW-063` a `HW-069`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-007 | Armazenam. | Hardware | SSD nao aparece na BIOS nem no sistema | assistido | Unidade ausente no setup/SO | M.2 mal encaixado ou solto |
| HW-063 | SSD e HD | Hardware | HD faz cliques e some do sistema | hibrido | Ruido ritmado + desconexoes/SMART critico | Cabeca de leitura travada |
| HW-064 | SSD e HD | Software | Disco aparece como nao alocado | live | Visivel na BIOS/disco sem tabela de particao | Tabela de particoes danificada |
| HW-065 | SSD e HD | Hardware | SSD com desempenho muito abaixo | auto | Benchmark < 50%, cheio, IDE, TRIM off, > 70 C | SSD quase cheio |
| HW-066 | SSD e HD | Hardware | Disco somente leitura, nao grava | auto | Erro write-protected + desgaste SMART alto | SSD entrou em modo protegido |
| HW-067 | SSD e HD | Hardware | Disco some no uso e volta ao reiniciar | hibrido | Erro controladora em log + queda sob uso | Cabo SATA frouxo ou gasto |
| HW-068 | SSD e HD | Hardware | SSD com capacidade errada no sistema | auto | Capacidade real << anunciada (alem de ~7%) | Particao menor que o disco (ou falso) |
| HW-069 | SSD e HD | Software | Arquivo corrompido com erro de leitura | auto | Falha de leitura/copia + setores pendentes | Setor defeituoso sob o arquivo |

### 2.9 Placa-mae e Processador (`HW-015`, `HW-070` a `HW-079`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-015 | Placa-mae | Hardware | Trava e congela durante o uso | hibrido | Congela com som em loop, sem BSOD | Superaquecimento sob carga |
| HW-070 | Placa-mae | Hardware | Nao reconhece nenhum dispositivo SATA | assistido | Todas portas SATA vazias na BIOS | Portas SATA desligadas na BIOS |
| HW-071 | Placa-mae | Hardware | Nenhum slot PCI Express responde | assistido | GPU/NIC PCIe invisivel, LED VGA | Placa mal encaixada no slot |
| HW-072 | Placa-mae | Hardware | Trilha ou solda rompida na placa | assistido | Falha ao mexer no conector, trilha aberta | Queda ou pancada no gabinete |
| HW-073 | Placa-mae | Hardware | Placa oxidada apos contato com liquido | assistido | Manchas brancas/verdes, falhas erraticas | Liquido derramado sobre a placa |
| HW-074 | Placa-mae | Hardware | Painel frontal do gabinete nao responde | assistido | Botao/LED/USB/audio frontal mudos | Conectores do painel fora de ordem |
| HW-075 | Processador | Hardware | Liga, gira ventoinhas e desliga (2-3 s) | assistido | Desarme imediato apos partida | Cooler mal assentado no processador |
| HW-076 | Processador | Hardware | Processador com frequencia errada | auto | Clock sob carga abaixo do nominal / nome incompleto | BIOS antiga sem o microcodigo |
| HW-077 | Processador | Hardware | Desempenho travado na frequencia minima | auto | Clock preso no minimo sob carga / 1 nucleo | Superaquecimento com reducao (throttling) |
| HW-078 | Processador | Hardware | Processador com pino torto no soquete | assistido | Sem POST ou metade da RAM some apos mexer | Processador retirado com cooler colado |
| HW-079 | Processador | Hardware | Placa nao reconhece processador novo | assistido | LED CPU aceso, volta com CPU antiga | BIOS sem suporte ao modelo novo |

### 2.10 BIOS/UEFI, Inicializacao e Erros de POST (`HW-009`, `HW-013`, `HW-080` a `HW-084`, `HW-114` a `HW-120`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-009 | Inicializacao | Software | Sistema nao inicia e exibe erro de boot | live | Passa do POST, sem dispositivo/BCD quebrado | Ordem de boot alterada na BIOS |
| HW-013 | BIOS/UEFI | Hardware | Perde data e hora ao desligar | hibrido | Pede F1, erro checksum, CMOS < 2,8 V | Bateria CMOS descarregada |
| HW-080 | BIOS/UEFI | Hardware | BIOS nao salva a ordem de boot | assistido | Reseta ao tirar da tomada, relogio atrasa | Bateria CMOS descarregada |
| HW-081 | BIOS/UEFI | Software | Placa nao aceita atualizacao da BIOS | assistido | Utilitario recusa arquivo / pendrive nao FAT32 | Arquivo de BIOS do modelo/revisao errado |
| HW-082 | BIOS/UEFI | Hardware | Inicia direto no setup da BIOS | assistido | Abre BIOS sempre, disco fora da lista | Disco de boot nao detectado |
| HW-083 | BIOS/UEFI | Software | Secure Boot impede a instalacao | assistido | Violacao de seguranca / midia legada | Secure Boot ligado no setup |
| HW-084 | BIOS/UEFI | Software | BIOS nao reconhece pendrive de boot | assistido | Pendrive nao lista no menu de boot | Pendrive gravado de forma errada |
| HW-114 | Inicializacao | Hardware | Entra direto na BIOS toda vez | assistido | Setup abre sempre, sem dispositivo de boot | Disco de sistema nao detectado |
| HW-115 | Inicializacao | Hardware | Demora muito antes de mostrar logotipo | assistido | Tela preta ~1 min antes do POST | Disco secundario demorando a responder |
| HW-116 | Inicializacao | Software | Pede escolher entre dois sistemas ao ligar | auto | Menu dual boot com entrada orfa/duplicada | Entrada antiga no gerenciador de boot |
| HW-117 | Inicializacao | Software | Inicia pela rede (PXE) em vez do disco | assistido | Mostra MAC e espera servidor de rede | Ordem de boot com rede primeiro |
| HW-118 | Erros POST | Hardware | Um beep longo e dois curtos ao ligar | assistido | Padrao sonoro de falha de video | Placa de video sem contato |
| HW-119 | Erros POST | Hardware | Beeps continuos e sem parar ao ligar | assistido | Alarme continuo ate desligar da tomada | Fonte com tensao instavel |
| HW-120 | Erros POST | Hardware | Placa mostra codigo de erro e trava | assistido | Display 2 digitos / LED diagnostico travado | Memoria sem contato no slot |

### 2.11 Drivers e Sistema Operacional (`HW-014`, `HW-085` a `HW-096`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-014 | Drivers | Software | Dispositivo com alerta amarelo no sistema | auto | Erro no dispositivo (ex: Codigo 43) | Driver incorreto ou desatualizado |
| HW-085 | Drivers | Software | Placa de video como dispositivo basico | auto | Microsoft Basic Display / sem 3D / Codigo 43 | Instalacao do driver falhou |
| HW-086 | Drivers | Software | Audio parou depois de atualizacao | auto | Icone X vermelho / servico audio parado | Atualizacao trocou o driver do audio |
| HW-087 | Drivers | Software | Driver volta sozinho para versao antiga | auto | Versao/data reverte apos reinicio | Atualizacao automatica repondo driver |
| HW-088 | Drivers | Software | Dispositivo com desempenho reduzido | auto | Driver generico / link 100 Mbps / modo eco | Driver generico do sistema em uso |
| HW-089 | Drivers | Software | Rede some depois de suspender | auto | NIC desaparece ao acordar, volta no reboot | Economia de energia desligando adaptador |
| HW-090 | Sistema Op. | Software | Trava na tela de boas-vindas | live | Loop no logon, funciona em Safe Mode | Perfil de usuario corrompido |
| HW-091 | Sistema Op. | Software | Reparo automatico em ciclo sem sair | live | Loop de reparo a cada boot | Arquivo de inicializacao corrompido |
| HW-092 | Sistema Op. | Software | Conta abre com perfil temporario | auto | Area vazia, chave `.bak` ou disco cheio | Perfil de usuario corrompido |
| HW-093 | Sistema Op. | Software | Atualizacao falha e reverte sempre | auto | Erro repetido no update, < 20 GB livres | Pouco espaco livre no disco |
| HW-094 | Sistema Op. | Software | Pede ativacao apos troca de peca | auto | Marca d'agua / `slmgr /dlv` / data errada | Licenca presa a placa antiga |
| HW-095 | Sistema Op. | Software | Icones sumiram da area de trabalho | auto | Desktop vazio, disco cheio, `attrib`/nuvem | Exibicao de icones desligada |
| HW-096 | Sistema Op. | Software | Abre lento com erro de servico | auto | Evento de servico falho / dependencia parada | Servico parado ou com inicio atrasado |

### 2.12 Perifericos, Portas e Audio (`HW-010`, `HW-012`, `HW-097` a `HW-100`, `HW-102` a `HW-107`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-010 | Audio | Software | Computador nao reproduz nenhum som | auto | Saida padrao HDMI/errada ou mudo/driver | Dispositivo de saida padrao errado |
| HW-012 | Perifericos | Hardware | Portas USB pararam de reconhecer | hibrido | Controlador travado/erro ou painel frontal | Controlador USB travado no sistema |
| HW-097 | Perifericos | Hardware | Teclado e mouse param apos o POST | hibrido | Funcionam na BIOS, morrem ao subir SO | Driver do controlador USB com falha |
| HW-098 | Perifericos | Hardware | Impressora USB nao e reconhecida | hibrido | Spooler parado, cabo longo (> 3 m) ou driver | Cabo USB com defeito |
| HW-099 | Perifericos | Hardware | Porta USB frontal sem energia | assistido | Traseiras OK, frente morta (checar 5 V) | Conector do painel solto na placa |
| HW-100 | Perifericos | Hardware | Leitor nao le nenhum cartao (SD) | hibrido | Sem montagem/LED, trava lateral ou driver | Contatos sujos no leitor ou cartao |
| HW-102 | Perifericos | Hardware | Dispositivo Bluetooth nao pareia | hibrido | Servico BT, driver, ja pareado ou antena | Aparelho fora do modo de pareamento |
| HW-103 | Audio | Hardware | Som sai distorcido e com chiado | hibrido | Ganho saturado, aprimoramentos ou plugue | Mau contato no conector |
| HW-104 | Audio | Software | Microfone nao capta som | auto | Permissao privacidade off, entrada errada, mudo | Acesso ao microfone bloqueado |
| HW-105 | Audio | Hardware | Som so sai de um lado | hibrido | Balanco L/R deslocado ou plugue/fio partido | Plugue mal encaixado |
| HW-106 | Audio | Software | Audio fica mudo ao tirar o fone | hibrido | Saida presa no fone / deteccao jack / AC97 | Saida padrao presa no fone |
| HW-107 | Audio | Software | Som some ao ligar monitor por HDMI | auto | Saida padrao trocou automaticamente para HDMI | Saida padrao trocada para HDMI |

### 2.13 Rede - Integracao com Modulo Redes (`HW-011`, `HW-108` a `HW-113`)

| Codigo | Categoria | Tipo | Problema | Modo | Equivalente no Modulo Redes | Causa Mais Comum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HW-011 | Rede | Hardware | Sem acesso a rede por cabo | hibrido | `RED-001`, `RED-002`, `RED-013`, `RED-014` | Cabo rompido ou mal crimpado |
| HW-108 | Rede | Software | Wi-Fi conecta mas fica sem internet | auto | `RED-002`, `RED-003`, `RED-013`, `RED-016` | Servidor DNS sem resposta |
| HW-109 | Rede | Software | Notebook nao enxerga redes Wi-Fi | hibrido | `RED-004`, `NB-032` | Modo aviao ligado (tecla Fn) |
| HW-110 | Rede | Hardware | Internet cai em horarios aleatorios | hibrido | `RED-005`, `RED-012`, `RED-021`, `NB-033` | Interferencia no canal do Wi-Fi |
| HW-111 | Rede | Hardware | Velocidade abaixo da contratada | hibrido | `RED-009`, `RED-011` | Enlace negociado em 100 Mbps |
| HW-112 | Rede | Software | Funciona no cabo mas nao no Wi-Fi | hibrido | `RED-004`, `RED-007`, `RED-008` | Driver do adaptador sem fio ausente |
| HW-113 | Rede | Software | Nao enxerga aparelhos da rede | auto | `RED-029`, `RED-030` | Descoberta de rede desativada |

## 3. Coleta Automatica Equivalente por Sistema Operacional

Use esta matriz para implementar os coletores nativos (e o ambiente Live Linux do pendrive) com saida JSON unificada.

| Dominio | Windows (PowerShell / nativos) | macOS (zsh / nativos) | Linux / Live Boot (sysfs / utilitarios) |
| :--- | :--- | :--- | :--- |
| CPU, clock, nucleos e throttling | `Get-CimInstance Win32_Processor`, `Get-Counter '\Processor Information(_Total)\% Processor Performance'` | `sysctl -n machdep.cpu.brand_string hw.ncpu`, `pmset -g thermlog` | `lscpu`, `/sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq` |
| Temperaturas e ventoinhas | WMI `MSAcpi_ThermalZoneTemperature` ou LibreHardwareMonitor CLI | `powermetrics --samplers smc,thermal` (sudo) | `sensors -j` (`lm-sensors`), `/sys/class/thermal/thermal_zone*` |
| Memoria RAM (total, slots, clock, tipo) | `Get-CimInstance Win32_PhysicalMemory`, `Win32_OperatingSystem`, `bcdedit /enum` (truncatememory) | `system_profiler SPMemoryDataType`, `sysctl hw.memsize`, `vm_stat` | `dmidecode -t memory`, `free -b`, `/proc/meminfo` |
| Teste offline de RAM (Live) | `mdsched.exe` (agendado) | Apple Diagnostics (pre-boot) | `memtester` (em execucao) ou `MemTest86+` (no menu de boot do pendrive) |
| Armazenamento, SMART e temperatura SSD/HD | `Get-PhysicalDisk`, `Get-StorageReliabilityCounter`, `smartctl -a -j` | `diskutil list`, `smartctl -a -j` (smartmontools portatil) | `lsblk -J -o NAME,MODEL,SIZE,ROTA,TRAN`, `smartctl -a -j`, `nvme smart-log` |
| Espaco livre, particoes, TRIM e somente leitura | `Get-Volume`, `Get-Disk`, `fsutil behavior query DisableDeleteNotify` | `df -h`, `diskutil apfs list`, `system_profiler SPNVMeDataType` | `df -hT`, `lsblk -f`, `mount \| grep 'ro,'`, `fstrim` |
| Saude de bateria (notebooks) | `powercfg /batteryreport /xml`, `Win32_Battery` | `ioreg -rn AppleSmartBattery`, `system_profiler SPPowerDataType` | `upower -i $(upower -e \| grep BAT)`, `/sys/class/power_supply/BAT*/` |
| GPU, VRAM e driver de video | `Get-CimInstance Win32_VideoController`, `dxdiag /t` | `system_profiler SPDisplaysDataType` | `lspci -nnk \| grep -A3 -i vga`, `nvidia-smi` / `rocm-smi` |
| Drivers com falha / erros de dispositivo | `Get-PnpDevice -Status Error,Degraded,Unknown` (Codigo 43, etc.) | `system_profiler SPUSBDataType SPPCIeDataType`, `kextstat` | `dmesg -l err,warn`, `lspci -k`, `lsusb -t` |
| Eventos criticos, BSOD, KP41 e servicos | `Get-WinEvent` (Kernel-Power 41, BugCheck, Disk, Service Control Manager), `C:\Windows\Minidump` | `log show --predicate 'eventMessage contains "panic"'`, `/Library/Logs/DiagnosticReports` | `journalctl -p 3 -xb`, `/var/crash`, `systemctl --failed` |
| Boot, UEFI/Secure Boot e Dual Boot | `Confirm-SecureBootUEFI`, `bcdedit /enum`, `Win32_BIOS` | `nvram -p`, `csrutil status`, `bless --info` | `efibootmgr -v`, `mokutil --sb-state`, `dmidecode -t bios` |
| Audio e Microfone (saidas/entradas/privacidade) | `Get-CimInstance Win32_SoundDevice`, `Get-Service Audiosrv`, registro privacidade microfone | `system_profiler SPAudioDataType`, `SwitchAudioSource -a` | `pactl list short sinks/sources`, `aplay -l`, `arecord -l` |
| Energia, Suspensao e Startup | `powercfg /getactivescheme`, `Get-CimInstance Win32_StartupCommand`, `Win32_QuickFixEngineering` | `pmset -g`, `launchctl list`, `softwareupdate --history` | `systemctl list-unit-files --state=enabled`, `cat /sys/power/mem_sleep` |
| Integridade de SO e Licenca | `sfc /verifyonly`, `DISM /Online /Cleanup-Image /CheckHealth`, `cscript slmgr.vbs /dlv` | `diskutil verifyVolume /` | `dpkg --verify` / `rpm -Va`, `fsck -n` (somente leitura) |

## 4. Regras de Inferencia e Limiares Criticos do Motor

1. **Trava de seguranca SMART (prioridade maxima):** se `Reallocated_Sector_Ct > 0`, `Current_Pending_Sector > 0`, `Uncorrectable_Error_Cnt > 0`, `Media_Wearout / Percentage_Used >= 90%`, ou disco em modo somente leitura -> marcar **CRITICO**, acionar `HW-005`/`HW-035`/`HW-046`/`HW-063`/`HW-066`/`HW-069` e **bloquear qualquer comando de reparo/gravacao** ate confirmacao de backup.
2. **Termica e Throttling:**

   - CPU em repouso > 70 C -> `HW-047`.
   - CPU sob carga > 90 C (ou > 95 C em notebook) -> `HW-004`, `HW-008`, `HW-048`, `HW-077`.
   - GPU > 85 C -> `HW-028`, `HW-037`, `HW-042`, `HW-049`.
   - SSD > 70 C -> `HW-051`, `HW-065`.

3. **Energia e Bateria:**

   - Evento `Kernel-Power 41` recorrente sem BugCheck -> `HW-004`, `HW-020`, `HW-031`, `HW-038`.
   - Linha 12 V < 11,4 V (sensor/medicao) -> `HW-016`, `HW-018`, `HW-020`, `HW-033`, `HW-119`.
   - Bateria com `FullChargeCapacity / DesignCapacity < 50%` -> `HW-022`, `HW-039`.

4. **Memoria RAM:**

   - RAM utilizavel significativamente menor que instalada (alem da reserva de iGPU) ou `truncatememory` ativo -> `HW-058`.
   - Frequencia atual na base JEDEC com XMP/EXPO disponivel -> `HW-060`.
   - Stop codes de memoria ou erros no MemTest -> `HW-041`, `HW-059`, `HW-061`.

5. **Desempenho e Espaco:**

   - Espaco livre na particao do SO < 15% (ou < 20 GB para updates) -> `HW-005`, `HW-052`, `HW-065`, `HW-092`, `HW-093`.
   - Uso de RAM > 90% com paginacao alta -> `HW-053`, `HW-054`, `HW-057`.
   - Latencia media de disco > 1000 ms ou disco 100% em idle -> `HW-005`, `HW-057`.

6. **Drivers, Audio e Perifericos:**

   - Dispositivo com erro/Codigo 43 ou `Microsoft Basic Display Adapter` -> `HW-014`, `HW-085`.
   - Saida de audio padrao em HDMI com queixa de mudo -> `HW-010`, `HW-107`; servico de audio parado -> `HW-086`; privacidade microfone bloqueada -> `HW-104`.
   - Adaptador de rede com "Permitir desligar para economizar energia" ativo ou Fast Startup ligado com queixa pos-suspensao -> `HW-089`.

7. **Boot, BIOS e Relogio:**

   - Data do sistema atrasada/invalida -> `HW-013`, `HW-080`, `HW-094` (e impacto em `RED-007`, `RED-034`, `RED-035`).
   - Multiplas entradas no gerenciador de boot -> `HW-116`.
   - Particao em estado `Unallocated`/RAW detectada no Live Boot -> `HW-064` (nao formatar; iniciar recuperacao em disco separado).
