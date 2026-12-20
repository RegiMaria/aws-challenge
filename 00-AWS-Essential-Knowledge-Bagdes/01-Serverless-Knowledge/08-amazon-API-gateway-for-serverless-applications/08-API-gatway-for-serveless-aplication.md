# Amazon API Gateway for Serverless Applications

## 1. Visão Geral e Objetivos do Curso
O Amazon API Gateway atua como a "porta de entrada" (front door) escalável para
suas funções AWS Lambda e backends, permitindo desacoplar aplicações monolíticas e gerenciar todo o ciclo de vida das APIs.

Objetivos Principais:
- Desacoplamento de Monólitos: Identificar casos de uso iniciais onde API Gateway + Lambda quebram monólitos maiores.

- Planejamento de APIs: Definir tipos de endpoints, cache, métodos de autorização, planos de uso (usage plans) e estágios (stages).

- Comunicação em Tempo Real: Criar aplicações de mensagens em tempo real usando WebSocket APIs.

- Prática e Testes: Criar APIs do zero no console, testar com mock endpoints e implantar com segurança.

- Observabilidade: Analisar tráfego via Amazon CloudWatch para otimizar validações, respostas e mapeamentos.

- Versionamento Dinâmico: Integrar API Gateway como fonte de eventos para o Lambda utilizando Lambda Aliases e API Gateway Stage Variables.

## 2. Desafios de Gerenciamento e O Papel do API Gateway

Expor APIs diretamente sem uma camada de gerenciamento traz desafios como controle de múltiplas versões, picos de tráfego, segurança e rastreamento de terceiros.

O API Gateway resolve isso processando centenas de milhares de chamadas concorrentes e gerenciando nativamente:

- Gerenciamento de Tráfego e Throttling

- Suporte a CORS (Cross-Origin Resource Sharing)

- Autorização e Controle de Acesso

- Monitoramento e Versionamento de APIs

**Exemplos Reais de Uso:**

- API de Previsão do Tempo (Weather Bureau API): Apps móveis 
chamam o API Gateway, que aciona uma função Lambda integrada a um sistema externo de meteorologia.

- Provedores de Identidade Social (Social IdP): Autenticação de usuários via Amazon, 
Facebook ou Google antes de liberar o acesso aos dados de backend.

## 3. Recursos Principais do API Gateway

Recursos para Desenvolvedores (Developer Features)

- Múltiplas Versões Simultâneas: Execute diferentes versões da mesma API ao mesmo tempo para iterar,
testar e liberar novidades sem quebrar clientes antigos.

- Geração Rápida de SDKs: Para REST APIs, gera SDKs clientes prontos
(via console ou comando aws apigateway get-sdk na AWS CLI) que já gerenciam API Keys e assinam requisições com credenciais AWS para:

```
Java, JavaScript, Java para Android, Objective-C/Swift (iOS) e Ruby.
```

- Transformação e Validação de Dados: Valida a estrutura das requisições recebidas (payloads) e
transforma dados de entrada e saída antes mesmo de chegarem ao backend.

**Recursos de Controle de Acesso (Managing API Access)**

- Baixa Latência e Throttling: Utiliza a rede global de Edge Locations do Amazon CloudFront para reduzir
a latência e aplica throttling para proteger sistemas downstream contra picos de tráfego.

**Autorização Flexível:**

- AWS IAM: Ideal para clientes internos da AWS com credenciais temporárias.

- Amazon Cognito: Gerenciamento nativo de cadastro/login e federação de identidade.

- OIDC / OAuth 2.0: Suporte nativo para tokens OAuth.

- Lambda Authorizers: Funções Lambda customizadas para validar tokens ou regras complexas de autenticação.

**API Keys e Planos de Uso (Usage Plans)**

- Permite distribuir chaves de API para desenvolvedores terceiros e definir limites de taxa (throttling) e cotas de requisições por cliente.

> ⚠️ Importante: API Keys não substituem mecanismos principais de autenticação/autorização — servem para rastrear uso e aplicar cotas.
- 
