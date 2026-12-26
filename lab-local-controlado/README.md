# Lab Local Controlado

Série em que uma ferramenta de ataque com IA roda dentro de um laboratório local: modelo local, alvo próprio, saída para a internet bloqueada e o defensor observando.

| Parte | Papel | Tecnologia |
| --- | --- | --- |
| Modelo local | Raciocínio do agente, sem enviar dados para fora | Modelo aberto da família Qwen |
| Isolamento | Nada é permitido por padrão; as regras ficam fora do alcance do agente | NVIDIA OpenShell |
| Alvo | Aplicação vulnerável de propósito, em rede sem internet | OWASP Juice Shop |
| Defesa | Detecção sobre o tráfego do laboratório | Suricata e Wazuh |

## Episódios

1. [ARTEX, Strix e PentAGI](ep01-artex-strix-pentagi/README.md)
