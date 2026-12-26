# Ferramentas, forks e commits fixados

Os episódios usam forks próprios, fixados por commit, para que a versão analisada continue identificável mesmo que o projeto original mude ou desapareça. Esta tabela é um registro, não uma recomendação de uso.

| Ferramenta | Fork | Commit fixado | Episódios | Licença |
| --- | --- | --- | --- | --- |
| ARTEX | https://github.com/fernandino/ARTEX | `0c64c3958ca8fb815aed6f1c1dc8cd499cd7dcf9` | 1, 4 e 6 | AGPL-3.0 |
| Strix | https://github.com/fernandino/strix | `352d8da049f565b261fb0d9c90e52542358e51be` | 1 | Apache-2.0 |
| Strix 1.8.1 | https://github.com/fernandino/strix | `1435efc26a73d0fcf7f8f2e572c610980716d71d` | 4 | Apache-2.0 |
| CyberStrikeAI 1.8.6 | https://github.com/fernandino/CyberStrikeAI | `3529d6d3af4deba6e3d5bb046b649655460befb6` | 1 (panorama) e 4 | Apache-2.0 |
| HexStrike AI 6.0 | https://github.com/fernandino/hexstrike-ai | `d689933ff579d839c676c82b231f8e98326c5f04` | 1 (panorama) e 4 | MIT |
| PentAGI 2.3.0 | https://github.com/fernandino/pentagi | `bfe9bf15a5748c71d265cad6c1ef8eab293ce98b` | 1 e 4 | MIT |

No episódio 6, somente o conjunto de ferramentas da ARTEX foi usado. O motor da ARTEX não foi iniciado.

## O que a revisão cobriu

A revisão foi estática: leitura do código-fonte fixado, sem executá-lo. Ela não encontrou backdoor nesses commits. Isso não prova que o código é seguro, não cobre outras versões e não cobre imagens prontas distribuídas por terceiros.

## Riscos conhecidos

| Ferramenta | Risco | Cuidado |
| --- | --- | --- |
| ARTEX | Imagens falsas no Docker Hub foram distribuídas com backdoor | Não usar imagens prontas de terceiros |
| Strix | Telemetria externa e verificação de atualização ligadas por padrão | Desligar as duas e bloquear a saída de rede |
| CyberStrikeAI | Módulo de C2 embutido e ligado por padrão no projeto original | Desligar e confirmar na versão em uso que ficou desligado |
| HexStrike AI | API sem autenticação, aberta em todas as interfaces, com falhas públicas: `CVE-2025-35028`, `CVE-2026-90619` e `CVE-2026-90690` | Não expor. Autenticação sozinha não torna uma chamada segura; é preciso isolamento do sistema |
| PentAGI | `CVE-2026-18593` nas versões até 2.1.0. O serviço controla o Docker da máquina onde roda | Usar versão posterior, em VM ou daemon dedicado |

## Regras gerais

1. Fixe por commit e compile a partir do código revisado.
2. Desligue a atualização automática e a telemetria, e bloqueie a saída de rede mesmo assim.
3. Fixe também o modelo e o motor de inferência. Fixar só a ferramenta deixa metade das entradas sem controle.
4. Teste a configuração na versão que vai rodar. Uma opção ignorada pela ferramenta dá falsa sensação de segurança.
