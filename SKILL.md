---
name: info-diagnostico-v3
description: Base tecnica modular completa (v3) para projetar, codificar e operar um sistema de diagnostico automatico multiplataforma (Windows, macOS e Linux) em pendrive com Live Boot, gerar laudos tecnicos e ordens de servico preventivas, e validar compatibilidade de upgrades. Use sempre que o usuario mencionar Info-diagnostico, sistema de diagnostico em pendrive, coletores Windows/macOS/Linux, laudos de TI, manutencao preventiva, compatibilidade de hardware (Intel, AMD, DDR3/4/5), ou diagnosticos de Redes (RED-001 a RED-040), Hardware/SO (HW-001 a HW-120), Windows (WIN-001 a WIN-030) e Notebooks (NB-001 a NB-040).
---

# Info-diagnostico v3

Base de conhecimento modular unificada (230 diagnosticos + protocolos de triagem rapida, compatibilidade de hardware e manutencao preventiva) para construir um sistema de diagnostico automatizado multiplataforma (Windows, macOS e Linux) em pendrive e padronizar laudos tecnicos e ordens de servico.

## When to Use

- Ao projetar arquitetura, motor de regras, coletores de telemetria, ambiente Live Boot, interface ou gerador de laudos do sistema de diagnostico em pendrive para Windows, macOS e Linux.
- Ao gerar codigo de coleta, testes automatizados, parsers JSON ou scripts de diagnostico multiplataforma.
- Ao diagnosticar falhas ou emitir laudos usando os codigos padronizados da base (`RED-001` a `RED-040`, `HW-001` a `HW-120`, `WIN-001` a `WIN-030` e `NB-001` a `NB-040`).
- Ao estruturar fluxos de triagem rapida, rotinas de bancada, validacao de compatibilidade para upgrades ou checklists de manutencao preventiva e entrega ao cliente.

## Modulos e Versionamento

Cada modulo mantem uma matriz Markdown estruturada para automacao multiplataforma (os PDFs-fonte permanecem sob guarda local do usuario).

| Modulo | Prefixo / Escopo | Versao | Arquivo de Referencia | Status |
| :--- | :--- | :--- | :--- | :--- |
| Redes e Internet | `RED-001` a `RED-040` | 1.0 | `references/rede-matriz-multiplataforma.md` | Ativo |
| Hardware e Software | `HW-001` a `HW-120` | 1.0 | `references/hw-sw-matriz-multiplataforma.md` | Ativo |
| Erros do Windows | `WIN-001` a `WIN-030` | 1.0 | `references/windows-matriz-erros.md` | Ativo |
| Notebooks e Portateis | `NB-001` a `NB-040` | 1.0 | `references/notebooks-matriz-diagnostico.md` | Ativo |
| Operacao, Compatibilidade e Preventiva | Triagem rapida, Intel/AMD/DDR, 11 etapas OS | 1.0 | `references/operacao-triagem-compatibilidade-preventiva.md` | Ativo |

Quando o usuario enviar um novo PDF no futuro, preserve codigos estaveis, registre apenas novidades ou melhorias sem duplicar testes no motor, e incremente a versao na tabela acima.

## Principios de Arquitetura do Sistema (Pendrive)

1. **Operar em tres camadas complementares:**

   - **Camada 1 - Agente Portatil no SO (Windows, macOS e Linux):** coleta telemetria viva (SMART/desgaste/temperatura de discos, sensores termicos e throttling de CPU/GPU, RAM instalada vs. utilizavel e clock, deteccao automatica de chassi notebook com saude de bateria/carregador/brilho/touchpad/webcam, eventos criticos/BSOD/kernel panic, registro/servicos Windows, drivers com erro, rede em camadas, audio, USB, espaco em disco e perfil de energia).
   - **Camada 2 - Ambiente Live Boot no pendrive (pre-SO):** separa hardware de software na hora (rotina oficial de bancada) e atende maquinas cujo SO nao sobe (`HW-003`, `HW-009`, `HW-046`, `HW-090`, `HW-091`, `WIN-001` a `WIN-005`, `NB-024`) para ler SMART, testar memoria (MemTest), inspecionar particoes nao alocadas (`HW-064`) e executar backup antes de qualquer reparo.
   - **Camada 3 - Fluxo Assistido de Bancada e Laudo/OS:** para falhas sem POST, eletricas, termicas ou mecanicas (`HW-001`, `HW-002`, `HW-006`, `HW-016` a `HW-025`, `HW-118` a `HW-120`, `NB-001`, `NB-004` a `NB-012`, `NB-028`, `NB-030`, `NB-040`), o sistema conduz o tecnico pelas 4 rotinas de bancada, recebe medicoes (ex.: 12 V < 11,4 V, pilha CMOS < 2,8 V, tensao de fonte externa, teste da lanterna) e gera laudo ou ordem de servico preventiva completa.

2. **Quatro regras de ouro embutidas no motor:**

   - Do simples para o invasivo (cabo/configuracao antes de abrir; abrir antes de trocar peca).
   - Um teste por vez (nunca sugerir multiplas trocas simultaneas sem validar a causa).
   - Confirmar antes de condenar (peca suspeita so vira condenada apos teste isolado ou substituicao conhecida).
   - Backup antes de tudo (travar acoes de gravacao/reparo diante de disco em alerta).

