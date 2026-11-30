# 01 - Segurança e Observabilidade para Aplicações Serverless (Security and Observability for Serverless Applications)

Ao final a gente deve:

Objetivos do curso

- Resumir suas responsabilidades relacionadas à segurança de suas aplicações.

- Descrever as maneiras pelas quais a AWS cria isolamento entre funções e entre micro-máquinas virtuais (microVMs).

- Listar as melhores práticas de proteção de infraestrutura e fronteiras de rede para componentes com os quais sua arquitetura serverless possa interagir.

- Listar as melhores práticas para validar entradas e proteger dados em repouso (at rest) e em trânsito (in transit) em uma arquitetura serverless baseada em API.

- Resumir os tipos de alarmes do CloudWatch que você deve implementar para gerenciar suas aplicações serverless.

- Listar as principais considerações para registro de logs com AWS Lambda e Amazon API Gateway, tanto em termos do que capturar quanto do que evitar.

- Comparar as maneiras pelas quais você pode usar CloudTrail, AWS Config e X-Ray para monitorar e responder a anomalias e alterações em sua arquitetura serverless.

## Protegendo Arquiteturas Serverless (Securing Serverless Architectures)

As melhores práticas de segurança não mudam
Quando você projeta arquiteturas serverless, as mesmas melhores práticas aplicadas
para proteger qualquer outra arquitetura na nuvem continuam válidas. Nesta lição, você aprenderá como
aplicar e implementar essas práticas em arquiteturas serverless, incluindo o AWS Lambda.

Recursos principais para salvar e revisar:

- Best Practices for Security, Identity, & Compliance (Melhores Práticas de Segurança, Identidade e Conformidade)

- OWASP Secure Coding Practices Quick Reference Guide (Guia de Referência Rápida de Práticas de Codificação Segura da OWASP)

- Antes de mergulhar em como proteger suas arquiteturas serverless, é importante entender o que a AWS gerencia e pelo que você é responsável.

Modelo de Responsabilidade Compartilhada (Shared Responsibility Model)

O modelo de responsabilidade compartilhada define os aspectos gerenciados 
pela AWS e os aspectos gerenciados por você (cliente). A divisão muda entre a
perspectiva de serviços de infraestrutura e a perspectiva de serviços gerenciados (abstraídos):

Perspectiva de serviços de infraestrutura

- Responsabilidades do cliente (Segurança NA Nuvem / Security IN the Cloud): Dados do cliente;
Gerenciamento de Plataforma e Aplicação; Configuração de Sistema Operacional, Rede e Firewall;
Criptografia de Dados no Lado do Cliente; Criptografia de Dados no Lado do Servidor; Proteção de Tráfego de Rede;
e Controle de Acesso do Cliente.

- Responsabilidades da AWS (Segurança DA Nuvem / Security OF the Cloud): Serviços Fundamentais
da AWS (Computação, Armazenamento, Banco de Dados, Rede); Infraestrutura Global da AWS (Zonas de
Disponibilidade, Regiões, Edge Locations); Endpoints da AWS; e AWS IAM.

Perspectiva de serviços abstraídos (Serverless / Gerenciados):

- As responsabilidades da AWS sobem no gráfico, passando a englobar
também a configuração de sistema operacional, rede e firewall, bem como o gerenciamento de
plataforma e aplicação.

Esse é um dos grandes benefícios das arquiteturas serverless: ao utilizar serviços gerenciados 
da AWS, você transfere uma fatia maior da responsabilidade operacional para a AWS. Você continua 
enfrentando os mesmos desafios de segurança, mas a AWS gerencia grande parte deles em seu nome. 
Por exemplo, no AWS Lambda, você não é responsável pelo sistema operacional ou configuração de rede 
onde suas funções são executadas, nem pelo gerenciamento dos runtimes (a menos que você desenvolva 
custom runtimes).

Três Melhores Práticas de Segurança

As três práticas fundamentais de segurança pelas quais você é responsável são:

1.Seguir o princípio do menor privilégio (Follow the principle of least privilege).

2.Proteger dados em repouso e em trânsito (Protect data at rest and in transit).

3.Auditar seu sistema em busca de alterações, acessos inesperados, padrões incomuns ou erros 
(Audit your system for changes, unexpected access, unusual patterns, or errors).

*(Em outras palavras: deixe entrar apenas quem você convidou, tranque as coisas privadas
e garanta que ninguém esteja fazendo nada inesperado durante a visita.)*

1. Seguir o Princípio do Menor Privilégio

O Amazon API Gateway é a porta de entrada para sua aplicação, 
sendo o ponto ideal para impedir acessos não autorizados às suas APIs.

Limitando o acesso às APIs no API Gateway

Você possui três opções principais para autorizar o acesso às suas APIs através do API Gateway:

- AWS Identity and Access Management (IAM): Melhor opção para clientes que já estão dentro do seu ambiente
AWS ou que podem obter credenciais temporárias do IAM para acessar o ambiente. Adicione permissões restritas (least privilege) à respectiva IAM Role para invocar a API com segurança.

- Amazon Cognito: Fornece um serviço gerenciado com recursos nativos de cadastro e login (sign-in/sign-up) ou atua como um Provedor de Identidade (IdP) em cenários de identidade federada (ideal para aplicações web e mobile quando você ainda não possui um IdP).

- Lambda Authorizers: Invocam uma função Lambda para autenticar e validar um usuário contra um Provedor de Identidade (IdP) existente (como OAuth ou SAML) ou executar lógica adicional de autenticação. Também são úteis para centralizar o acesso a APIs entre múltiplas contas.

