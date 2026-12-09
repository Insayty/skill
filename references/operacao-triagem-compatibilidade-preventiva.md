# Operacao de Bancada, Compatibilidade de Hardware e Manutencao Preventiva (v1.0)

Fontes de origem (arquivadas localmente):
- Bonus 06: Tabela de Testes Rapidos (18 sintomas, 4 regras, 6 sintomas enganosos, 4 rotinas)
- Bonus 04: Guia de Compatibilidade (Intel, AMD, DDR3/DDR4/DDR5, Chipsets, 6 erros caros)
- Bonus 03: Checklist Completo de Manutencao Preventiva (11 etapas, 83 verificacoes, folha de OS)
- Bonus 05: Lista de Ferramentas Essenciais (instrumentos de confirmacao de bancada Nivel 2)

---

## 1. Triagem Rapida e Regras de Ouro (Bonus 06)

### 1.1 Quatro Regras Universais

1. **Do simples para o invasivo:** cabo, conector e configuracao antes de abrir; abrir antes de trocar peca; trocar peca e sempre o ultimo passo.
2. **Um teste por vez:** mudar duas variaveis juntas impede saber a causa real e gera retorno de garantia.
3. **Confirme antes de condenar:** peca suspeita so e defeituosa apos teste fora do conjunto ou substituicao por peca comprovadamente boa.
4. **Backup antes de tudo:** em qualquer sintoma de disco, lentidao, travamento ou erro de boot, copie os dados antes de testes longos ou repetidos.

### 1.2 Quando o Sintoma Engana (6 Falsos Positivos Classicos)

Incluir estes alertas no motor de recomendacao para evitar diagnosticos precipitados:

| Parece | Costuma Ser | O que Confirma |
| :--- | :--- | :--- |
| Fonte queimada | Curto contra o gabinete | Placa ligada fora do gabinete sobre superficie isolante |
| Placa-mae morta | Memoria mal encaixada | Teste minimo com um pente por vez |
| Virus deixando lento | Disco em falha | Uso de disco em 100% e setores realocados no SMART |
| Problema de Windows | Memoria com erro | Tela azul que volta mesmo depois de formatar |
| Placa de video com defeito | Monitor na saida errada | Trocar cabo e conferir entrada/saida dedicada vs placa-mae |
| Processador queimado | Pasta termica seca | Temperatura registrada sob carga antes de desligar |

### 1.3 Quatro Rotinas de Bancada (Impasses)

1. **Teste Minimo (nao completa POST):** desconectar discos, GPU, perifericos e USB frontal; manter apenas placa-mae, CPU, cooler, 1 pente de RAM e fonte; ligar via pinos `POWER SW`; se passar do POST, reconectar um item por vez.
2. **Teste da Fonte (sem sinal de energia):** conferir chave 110/220 V -> testador ATX ou clipe (fio verde + preto) -> se girar, medir tensoes no conector 24 pinos com multimetro (girar sem carga nao prova estabilidade sob carga).
3. **Hardware ou Software (travamento, lentidao, BSOD):** iniciar pelo **pendrive Live** ou Modo Seguro; se o defeito sumir -> software; se continuar -> hardware (confirmar com MemTest86 e SMART/CrystalDiskInfo antes de formatar).
4. **Isolar a Memoria (instabilidade sem causa aparente):** desligar da tomada -> limpar contatos dourados com borracha branca seca -> testar 1 pente por vez no slot indicado no manual (mesmo pente falha em todos slots = pente ruim; todos pentes falham no mesmo slot = slot ruim).

### 1.4 Tabela de Triagem Ultrarrapida e Erro Caro a Evitar (`NAO FACA`)