3. **Consolidar sobreposicoes mantendo rastreabilidade:** evite rodar o mesmo teste duas vezes no coletor, vinculando codigos equivalentes entre `RED`, `HW`, `WIN` e `NB` conforme mapeado em cada matriz.
4. **Esquema JSON unico entre SOs:** todos os coletores (Windows, macOS, Linux e Live Boot) devem emitir o mesmo formato JSON normalizado para alimentar um unico motor de inferencia e gerador de laudos.

## Steps

### Fluxo A: Projetar ou Codificar o Sistema do Pendrive

1. Leia as matrizes pertinentes em `references/` antes de desenhar coletores, motor de inferencia, interface ou gerador de relatorios.
2. Classifique cada verificacao em `auto` (agente no SO), `live` (ambiente Live Boot), `hibrido` (telemetria + verificacao fisica) ou `assistido` (bancada/externo).
3. Ative automaticamente o modulo de Notebooks (`NB-001` a `NB-040`) apenas quando a deteccao de chassi/bateria identificar equipamento portatil, mantendo laudos de desktop limpos.
4. Modele cada achado no JSON de saida com: `codigo` (ex.: `RED-014`, `HW-047`, `WIN-020`, `NB-031`), `codigos_relacionados`, `modulo`, `camada`, `severidade`, `evidencia_coletada`, `causas_provaveis` (ordenadas por `MAIS COMUM`, `COMUM`, `MENOS COMUM`), `acoes_recomendadas`, `nao_faca` (erro caro a evitar), `bloqueio_seguranca` e `checklist_confirmacao`.

### Fluxo B: Executar Diagnostico, Triagem Rapida ou Emitir Laudo/OS

1. Para triagem inicial ou sintomas enganosos, consulte `references/operacao-triagem-compatibilidade-preventiva.md`.
2. Mapeie sintomas, telemetria ou medicoes para os codigos `RED`, `HW`, `WIN` e `NB` correspondentes.
3. Apresente testes condicionais (`Se [condicao] -> [conclusao/acao]`) na ordem do simples para o invasivo, incluindo o alerta `NAO FACA` quando aplicavel.
4. Quando o usuario solicitar relatorio de manutencao preventiva ou entrega de equipamento, siga as 11 etapas e o modelo de Registro de Ordem de Servico de `references/operacao-triagem-compatibilidade-preventiva.md`.

### Fluxo C: Validar Compatibilidade de Upgrade ou Montagem

1. Consulte a secao de Compatibilidade em `references/operacao-triagem-compatibilidade-preventiva.md`.
2. Valide as 4 perguntas obrigatorias na ordem: Soquete -> Chipset/Geracao -> Versao minima de BIOS -> Tipo de memoria (DDR3/DDR4/DDR5), alem de memoria soldada em notebooks, potencia da fonte e espaco fisico do gabinete.
3. Sempre indique a conferencia final na lista oficial de suporte (`CPU Support` / QVL) pelo modelo exato serigrafado na placa-mae.

## Gotchas

- **Bloqueio de autorun em USB:** Windows, macOS e Linux modernos bloqueiam execucao automatica ao plugar pendrive. Arquiteture com disparo real: launcher portatil com 1 clique, boot Live dedicado ou agente pre-autorizado em frotas gerenciadas.
- **Trava de seguranca para discos em falha (`HW-005`, `HW-035`, `HW-046`, `HW-063`, `HW-064`, `HW-066`, `HW-069`, `WIN-001`, `WIN-002`, `NB-020`, `NB-022`):** nunca automatize `chkdsk /r`, formatacao ou reparo de particao quando o SMART indicar setores realocados/pendentes, desgaste critico, modo somente leitura ou ruido de clique. Exija backup/clonagem primeiro.
- **Risco eletrico, liquido e bateria estufada (`HW-016`, `HW-017`, `HW-032`, `HW-040`, `HW-073`, `NB-001`, `NB-028`, `NB-030`, `NB-039`):** sinalize parada imediata no laudo diante de cheiro de queimado, curto em USB, DC jack superaquecendo, placa umida ou bateria inchada (risco de incendio; nunca perfurar ou recolocar).
- **Travas de software Windows (`WIN-025`, `WIN-028`, `WIN-030`):** nunca recomendar download de DLL avulsa (instalar pacote Visual C++ x86 + x64), nunca assumir propriedade de pastas do sistema (`C:\Windows`), alertar para recuperar chave/certificado antes de formatar pastas criptografadas (EFS) e registrar VPN/filtros antes de `netsh winsock reset`.
- **Armadilhas classicas de compatibilidade:** LGA 1151 (6a/7a gen) e incompativel com LGA 1151 v2 (8a/9a gen); placas AM4 (B450/X470) exigem update de BIOS com o processador antigo antes de receber Ryzen 5000; LGA 1700 aceita DDR4 ou DDR5 conforme a placa, nunca ambos; notebooks podem ter RAM soldada sem slot livre.
- **Relogio e bateria CMOS (`HW-013`, `HW-080`, `WIN-009`, `WIN-018`, `WIN-027`, `RED-007`, `RED-034`):** data/hora incorretas ou CR2032 < 2,8 V quebram Wi-Fi, VPN, login online, Windows Update e ativacao.
