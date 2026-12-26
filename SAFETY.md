# Segurança e uso responsável

Este repositório existe para estudo, engenharia de segurança e defesa. Ele descreve laboratórios; não fornece ferramentas.

1. **Só alvos seus ou com autorização expressa por escrito.** Defina o escopo antes de começar e use modo não destrutivo.
2. **Só laboratório isolado.** Ferramentas ofensivas com IA executam comandos. Mantenha-as longe da máquina de trabalho, em uma VM dedicada, sem acesso aos seus arquivos e com a rede negando tudo por padrão.
3. **O escopo fica na rede, não no prompt.** Uma instrução pede; um controle externo ao agente impede.
4. **Trate modelo, ferramenta e conteúdo do alvo como entrada não confiável.** Um agente que lê conteúdo externo está exposto a Indirect Prompt Injection.
5. **Credenciais fora do alcance do agente.** Separe a autoridade sobre nuvem e gastos do ambiente onde os agentes executam.
6. **Cuidado com a cadeia de suprimentos.** Não use imagens prontas de terceiros nem atualização automática. Veja [SECURITY-AUDIT-FORKS.md](SECURITY-AUDIT-FORKS.md).
7. **Uma pessoa responde pelo resultado.** Confira cada achado por um caminho que o agente não usou, antes de tratá-lo como verdadeiro.
8. **Nada de segredos em material público.** Chaves, tokens, cookies, endereços e nomes de máquinas ficam fora de relatórios, vídeos e repositórios.
