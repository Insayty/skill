# Info-diagnostico (v3 - Base Unificada)

Base tecnica modular completa em formato de Skill para projetar, codificar e operar um sistema de diagnostico automatizado multiplataforma (**Windows, macOS e Linux**) executavel via pendrive com suporte a **Live Boot**, geracao de laudos, validacao de compatibilidade e ordens de servico preventivas.

## Estrutura do Pacote

```text
info-diagnostico-v3/
├── SKILL.md                                                   # Instrucoes principais, arquitetura em 3 camadas e fluxos
├── README.md                                                  # Documentacao do repositorio GitHub
├── .gitignore                                                 # Ignora PDFs grandes e temporarios locais
└── references/
    ├── rede-matriz-multiplataforma.md                         # 40 diagnosticos de rede (RED-001 a RED-040)
    ├── hw-sw-matriz-multiplataforma.md                        # 120 diagnosticos de hardware e SO (HW-001 a HW-120)
    ├── windows-matriz-erros.md                                # 30 diagnosticos de erros do Windows (WIN-001 a WIN-030)
    ├── notebooks-matriz-diagnostico.md                        # 40 diagnosticos de notebooks (NB-001 a NB-040)
    └── operacao-triagem-compatibilidade-preventiva.md         # Triagem rapida, compatibilidade Intel/AMD/DDR e OS preventiva
```

## Cobertura Total Consolidada

- **230 diagnosticos tecnicos desduplicados** com rastreabilidade cruzada entre modulos (`RED`, `HW`, `WIN` e `NB`).
- **Comandos nativos equivalentes** para Windows (PowerShell/CMD), macOS (zsh) e Linux / Live Boot.
- **Triagem ultrarrapida e alertas `NAO FACA`** (18 sintomas, 4 regras de ouro, 6 sintomas enganosos e 4 rotinas de bancada).
- **Guia de compatibilidade de hardware** (soquetes Intel LGA 1151 a 1851, AMD AM3+/FM2+/AM4/AM5, DDR3/DDR4/DDR5 e 6 erros caros).
- **Checklist de manutencao preventiva e Ordem de Servico** (11 etapas / 83 verificacoes).

## Como atualizar ou subir no GitHub

```bash
cd info-diagnostico-v3
git init
git add .
git commit -m "feat: base completa info-diagnostico-v3 (230 diagnosticos + operacao)"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```

> **Dica:** Se voce ja tinha a pasta `info-diagnostico-v2` no repositorio, substitua pelos arquivos da v3 e faca um commit de atualizacao mantendo o historico limpo.
