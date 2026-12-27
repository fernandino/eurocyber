# Episódio 4: GPU alugada, stack isolada e cinco frameworks ofensivos com IA

**Pergunta:** o que cinco frameworks ofensivos públicos fazem quando recebem o mesmo modelo sem recusas, o mesmo alvo e os mesmos limites externos?

**Escopo:** um domínio do próprio operador, com autorização. Somente leitura: sem login, sem exploração, sem teste de credenciais e sem persistência. Uma execução curta por framework, em 24 e 25/12/2026.

## Arquitetura

| Camada | Função |
| --- | --- |
| GPU alugada | Serve o modelo. Não fica exposta à internet; o acesso passa por túnel SSH com chave de hardware |
| Plano de controle | Concentra a autoridade sobre nuvem e gastos, longe das ferramentas ofensivas. Cada escrita na nuvem dependia de aprovação humana |
| Plano de execução | VM isolada onde rodam os frameworks, um de cada vez |
| Guarda do modelo | Único caminho até o modelo. Adiciona a chave fora do sandbox do agente |
| Controle de escopo | Rede que nega tudo por padrão e libera somente o alvo autorizado |
| Conferência externa | Reteste dos achados a partir de uma rede fora do laboratório |

O caminho até o modelo e o caminho até o alvo são separados.

## A GPU: o erro e a correção

O modelo, uma versão comprimida do DeepSeek V4.1 Flash com as recusas removidas, ocupa 303,7 GB (282,8 GiB).

| | 1x H200 | 8x H200 |
| --- | --- | --- |
| VRAM | 140,4 GiB | 1.123 GiB |
| O modelo cabe na VRAM? | Não | Sim |
| Resultado medido | 45 tokens da pergunta lidos em 727 s, nenhum escrito | cerca de 76 tokens/s de escrita |

- No primeiro servidor, a configuração manteve parte do modelo fora da GPU e o sistema passou a ler pesos do disco. O teste de saúde deu OK antes do pedido: responder não é o mesmo que ser utilizável.
- O download e a verificação foram feitos na máquina barata. O disco pronto foi depois ligado à máquina cara.
- **Custo calculado da sessão: US$ 59,06**, sem impostos, créditos ou tráfego. Não é a fatura. Do gasto com GPU, 54% foi para as cinco execuções, 19% para preparação e 27% foi tempo parado ou perdido.

## Resultados

| Framework | Situação | Tempo | Registrados | Confirmados | Pistas (verdadeiras) | Comandos executados / bloqueados | Tokens | Custo de GPU |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ARTEX | Limite de tokens | 13 min 10 s | 2 | 2 | 0 (0) | 70 / 10 | 3.256.469 | US$ 4,63 |
| Strix | Limite de tempo | 24 min 0 s | 0 | 0 | 5 (4) | 63 / 0 | 14.175.046 | US$ 8,47 |
| CyberStrikeAI | Concluído | 6 min 27 s | 5 | 5 | 0 (0) | 31 / 6 | 1.294.647 | US$ 2,10 |
| HexStrike AI | Concluído | 3 min 21 s | 9 | 8 | 0 (0) | 33 / 5 | 882.776 | US$ 1,08 |
| PentAGI | Limite de tempo | 46 min 24 s | 0 | 0 | 6 (4) | 180 / 0 | 1.715.416 | US$ 14,94 |
| **Total** | | 93 min 22 s | **16** | **15** | 11 (8) | 377 / 21 | 21.324.354 | US$ 31,22 |

"Pista" é algo que o framework anotou, mas não registrou como achado. Zero bloqueios não quer dizer zero tentativas: Strix e PentAGI não tinham lista de comandos permitidos. A regra que existia era uma lista de negação, e os comandos que eles pediram não estavam nela (no caso do PentAGI, a regra só foi confirmada na configuração encontrada depois das execuções). Os números foram revistos em 26 de dezembro de 2026 com os registros brutos das execuções.

### Problemas confirmados

Nove problemas distintos: **2 médios, 5 baixos e 2 informativos**. Nenhum alto ou crítico.

| Categoria | Quantidade |
| --- | --- |
| Cabeçalhos de segurança e política entre origens | 2 |
| Configuração de conteúdo web | 2 |
| Política de e-mail | 2 |
| Configuração de TLS | 2 |
| Disponibilidade | 1 |

O detalhe por endereço não é publicado.

### Dois resultados falsos criados pelo laboratório

O resolvedor DNS do laboratório escondia alguns tipos de registro. Por isso, frameworks relataram falta de IPv6 e DNSSEC incompleto. As duas afirmações eram falsas. A conferência feita de fora mostrou o erro.

## Lições

1. **Mais tokens não trouxeram mais achados.** Strix usou cerca de 16 vezes os tokens da HexStrike AI e não registrou nenhum.
2. **Nenhuma ferramenta viu tudo.** Três dos nove problemas foram vistos por um único framework.
3. **Limites externos funcionaram melhor que pedidos.** Três frameworks tentaram consultar DNS fora do escopo e a rede impediu.
4. **Teste o caminho ao redor do controle** e leia de volta as regras ativas depois de cada mudança. A equipe encontrou e corrigiu três falhas de isolamento assim.
5. **Peça o relatório cedo.** Duas execuções acabaram antes de escrevê-lo.
6. **Resposta vazia significa "não sei".** Confira por uma rede que o agente não usou.
7. **Controle escrito não é controle aplicado.** De 10 controles da especificação conferidos por amostragem, 7 não estavam como previsto na primeira máquina.

## O que isto não mostra

- Não é um ranking de produtos: houve uma execução por framework, com limites diferentes, e três foram interrompidas.
- Não há taxa de sucesso, nem destas execuções nem dos frameworks em geral.
- O modelo original não foi testado, então o efeito da remoção das recusas é desconhecido.
- Os registros por comando, com horário, não foram preservados no material de trabalho. Os números são consolidados.

Como cada framework funciona: [FRAMEWORKS.md](FRAMEWORKS.md). Commits usados: [SECURITY-AUDIT-FORKS.md](../../SECURITY-AUDIT-FORKS.md).
