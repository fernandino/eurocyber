# Lab GPU Remota

Série sobre como dar a um agente de IA ferramentas de segurança e um modelo poderoso sem dar a ele credenciais nem acesso livre à rede.

| Zona | Papel | O que fica fora dela |
| --- | --- | --- |
| Modelo | Inferência, em GPU alugada (episódio 4) ou em API comercial (episódio 6) | As ferramentas ofensivas |
| Controle | Autoridade sobre nuvem, gastos e acesso, protegida por chave de hardware no episódio 4 | A execução dos agentes |
| Execução | VM isolada com o agente, as ferramentas e os controles de rede | Credenciais de nuvem e a chave real do modelo |

## Episódios

- [Episódio 4: GPU alugada e cinco frameworks ofensivos com IA](ep04-opencode-artex-strix-cyberstrike/README.md)
- [Episódio 6: Claude Code e Claude Mythos 5.2 na stack isolada (em inglês)](ep06-claude-code-mythos-isolated/README.md)
