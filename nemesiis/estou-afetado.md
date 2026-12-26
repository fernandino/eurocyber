# NemesIIS (CVE-2026-142748): estou afetado?

Falha crítica (CVSS 9,8) no ASP.NET clássico do .NET Framework rodando no IIS. A Microsoft corrigiu em 8/12/2026, e a exploração em massa começou no dia seguinte. Em vários casos, os atacantes usaram a ARTEX depois da invasão para caçar machine keys, senhas de banco e identidades de nuvem.

**O ponto mais importante:** o patch não invalida uma machine key que já foi roubada. Quem levou a chave continua entrando, mesmo com o servidor atualizado.

## Checklist

1. **Inventário.** Liste todo servidor Windows com IIS e ASP.NET clássico (.NET Framework 3.5 e 4.6.2 a 4.8.1), mesmo sem aplicação própria. ASP.NET Core e .NET 5 em diante não são afetados.
2. **Os dois updates.** Confira o update do .NET Framework de 8/12 e o update fora de ciclo do Windows de 10/12 (CVE-2026-105519). Confira pelo número do build, não pelo painel de gestão, e reinicie a máquina: reiniciar o IIS ou reciclar o app pool não basta.
3. **Exposição.** Ficou exposto na internet sem os dois updates desde 8/12? Trate como comprometido.
4. **Evidências, depois troca de chaves.** Isole o servidor e guarde os logs do IIS antes de reiniciar. Depois gere machine keys novas, inclusive as geradas automaticamente por app pool, e use o mesmo par novo em todos os nós de um web farm. Troque também senhas de banco, tokens, connection strings e identidades de nuvem que o servidor alcançava. Restaurar backup traz a chave velha de volta: não conta como troca.
5. **Caça.**
   - `w3wp.exe` abrindo `cmd.exe`, `whoami.exe` ou `vbc.exe`, ou gravando em `C:\Windows\TEMP\o_*.txt`
   - buscas por `machineKey`, `validationKey` ou `decryptionKey` (findstr, reg.exe, appcmd, `aspnet_regiis -pd`)
   - leituras auditadas do `web.config` (evento 4663)
   - arquivos `.aspx` ou `.ashx` novos em `aspnet_client` ou `App_Start`, tarefas agendadas com nome de update do Edge, admins locais novos, WinRM ou RDP ligados de repente
   - depois da troca: erros de validação de ViewState ou de forms-auth (evento 1316) vindos de origens estranhas indicam que alguém ainda tem a chave velha
6. **Servidores sem correção.** Windows Server 2012 e 2012 R2 não têm correção listada: isole, desligue ou tire da internet. Em servidores que não precisam do IIS, pare o serviço W3SVC.

Uma resposta 404 num teste não prova que o servidor está seguro.

## Fontes

- Cloud Security Alliance, "Patched but Still Owned: ARTEX-Driven ASP.NET Machine Key Theft" (14/12/2026): https://labs.cloudsecurityalliance.org/research/csa-research-note-nemesiis-machine-key-persistence-20261214/
- Crypto Briefing sobre o relatório da Microsoft (12/12/2026): https://cryptobriefing.com/microsoft-artex-ai-nemesiis-iis-flaw/
- Bitdefender (10/12/2026): https://www.bitdefender.com/en-au/blog/businessinsights/nemesiis-ai-agents-join-edge-exploitation-playbook-in-four-hours
