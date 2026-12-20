# 2. Cenários: FTP, formulário web e SMB

Os cenários abaixo comparam os pontos de entrada e os controles relevantes. São referências educacionais, não instruções para operar Medusa contra um alvo. As portas são valores comuns e podem variar conforme a configuração; confirme sempre o inventário e a documentação do laboratório.

| Vetor | Serviço/protocolo comum | Porta(s) típica(s) | Particularidades |
|---|---|---|---|
| FTP | FTP sobre TCP | 21 (controle); canal de dados separado, em modo ativo ou faixa configurada no modo passivo | FTP puro não cifra credenciais nem conteúdo. A conexão de dados e o modo configurado afetam firewall e observabilidade. |
| Formulário DVWA | HTTP ou HTTPS | TCP 80 ou 443 | Autenticação ocorre por requisições HTTP; sessão, cookies, CSRF, estado da aplicação, CAPTCHA e limitação por conta/IP influenciam o comportamento. |
| SMB | SMB sobre TCP; NetBIOS em configurações antigas | TCP 445; TCP 139 em cenários NetBIOS legados | SMBv1 é obsoleto e inseguro. Autenticação pode depender de domínio, política de conta e versão/configuração do serviço. |

## Diferenças entre os vetores

- **FTP:** o serviço recebe uma autenticação do protocolo. Uma captura em rede de FTP puro pode expor credenciais; prefira SFTP/SSH ou FTPS conforme a necessidade e desative FTP sem criptografia.
- **Formulário web (DVWA):** não é apenas “uma porta”. O fluxo depende do endpoint, método, parâmetros, tokens anti-CSRF e gerenciamento de sessão. Uma aplicação pode responder de maneira diferente para falha, bloqueio e sessão inválida. Em ambiente real, não tente inferir ou contornar esses controles.
- **SMB:** a autenticação e autorização são integradas ao compartilhamento e às políticas do host/domínio. Restringir a exposição de 445/139 e desativar versões legadas reduz a superfície de ataque.

## Força bruta e spraying no contexto

Na força bruta clássica, várias senhas são associadas a uma conta (ou poucas contas), criando uma sequência de falhas concentrada por identidade. No spraying, uma pequena quantidade de senhas é avaliada em muitas contas, o que pode espalhar os eventos e escapar de controles simplistas que contam apenas falhas por usuário. Ambos podem ser detectados pela correlação entre identidade, origem, serviço e período.

O inventário autorizado é importante para limitar o escopo aos serviços didáticos, reconhecer os protocolos expostos e configurar alertas adequados. Enumerar hosts ou portas não autoriza testar logins nem justifica procurar contas em redes externas.

## Nmap: inventário e leitura dos resultados

Nmap é usado para verificar quais hosts/portas respondem e, quando autorizado, caracterizar serviços. Ele não comprova que uma conta é válida nem que um serviço é vulnerável. No laboratório proposto, use-o somente depois de conferir o endereço da VM na plataforma de virtualização e comparar esse endereço com o escopo escrito.

Um plano mínimo de inventário deve definir:

1. **Alvo:** um endereço atribuído à VM aprovada, não uma rede inteira nem um nome de domínio externo.
2. **Portas:** somente as necessárias para o cenário (por exemplo, as portas comuns da tabela acima); portas alternativas dependem da configuração local.
3. **Tipo de verificação:** escolha uma verificação de portas compatível com a rede virtual e com a autorização. Detecção de versão envia sondagens adicionais e deve ser aprovada separadamente.
4. **Registro:** salve data/hora, endereço autorizado, parâmetros usados e resultado em arquivo protegido, sem dados pessoais desnecessários.
5. **Interpretação:** `open` indica que houve resposta compatível com serviço naquela porta; `closed` e `filtered` não identificam por si só a causa. Resultados podem variar por firewall, rota e configuração.

No formato de uma linha de referência, os componentes são: `nmap`, opções de inventário aprovadas, lista explícita de portas e um único IP privado autorizado. O exemplo comentado em [comandos-referencia.sh](../exemplos/comandos-referencia.sh) é um modelo com campos descritivos, não uma linha pronta para execução. Para este estudo, não são necessários scripts de vulnerabilidade, varredura de rede ampla ou tentativas de autenticação do Nmap.

## Medusa: como interpretar a ferramenta

Medusa organiza verificações de autenticação por **módulos**: um módulo conversa com um tipo de serviço, enquanto os parâmetros específicos variam conforme esse serviço. Em uma avaliação real autorizada, a pessoa responsável precisa conferir a documentação da versão instalada e validar a configuração do serviço; não se deve presumir que um módulo para FTP, SMB e formulário HTTP tenha o mesmo comportamento.

Conceitualmente, uma execução envolve decisões independentes:

- **Destino:** host e serviço estritamente dentro do escopo aprovado.
- **Módulo:** protocolo que corresponde ao serviço confirmado no inventário.
- **Identidades e segredos de teste:** contas descartáveis e valores artificiais criados para o exercício; nunca listas coletadas, credenciais reutilizadas ou senhas de terceiros.
- **Parâmetros do protocolo:** necessários especialmente em formulários web, que podem depender de caminho, método, campos, estado de sessão e token anti-CSRF. Uma simples identificação de porta não fornece esses elementos.
- **Limites e supervisão:** janela, volume máximo, concorrência, observação de bloqueios e critério para interromper. Os limites devem ser definidos pelo responsável pelo laboratório e também respeitar as proteções do serviço.
- **Evidência:** resultado agregado e logs do serviço, sem copiar senhas, tokens ou cookies para relatórios.

Força bruta e *password spraying* descrevem estratégias diferentes de organização das tentativas, não módulos ou garantias de funcionamento. A forma geral e comentada da referência de Medusa em [comandos-referencia.sh](../exemplos/comandos-referencia.sh) identifica os papéis acima, mas omite deliberadamente as opções que tornariam uma tentativa executável. Consulte a documentação oficial da versão apenas em contexto autorizado; este material não é uma receita operacional.

### Diferenças relevantes entre serviços

- **FTP:** o módulo precisa corresponder ao serviço de autenticação disponível. FTP puro também expõe credenciais em trânsito; não use captura de tráfego nem credenciais reais como parte deste estudo.
- **Formulário DVWA:** um formulário web não equivale a uma autenticação FTP/SMB. Endpoint, campos, cookies, tokens e respostas da aplicação influenciam o fluxo. Use somente configuração de laboratório fornecida pelo instrutor; não tente contornar CAPTCHA, CSRF ou bloqueios.
- **SMB:** a resposta depende da versão do protocolo, política de conta e contexto local/domínio. Confirme com o administrador quais contas descartáveis estão aprovadas e não teste contas de domínio ou de usuários reais.

## Referência de sintaxe — não executável

Os exemplos no arquivo [comandos-referencia.sh](../exemplos/comandos-referencia.sh) são comentários. No caso do Nmap, os campos indicam a estrutura de um inventário explicitamente delimitado; no caso do Medusa, indicam apenas as categorias de configuração e não incluem opções CLI, combinações de credenciais ou valores de taxa. Essa distinção é intencional: o documento explica como planejar e interpretar uma avaliação, sem fornecer uma sequência pronta para testar senhas.

## O que comparar num relatório autorizado

Registre, sem senhas ou tokens: serviço e versão observados, controle preventivo presente, tipo de evento de log, latência/indisponibilidade, resposta a falhas repetidas e recomendação. Não inclua listas de contas, respostas brutas da aplicação ou dados que permitam reutilizar sessões.