| Sintoma | Primeiro Passo | NAO FACA (Erro Mais Caro) |
| :--- | :--- | :--- |
| Nao liga, sem sinal | Tomada e cabo de forca | Trocar fonte antes de descartar curto contra o gabinete |
| Liga, sem video | Entrada selecionada no monitor | Ligar monitor na placa-mae havendo GPU dedicada instalada |
| Beeps no POST | Contar padrao e checar tabela da placa | Condenar placa antes de consultar padrao daquele fabricante |
| Desliga apos minutos | Tocar dissipador / ver ventoinha | Comecar pelo SO (desligamento seco e termico ou eletrico) |
| Reinicia durante o uso | Monitorar temperatura sob carga | Formatar antes de descartar hardware/energia |
| Trava e congela | Monitorar temperatura + Event Viewer | Reinstalar SO por padrao (trava com som em loop e hardware) |
| Superaquecimento | Monitorar carga + limpar dissipador | Aplicar pasta termica em excesso |
| Nao completa POST | Teste minimo | Trocar placa-mae sem teste minimo |
| Cheiro de queimado | Desligar da tomada imediatamente | Religar "so para ver o que acontece" (propaga o dano) |
| Tela azul ao iniciar | Anotar codigo de parada (Stop Code) | Formatar antes de identificar a causa (RAM/disco volta) |
| Extremamente lento | Uso de disco no Gerenciador + SMART | Vender upgrade de RAM antes de checar saude do disco |
| Erro de boot | Ordem de boot na BIOS | Rodar reparo de boot no disco errado (checar letra e tamanho) |
| SSD/HD nao aparece | Lista de discos na BIOS | Formatar ou inicializar antes de descartar falha fisica |
| Perde data e hora | Medir bateria CMOS (CR2032 < 2,8 V) | Retirar bateria com cabo de forca na tomada (standby ativo) |
| Sem audio | Conferir dispositivo de saida padrao | Reinstalar driver antes de checar se HDMI roubou a saida |
| Sem rede por cabo | Observar LEDs da porta + testar cabo | Trocar placa de rede antes de testar cabo comprovadamente bom |
| USB nao reconhece | Testar nas portas traseiras | Forcar conector USB frontal (invertido queima porta/pendrive) |
| Alerta amarelo | Ler codigo de erro nas propriedades | Usar instalador automatico de site agregador (versao errada) |

### 1.5 Instrumentos de Confirmacao de Bancada (Bonus 05 - Nivel 2)

Para transformar suspeita em laudo fechado quando o pendrive apontar falha fisica: multimetro digital, testador ATX, adaptador USB para SATA/M.2, fonte comprovadamente boa de teste, pente de RAM de teste (DDR4/DDR3), SSD de teste com SO limpo e testador de cabo de rede RJ45.

---

## 2. Guia de Compatibilidade de Hardware para Upgrades (Bonus 04)

### 2.1 Quatro Perguntas Obrigatorias (Na Ordem)

1. **Soquete:** o soquete do processador e o mesmo da placa-mae? (Obrigatorio, mas nao suficiente.)
2. **Chipset/Geracao:** o chipset suporta aquela geracao especifica?
3. **Versao da BIOS:** a BIOS instalada ja possui microcodigo para aquele processador?
4. **Tipo de Memoria:** DDR3, DDR4 ou DDR5 bate com a placa? (Sem adaptacao possivel.)

*Regra:* a fonte definitiva e sempre a lista `CPU Support` e `Memory QVL` no site oficial do fabricante usando o **modelo exato serigrafado na PCB**.

### 2.2 Tabelas de Soquetes Intel e AMD (Desktop)

**Intel:**

| Soquete | Geracoes | Chipsets Comuns | Memoria |
| :--- | :--- | :--- | :--- |
| LGA 1151 | 6a e 7a (Skylake, Kaby Lake) | H110, B150, B250, H170, Z170, Z270 | DDR4 (algumas DDR3L) |
| LGA 1151 v2 | 8a e 9a (Coffee Lake) | H310, B360, B365, H370, Z370, Z390 | DDR4 |
| LGA 1200 | 10a e 11a (Comet/Rocket Lake) | H410, B460, H470, Z490, B560, H570, Z590 | DDR4 |
| LGA 1700 | 12a, 13a e 14a (Alder/Raptor Lake) | H610, B660, H670, Z690, B760, Z790 | DDR4 ou DDR5 (depende da placa) |
| LGA 1851 | Core Ultra serie 2 (Arrow Lake) | H810, B860, Z890 | DDR5 |

**AMD:**

| Soquete | Geracoes | Chipsets Comuns | Memoria | Tipo de Pinos |
| :--- | :--- | :--- | :--- | :--- |
| FM2+ / AM3+ | Plataformas antigas | A88X, 970, 990FX | DDR3 | PGA (pinos no CPU) |
| AM4 | Ryzen 1000 a 5000 (serie G tem iGPU) | A320, B350, B450, B550, X370, X470, X570 | DDR4 | PGA (girar cooler antes de puxar) |
| AM5 | Ryzen 7000, 8000 e 9000 | A620, B650, B650E, X670, X670E, B840, X870 | DDR5 | LGA (pinos na placa) |

**Faixas de Chipset:** Entrada (`H310/H410/H610/H810`, `A320/A620`: menos portas/PCIe, sem OC); Intermediaria (`B360..B860`, `B350..B840`: melhor custo-beneficio e VRM); Topo (`Z390..Z890`, `X470..X870`: overclock Intel com CPU sufixo K, mais linhas PCIe).