> Nota de escala: Quanto maior o ecossistema de APIs usando um Lambda Authorizer,
> maior será o número de invocações concorrentes daquela função. Utilize o cache de
> autorização (authorizer caching) (de 5 minutos a 1 hora) para reduzir o número de invocações repetidas.

Camadas adicionais de proteção na borda e rede

- Fronteiras de rede (VPC): Se sua função Lambda se conectar a uma VPC
ou componentes externos, proteja as fronteiras usando Security Groups e Network ACLs (NACLs).

- AWS WAF: Para APIs públicas, implemente o AWS WAF na frente do API Gateway para bloquear ataques comuns da web.

- Endpoints Otimizados para Borda (Edge-Optimized Endpoints): Fornecem automaticamente uma distribuição gerenciada
do Amazon CloudFront na frente da API, ajudando a mitigar ataques de negação de serviço (DDoS). Em regional endpoints,
você pode adicionar sua própria distribuição CloudFront.

- Validação de Requisições (Request Validation): Use o API Gateway para validar a estrutura do payload
recebido antes mesmo de invocar o backend, mitigando vulnerabilidades comuns da OWASP.

- Políticas de Recursos (Resource Policies): Restrinja ou permita o acesso à API por conta AWS, faixa de IP ou VPC Endpoint.

- Planos de Uso e Chaves de API (Usage Plans & API Keys): Regule o volume de requisições feitas por clientes específicos
aplicando throttling. (Importante: nunca dependa exclusivamente de API Keys como mecanismo de segurança/autenticação).

> Ao autenticar via API Gateway e utilizá-lo como proxy para outros serviços da AWS, você reduz o esforço
> de proteger seus serviços internos contra clientes não autorizados.

2. Proteger seus Dados em Trânsito e em Repouso (Protect Data End to End)
Proteja seus dados de ponta a ponta enquanto entram, são processados ou armazenados na sua aplicação:

**Criptografia em Trânsito e Lado do Cliente:**

- O API Gateway se comunica via HTTPS, mas você ainda deve criptografar o payload no lado do cliente (client-side),
pois informações enviadas no caminho da requisição (request path) ou query strings da URL podem não ser criptografada
s e acabar expostas em logs.

- Para manter a criptografia de ponta a ponta, dados sensíveis devem ser criptografados antes de qualquer processamento ou manipulação.

- Nunca envie, registre em log ou armazene dados sensíveis não criptografados (seja na URL,
  em query strings ou na saída padrão stdout de uma função Lambda). Criptografe o que você escreve (Encrypt what you write).

**Permissões e Funções Granulares no Lambda:**

- Restrinja as permissões na Resource Policy (que define quem pode invocar a função) e
na Execution Policy / Role (que define o que a função tem permissão para fazer).

- Crie funções menores com escopo bem definido e não compartilhe IAM Roles entre funções diferentes.

**Passagem de Dados e Segredos para Funções Lambda:**

Existem três opções principais, e todas suportam criptografia com 
chaves gerenciadas pela AWS ou pelo cliente via AWS KMS:

1.Variáveis de Ambiente (Environment Variables): Escopadas para uma única função Lambda.

2.AWS Systems Manager Parameter Store: Valores podem ser compartilhados entre múltiplas aplicações e funções.

3.AWS Secrets Manager: Valores podem ser compartilhados entre múltiplas aplicações, com o benefício adicional de rotação 
automática de segredos e acesso entre contas (cross-account).

Opções de Criptografia em Repouso para Armazenamento de Dados AWS

| **Armazenamento de Dados (Data Store)** | **Criptografia em Repouso (Encryption at Rest)** |
|---|---|
| **Amazon Simple Storage Service (Amazon S3)** | Configure a criptografia no lado do servidor (*Server-Side Encryption*) usando uma das opções:<br><br>• Chaves gerenciadas pelo Amazon S3 (**SSE-S3**).<br>• Chaves do AWS KMS armazenadas no AWS KMS (**SSE-KMS**).<br>• Chaves fornecidas pelo cliente (**SSE-C**).<br><br>**Nota:** Não é possível aplicar tipos diferentes de criptografia server-side ao mesmo objeto S3 simultaneamente. |
| **Amazon DynamoDB** | Todos os dados são totalmente criptografados em repouso por padrão, usando chaves armazenadas no AWS KMS (chaves de serviço da AWS ou chaves gerenciadas pelo cliente na criação da tabela). |
| **Amazon ElastiCache for Redis** | Aplique criptografia opcional usando criptografia gerenciada pelo serviço ou chaves gerenciadas pelo cliente via AWS KMS. |

Melhores Práticas de Proteção de Dados Serverless (Resumo)

- Aproveite os serviços gerenciados da AWS para reduzir sua carga de gerenciamento de segurança.
- Pense na segurança de ponta a ponta em cada ponto de integração da sua arquitetura distribuída.
- Use permissões e roles do IAM com escopo restrito (narrowly scoped) para proteger o acesso às funções Lambda e demais serviços.
- Crie funções Lambda menores com responsabilidades específicas e não compartilhe IAM Roles entre funções.
- Para passar dados a uma função Lambda, utilize variáveis de ambiente, AWS Systems Manager Parameter Store ou AWS Secrets Manager.
- Não envie, registre em log ou armazene dados sensíveis não criptografados (seja no path HTTP, query string ou saída padrão do Lambda). Criptografe o que você escreve.

Recursos Adicionais (Documentação)
- Use AWS WAF to protect your REST APIs in API Gateway (Blog post)

- AWS WAF documentation

- Protecting data with server-side encryption (Documentação Amazon S3)

- Encryption at rest in Amazon SQS

Serverless Applications Lens - AWS Well-Architected Framework
