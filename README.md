# Estudo documental: Medusa, força bruta e password spraying

> **Escopo:** este repositório é um estudo **teórico e documental**. Não foram executados testes em VMs: o ambiente disponível não tem hardware/condições para isso. Os cenários descritos são destinados exclusivamente a um laboratório isolado e autorizado com Kali Linux, Metasploitable 2 e DVWA. Os exemplos de tentativa de autenticação são deliberadamente incompletos e não executáveis.
"
## Objetivos do desafio

- Entender, em nível conceitual, como tentativas repetidas de autenticação diferem entre FTP, formulários web e SMB.
- Distinguir força bruta clássica de *password spraying* e compreender o papel do inventário prévio do laboratório.
- Reconhecer riscos e sinais de tentativas de autenticação sem atacar sistemas.
- Planejar mitigação, monitoramento e uma arquitetura de laboratório isolada.
- Documentar referências de sintaxe sem fornecer uma receita de execução de ataques.

## Conteúdo

- [Fundamentos e ética](docs/01-fundamentos-e-etica.md): conceitos, autorização, limites e escopo.
- [Cenários FTP, web e SMB](docs/02-cenarios-ftp-web-smb.md): diferenças entre protocolos, portas, exemplos conceituais de Medusa e Nmap.
- [Defesa e mitigação](docs/03-defesa-e-mitigacao.md): prevenção, detecção e resposta.
- [Arquitetura do laboratório](diagramas/arquitetura-rede-lab.md): separação de rede e componentes.
- [Usuários fictícios](exemplos/users-exemplo.txt) e [senhas fictícias](exemplos/passwords-exemplo.txt): formato ilustrativo, sem credenciais utilizáveis.
- [Referência de comandos](exemplos/comandos-referencia.sh): comentários e modelos intencionalmente não executáveis.

## Alvos didáticos mencionados

Metasploitable 2 é uma VM deliberadamente vulnerável. DVWA (*Damn Vulnerable Web Application*) é uma aplicação intencionalmente insegura para treinamento. Use-os somente em uma rede virtual isolada, sem encaminhamento de portas para a Internet e sem dados reais. O Kali Linux é a estação de análise; não é autorização para testar qualquer outro host.

## Limites dos exemplos

Os materiais não incluem comandos prontos de tentativa de senha, listas reais, credenciais, automação, contorno de controles ou instruções para alvos públicos. A referência de Medusa registra apenas a forma conceitual dos parâmetros, sem uma invocação funcional. Para exercícios práticos, siga o roteiro oficial do curso em um ambiente descartável e autorizado, com supervisão e limites explícitos.