### 2.3 Geracoes de Memoria (DDR3, DDR4, DDR5)

| Caracteristica | DDR3 | DDR4 | DDR5 |
| :--- | :--- | :--- | :--- |
| Pinos Desktop (DIMM) | 240 | 288 | 288 |
| Pinos Notebook (SODIMM) | 204 | 260 | 262 |
| Tensao Padrao | 1,5 V | 1,2 V | 1,1 V |
| Velocidades Comuns (MT/s) | 1333 - 1866 | 2133 - 3600 | 4800 - 6400 |

- **Dual Channel:** instalar em slots alternados conforme manual (geralmente `A2` e `B2`).
- **XMP / EXPO:** pentes rodam no padrao JEDEC base ate ativar XMP (Intel) ou EXPO (AMD) na BIOS.
- **Mistura de pentes:** nivela pela menor frequencia e pode perder dual channel simetrico.

### 2.4 Seis Erros Mais Caros de Compatibilidade (Alertas Automaticos de Upgrade)

1. Comprar Intel 8a/9a geracao para placa serie 100/200 (LGA 1151 != LGA 1151 v2).
2. Instalar Ryzen 5000 em placa B450/X470 sem atualizar a BIOS antes com o CPU antigo.
3. Comprar placa LGA 1700 DDR5 tentando reaproveitar DDR4 do cliente.
4. Instalar dois pentes nos slots errados (roda em single channel silenciosamente).
5. Vender upgrade de RAM para notebook sem verificar se a memoria e soldada ou se ha slot livre.
6. Trocar CPU ou GPU sem recalcular a potencia da fonte (e sem checar altura do cooler e comprimento da GPU no gabinete).

---

## 3. Checklist de Manutencao Preventiva e Modelo de OS (Bonus 03)

Estrutura padrao de **11 etapas (83 verificacoes)** para gerar checklists interativos e laudos de Ordem de Servico:

1. **Recepcao e Registro:** marca, modelo, numero de serie, fotos externas, acessorios, relato literal do cliente, senhas/criptografia (BitLocker/FileVault/LUKS), comportamento inicial, ciencia sobre risco de dados.
2. **Backup e Seguranca de Dados:** checar SMART antes de copiar, copiar pastas do usuario, validar abertura no destino, registrar tamanho/local, reter backup ate a retirada.
3. **Inspecao Interna:** descarregar energia, protecao ESD, fotografar montagem antes de soltar cabos, checar capacitores, queimados/oxidacao, espacadores, parafusos soltos e estado dos cabos.
4. **Limpeza:** poeira em dissipadores/ventoinhas/filtros (travando as pas ao soprar), borracha branca nos contatos RAM, ar nos slots, alcool isopropilico 99%, grade da fonte e carcaca.
5. **Sistema Termico:** remover pasta antiga com isopropilico, camada fina e uniforme, aperto em cruz, `CPU_FAN`, giro livre, sentido do fluxo (frente/baixo entra; traseira/topo sai), cabos fora das pas.
6. **Alimentacao:** 24 pinos, EPS 4/8 pinos, PCIe GPU, chave 110/220 V, potencia compativel, organizacao de cabos, painel frontal.
7. **Armazenamento:** SMART completo (horas, setores realocados, temperatura), espaco livre >= 15%, cabo SATA firme, parafuso M.2, aviso por escrito se houver desgaste.
8. **Memoria e Placa-mae:** travas fechadas, slots do manual, MemTest86 (minimo 1 passe), pilha CMOS >= 2,8 V, persistencia de data/hora fora da tomada, ordem de boot, estabilidade XMP/EXPO.
9. **Sistema Operacional e Seguranca:** updates, drivers oficiais, Gerenciador sem alertas, startup enxuto, remocao de indesejados (com autorizacao), antivirus, `sfc` + `DISM`, Event Viewer, limpeza temp/lixeira, plano de energia, ativacao/licenca, ponto de restauracao.
10. **Testes Finais (antes de fechar):** 30 minutos de uso continuo, temperatura sob carga, todas portas USB (frontais e traseiras), audio e microfone, cabo e Wi-Fi, saida de video real do cliente, 3 reinicios estaveis, desligamento limpo.
11. **Entrega ao Cliente:** todos parafusos/paineis, limpeza externa, devolucao de acessorios, explicacao clara, registro do que foi trocado e do que segue em risco, local/prazo do backup, garantia por escrito, data de saida e tecnico responsavel.
