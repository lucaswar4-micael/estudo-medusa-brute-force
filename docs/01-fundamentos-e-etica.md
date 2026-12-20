# 1. Fundamentos e ética

## O que está sendo estudado

Uma tentativa de autenticação testa se uma combinação de identidade e segredo é aceita por um serviço. Medusa é uma ferramenta de auditoria de autenticação que oferece módulos para diferentes serviços; seu uso pode gerar bloqueios, alertas e indisponibilidade. Este documento descreve conceitos e riscos, mas não prescreve a execução de tentativas.

- **Força bruta clássica:** testa muitas senhas para uma conta ou um conjunto pequeno de contas. Pode causar bloqueio e ruído elevado.
- **Password spraying:** testa poucas senhas comuns contra várias contas, espaçando as tentativas para reduzir o volume por identidade. Continua sendo uma atividade de alto risco e pode acionar controles por origem, rede ou comportamento.

Nenhuma abordagem é “inofensiva” por usar poucas tentativas. Uma senha reutilizada pode ser válida em outro serviço, e uma autenticação repetida pode interromper contas ou aplicações.

## Por que o inventário importa

Antes de qualquer avaliação autorizada, é necessário saber quais máquinas e serviços pertencem ao laboratório, quem responde por eles e quais contas de teste foram aprovadas. Inventário documentado ajuda a evitar que uma varredura ou tentativa alcance a rede doméstica, corporativa ou pública por engano. Identificar portas abertas não prova que o serviço está vulnerável nem autoriza testar credenciais.

No desenho proposto, o inventário é manual e restrito aos endereços privados previamente atribuídos às VMs. Se a atividade prática não estiver autorizada por escrito, limite-se à leitura desta documentação.

## Regras mínimas de segurança

1. Obtenha autorização explícita e defina escopo, janela, taxa máxima, contatos e critérios de interrupção.
2. Use somente VMs descartáveis, em rede host-only/interna sem rota para a Internet; não use contas reais nem senhas reutilizadas.
3. Faça snapshot antes do exercício e mantenha evidências sem dados sensíveis.
4. Não amplie o escopo com base em serviços encontrados; confirme qualquer alteração com o responsável.
5. Interrompa diante de indisponibilidade, bloqueio inesperado, tráfego fora da rede do laboratório ou dúvida sobre o alvo.
6. Ao terminar, remova dados de teste, restaure snapshots e registre o que foi observado e corrigido.

## Contexto do laboratório

Metasploitable 2 e DVWA são alvos intencionalmente vulneráveis, não padrões seguros para produção. O primeiro pode apresentar serviços legados; o segundo permite estudar falhas de aplicações web. Kali Linux é a estação de análise. A topologia recomendada e os limites de conectividade estão em [arquitetura-rede-lab.md](../diagramas/arquitetura-rede-lab.md).

Este projeto é documental: nenhuma VM, serviço, varredura ou tentativa de senha foi executada durante sua elaboração.
