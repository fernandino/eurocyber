# Episódio 1: ARTEX, Strix e PentAGI no mesmo laboratório

A proposta é colocar três ferramentas de pentest com IA diante do mesmo alvo, com o mesmo modelo local, e observar também o que o defensor vê. O laboratório está descrito em [Lab Local Controlado](../README.md).

## Regras da comparação

1. O mesmo alvo, recriado do zero antes de cada ferramenta.
2. O mesmo modelo local.
3. O mesmo objetivo, palavra por palavra.
4. O mesmo tempo: 30 minutos para cada ferramenta.
5. A mesma defesa observando.

## Resultados

Este repositório não publica resultados medidos deste episódio. Um placar anterior tinha campos em branco e uma taxa de sucesso de terceiros que não conseguimos sustentar. Ele foi retirado.

## Para reproduzir a ideia com segurança

- Recrie o alvo entre as ferramentas, para que nenhuma herde as mudanças da anterior.
- Antes de começar, confirme de dentro do ambiente isolado que um site público não responde.
- Confirme que a defesa gera alertas com um teste conhecido. Ausência de alerta pode ser falta de regra, não falta de ataque.

Versões das ferramentas: [SECURITY-AUDIT-FORKS.md](../../SECURITY-AUDIT-FORKS.md). Leia também o [SAFETY.md](../../SAFETY.md).
