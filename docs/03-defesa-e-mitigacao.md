# 3. Defesa, detecção e mitigação

Uma defesa eficaz combina controles de autenticação, redução da superfície exposta, telemetria e resposta. Bloqueio de conta isoladamente pode ser abusado para causar negação de serviço; escolha limites e recuperação com o responsável pelo serviço.

## Controles preventivos

- **MFA:** exija autenticação multifator, principalmente em acesso remoto e contas privilegiadas. Prefira métodos resistentes a phishing quando disponíveis.
- **Senhas e contas:** use senhas únicas e longas, gerenciador de senhas, armazenamento com hash forte e sal, contas individuais e privilégio mínimo. Remova contas padrão e desabilite contas inativas.
- **Limitação de tentativas:** aplique rate limiting por conta e origem, atrasos progressivos e detecção adaptativa. Considere reputação de dispositivo/rede e evite respostas que revelem se uma conta existe.
- **Bloqueio progressivo:** configure limiar e período de recuperação compatíveis com o risco. Registre bloqueios e forneça um processo seguro de desbloqueio; monitore tentativas de bloqueio deliberado de usuários.
- **CAPTCHA e automação:** use CAPTCHA como camada complementar em pontos de risco, não como substituto de MFA, limitação de taxa e monitoramento. Garanta acessibilidade e proteção contra abuso de terceiros.
- **Criptografia e protocolos:** desative FTP puro; prefira SFTP ou FTPS conforme arquitetura. Desative SMBv1 e NetBIOS quando não necessários; limite SMB a redes e hosts que precisam dele.
- **Exposição mínima:** não publique FTP/SMB na Internet. Use firewall para permitir somente as origens necessárias e mantenha aplicações e sistemas atualizados.
- **DVWA:** mantenha aplicações deliberadamente vulneráveis confinadas ao laboratório e remova-as de ambientes de produção.

## Logs e sinais de detecção

Centralize e sincronize logs de aplicação, sistema, firewall e identidade. Preserve horário, serviço, resultado (sucesso/falha), identificador de conta protegido, origem e motivo do bloqueio. Não grave senhas, cookies de sessão ou tokens em logs.

Sinais que merecem correlação:

- aumento de falhas por conta, origem, serviço ou janela temporal;
- várias contas com falhas próximas vindas da mesma origem;
- tentativas distribuídas em origens diferentes contra a mesma conta;
- falhas seguidas de sucesso, especialmente em conta privilegiada;
- acessos FTP/SMB fora do padrão ou a partir de segmentos inesperados;
- sequência de bloqueios de contas, mudanças incomuns de agente/dispositivo ou tráfego fora do horário habitual.

Configure alertas com limiares ajustados à linha de base e um canal de escalonamento. Evite alertas com credenciais ou dados pessoais em texto aberto.

## Resposta a incidente

1. Valide o alerta e delimite contas, hosts, serviços e período afetados.
2. Preserve logs e evidências com controle de acesso; não armazene segredos em relatórios.
3. Contenha a origem conforme política, proteja contas afetadas e invalide sessões quando apropriado.
4. Revise sucessos, alterações de privilégios, arquivos e acessos subsequentes. Redefina credenciais potencialmente expostas por canal seguro.
5. Corrija a causa (controles ausentes, serviço legado, regra de firewall ou conta sem uso) e monitore recorrência.
6. Documente impacto, decisões e ações corretivas; restaure o ambiente de laboratório se aplicável.

## Verificação defensiva pós-exercício

Em uma avaliação autorizada, valide que limites, alertas e bloqueios produziram eventos observáveis e que o serviço permaneceu disponível. Faça essa revisão por meio de logs e métricas do ambiente controlado; não use a documentação como autorização para executar tentativas. Critérios de sucesso devem medir a eficácia da defesa, não a obtenção de credenciais.
