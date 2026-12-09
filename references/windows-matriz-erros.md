# Matriz de Erros do Windows (v1.0)

Fonte de origem (arquivada localmente): +30 Diagnosticos Visuais de Erros do Windows (`WIN-001` a `WIN-030`).

## 1. Integracao e Consolidacao com HW e RED

Evite duplicar verificacoes no coletor Windows mantendo rastreabilidade de todos os codigos:

- **Novos cenarios exclusivos (15 fichas):** `WIN-003`, `WIN-004`, `WIN-008`, `WIN-009`, `WIN-012` a `WIN-018`, `WIN-020`, `WIN-028`, `WIN-029`, `WIN-030`.
- **Enriquecem fichas existentes (4 fichas):** `WIN-002` (`HW-046`: `INACCESSIBLE_BOOT_DEVICE`), `WIN-021` (`HW-042`: Event ID `4101` + DDU), `WIN-024` (`HW-098`: Propriedades do Servidor de Impressao), `WIN-025` (`RED-002`/`003`: `netsh winsock reset` com alerta para VPN/filtros).
- **Sobreposicao direta (11 fichas):** `WIN-001` (`HW-091`), `WIN-005` (`HW-090`), `WIN-006` (`HW-034`), `WIN-007` (`HW-093`), `WIN-010` (`HW-055`), `WIN-011` (`HW-057`), `WIN-019` (`HW-092`), `WIN-022` (`HW-014`), `WIN-023` (`HW-086`), `WIN-026` (`RED-016`/`018`), `WIN-027` (`HW-094`).

## 2. Catalogo Completo (`WIN-001` a `WIN-030`)

| Codigo | Categoria | Tipo | Problema | Modo | Assinatura / Gatilho | Causa Mais Comum | Relacionados |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| WIN-001 | Inicializacao | Software | Nao inicia e abre Reparo Automatico | live | Loop de Reparo Automatico | Arquivos de boot corrompidos | HW-091 |
| WIN-002 | Inicializacao | Hardware | Erro `INACCESSIBLE_BOOT_DEVICE` | live | BSOD no boot, disco some no Setup / AHCI vs RAID | Disco de sistema em falha | HW-046 |
| WIN-003 | Inicializacao | Software | Tela azul `CRITICAL_PROCESS_DIED` | auto | BSOD segundos apos logon, estavel em Safe Mode | Driver de sistema com falha | HW-003 |
| WIN-004 | Inicializacao | Software | Erro `0xc0000225` na partida | live | Dispositivo de boot ausente / EFI ou BCD quebrado | Registro de boot corrompido | HW-009 |
| WIN-005 | Inicializacao | Software | Trava na tela de carregamento | live | Circulo gira infinito antes do login | Servico travado na partida | HW-090 |
| WIN-006 | Atualizacao | Software | Reinicia sozinho depois do Update | auto | Reinicio pos-update + erro critico em eventos | Driver novo com falha | HW-034 |
| WIN-007 | Atualizacao | Software | Update falha e desfaz alteracoes | auto | Reversao no boot, < 20 GB ou `SoftwareDistribution` | Arquivos do pacote corrompidos | HW-093 |
| WIN-008 | Atualizacao | Software | Windows Update travado na mesma % | auto | Porcentagem parada por horas (checar I/O antes de agir) | Fila do Windows Update travada | - |
| WIN-009 | Atualizacao | Software | Erro `0x80070002` ao instalar pacote | auto | Arquivo nao encontrado, relogio errado, `BITS`/`wuauserv` | Cache do Windows Update corrompido | - |
| WIN-010 | Desempenho | Software | Sistema lento depois da atualizacao | auto | Lentidao pos-pacote, indexacao, driver basico | Tarefas de fundo em execucao | HW-055 |
| WIN-011 | Desempenho | Hardware | Disco em 100% de uso constante | auto | Disco 100% em idle, busca/antivirus/SMART | Disco mecanico no fim da vida | HW-057 |
| WIN-012 | Desempenho | Software | Alto uso de CPU por processo sistema | auto | Processo sistema ~100% (checar caminho fora de `System32`) | Indexacao de busca em execucao | - |
| WIN-013 | Desempenho | Software | Memoria em uso alto sem programa aberto | auto | RAM > 80% idle, crescimento de pool paginado/nao paginado | Programas abrindo junto com sistema | - |
| WIN-014 | Disco | Software | Espaco em disco sumindo sozinho | auto | Barra C vermelha, Temp, VSS, SoftwareDistribution, nuvem, hiberfil | Arquivos temporarios acumulados | - |
| WIN-015 | Sistema | Software | Menu Iniciar nao abre | auto | Botao Iniciar/busca sem resposta, apps UWP desregistrados | Processo do menu travado | - |
| WIN-016 | Sistema | Software | Barra de tarefas travada | auto | Relogio congelado, icones nao respondem | Explorador de Arquivos travado | - |
| WIN-017 | Sistema | Software | Explorador de Arquivos reiniciando | auto | Tela pisca, erro `explorer.exe` + DLL no log, miniaturas | Extensao de menu com falha | - |
| WIN-018 | Contas/Login | Software | Login nao aceita a senha correta | hibrido | Senha/PIN recusados, layout/Caps Lock/relogio BIOS | Caps Lock ou layout errado | NB-013 |
| WIN-019 | Contas/Login | Software | Sistema entra com perfil temporario | auto | Chave `.bak` em `ProfileList` ou disco cheio | Perfil do usuario nao carregou | HW-092 |
| WIN-020 | Contas/Login | Software | Loop de login volta a tela de bloqueio | live | Logoff imediato; checar `Winlogon` (`userinit`, `Shell`) | Chave `userinit` apontando errado | - |
| WIN-021 | Drivers | Software | Driver de video parou e se recuperou | auto | Tela pisca preta + Event ID `4101` (Display) | Driver de video com falha | HW-042 |
| WIN-022 | Drivers | Software | Dispositivo com Codigo de Erro 43 | auto | Triangulo amarelo + Code 43 + falta energia USB | Driver com arquivos corrompidos | HW-014 |
| WIN-023 | Drivers | Software | Som parou apos a atualizacao | auto | Icone X vermelho, `Audiosrv`, driver substituido | Driver de audio substituido | HW-086 |
| WIN-024 | Aplicativos | Software | Impressora nao conclui a instalacao | hibrido | Spooler parado, restos no Servidor de Impressao, conta limitada | Driver errado para a versao | HW-098 |
| WIN-025 | Rede | Software | Conectado mas sem acesso a internet | auto | Triangulo amarelo, APIPA, proxy ou Winsock corrompido | Roteador ou modem travado | RED-002, 003 |
| WIN-026 | Rede | Software | Erro de DNS ao abrir qualquer site | auto | Ping IP OK, nome falha, `hosts` alterado | Servidor de DNS fora do ar | RED-016, 018 |
| WIN-027 | Ativacao | Software | Windows nao ativa e acusa erro | auto | Erro `0xC004F074`, `slmgr /dlv`, relogio, OEM vs Retail | Chave nao corresponde a versao | HW-094 |
| WIN-028 | Aplicativos | Software | Erro de DLL ausente ao abrir app | auto | `MSVCP140.dll` / `VCRUNTIME`, quarentena AV, falta VC++ | Pacote Visual C++ ausente | - |
| WIN-029 | Sistema | Software | Restauracao do sistema nao conclui | auto | Erro `0x80070091`, protecao off, servico `VSS` parado | Antivirus bloqueando o processo | - |
| WIN-030 | Contas/Login | Software | Acesso negado na pasta do proprio usuario | auto | SID orfao/proprietario, heranca quebrada, EFS (cadeado) | Perfil do usuario recriado | - |

