Nota sobre a organização do repositório

Por motivos de segurança, os componentes deste projeto não foram publicados juntos neste repositório. A separação reduz o risco de uso indevido ou de execução acidental do conjunto completo, e limita o impacto caso o repositório seja clonado ou acessado por terceiros sem a devida cautela. Quem precisar do conjunto completo para fins legítimos (estudo, pesquisa ou auditoria) deve entrar em contato com o autor.

1. Antivírus / EDR
Manter o antivírus com assinaturas e mecanismo de detecção sempre atualizados.
Habilitar proteção em tempo real e análise heurística/comportamental.
Em ambientes corporativos, preferir soluções EDR/XDR, que detectam comportamento suspeito além de assinaturas conhecidas.
Fazer varreduras completas periódicas e analisar arquivos baixados antes de abri-los.
2. Firewall
Adotar a política de negar por padrão: bloquear todo tráfego de entrada e saída que não seja explicitamente necessário.
Restringir portas e serviços expostos ao mínimo.
Filtrar tráfego de saída, o que ajuda a impedir comunicação com servidores maliciosos (C2).
Usar segmentação de rede para limitar a movimentação lateral em caso de comprometimento.
Registrar e revisar logs de conexões bloqueadas e suspeitas.
3. Sandboxing
Executar arquivos desconhecidos ou suspeitos apenas em ambiente isolado, como máquina virtual, container ou sandbox dedicada.
Usar VMs sem acesso à rede de produção e com snapshots, para reverter ao estado limpo após os testes.
Desabilitar pastas compartilhadas, área de transferência e dispositivos USB entre host e VM.
Aplicar o princípio do menor privilégio nos processos executados.
4. Conscientização do usuário
Desconfiar de e-mails, links e anexos inesperados, mesmo de remetentes conhecidos.
Verificar o remetente e a URL antes de clicar (phishing).
Nunca habilitar macros ou executar arquivos de origem duvidosa.
Usar senhas fortes, únicas e autenticação em dois fatores (2FA).
Manter sistema operacional e aplicativos atualizados.
Fazer backups regulares (regra 3-2-1) e testar a restauração.
Reportar imediatamente qualquer comportamento suspeito à equipe de segurança ou ao responsável.
5. Boas práticas complementares
Aplicar patches de segurança assim que disponíveis.
Usar contas sem privilégios administrativos no dia a dia.
Monitorar logs e alertas de forma contínua.
Ter um plano de resposta a incidentes documentado.