## 3. Auditoria Automatica Especifica para o Agente Windows (Somente Leitura)

Comandos PowerShell/CMD para coletar assinaturas `WIN-001` a `WIN-030` sem alterar o sistema do cliente:

| Alvo de Auditoria | Comando de Coleta (Somente Leitura) | Fichas Cobertas |
| :--- | :--- | :--- |
| Servicos criticos | `Get-Service wuauserv,BITS,VSS,WSearch,Spooler,Audiosrv,sppsvc \| Select Name,Status,StartType` | WIN-007, 009, 011, 023, 024, 027, 029 |
| Registro `Winlogon` | `Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' \| Select Userinit,Shell` | WIN-020 |
| Perfis `.bak` (`ProfileList`) | `Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList' \| Where Name -like '*.bak'` | WIN-019 |
| Event ID `4101` (TDR Video) | `Get-WinEvent -FilterHashtable @{LogName='System';Id=4101} -MaxEvents 20` | WIN-021 |
| Crashes do `explorer.exe` | `Get-WinEvent -FilterHashtable @{LogName='Application';Id=1000} \| Where Message -match 'explorer.exe'` | WIN-016, 017 |
| Processos CPU fora de `System32` | `Get-Process \| Sort CPU -Descending \| Select -First 10 Name,Id,CPU,Path` | WIN-012 |
| Vazamento de memoria / Pool | `Get-Counter '\Memory\Pool Paged Bytes','\Memory\Pool Nonpaged Bytes','\Memory\% Committed Bytes In Use'` | WIN-013 |
| Consumo de disco (Temp/Update/VSS/Hiber) | `vssadmin list shadowstorage` + tamanho de `C:\Windows\SoftwareDistribution`, `hiberfil.sys`, `pagefile.sys` | WIN-007, 008, 014, 029 |
| Pacotes Visual C++ instalados | `Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* \| Where DisplayName -match 'Visual C\+\+'` | WIN-028 |
| Historico e falhas de Update | `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Microsoft-Windows-WindowsUpdateClient';Level=2} -MaxEvents 20` | WIN-006, 007, 008, 009 |
| Licenca e ativacao | `cscript //nologo C:\Windows\System32\slmgr.vbs /dlv` | WIN-027 |

## 4. Regras de Seguranca do Modulo Windows

1. **Nunca recomendar download de DLL avulsa (`WIN-028`):** orientar instalacao oficial do Microsoft Visual C++ Redistributable nas duas arquiteturas (**x86 e x64**) e checar quarentena do antivirus.
2. **Protecao de pastas do sistema e EFS (`WIN-030`):** nunca assumir propriedade (`takeown`) em `C:\Windows` ou `Program Files`; se a pasta de dados tiver atributo de criptografia (EFS), alertar para exportar/recuperar o certificado antes de qualquer formatacao.
3. **Resets de rede (`WIN-025`):** alertar que `netsh winsock reset` pode afetar clientes de VPN e filtros de seguranca; documentar configuracoes ativas antes.
4. **Update travado ou revertendo (`WIN-007`, `WIN-008`):** verificar atividade real de disco/rede antes de forcar desligamento; nunca interromper uma reversao em andamento.
5. **Reparo de boot (`WIN-001`, `WIN-002`, `WIN-004`):** sempre validar letra e tamanho da unidade com `diskpart` antes de `bootrec` ou `bcdboot`, e checar SMART antes de rodar `chkdsk /r`.
