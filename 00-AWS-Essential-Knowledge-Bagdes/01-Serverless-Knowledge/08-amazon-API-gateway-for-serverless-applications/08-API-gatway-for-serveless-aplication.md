# Amazon API Gateway for Serverless Applications

## 1. Visão Geral e Objetivos do Curso
O Amazon API Gateway atua como a "porta de entrada" (front door) escalável para
suas funções AWS Lambda e backends, permitindo desacoplar aplicações monolíticas e gerenciar todo o ciclo de vida das APIs.

Objetivos Principais:
Desacoplamento de Monólitos: Identificar casos de uso iniciais onde API Gateway + Lambda quebram monólitos maiores.

Planejamento de APIs: Definir tipos de endpoints, cache, métodos de autorização, planos de uso (usage plans) e estágios (stages).

Comunicação em Tempo Real: Criar aplicações de mensagens em tempo real usando WebSocket APIs.

Prática e Testes: Criar APIs do zero no console, testar com mock endpoints e implantar com segurança.

Observabilidade: Analisar tráfego via Amazon CloudWatch para otimizar validações, respostas e mapeamentos.

Versionamento Dinâmico: Integrar API Gateway como fonte de eventos para o Lambda utilizando Lambda Aliases e API Gateway Stage Variables.

## 2. Desafios de Gerenciamento e O Papel do API Gateway

Expor APIs diretamente sem uma camada de gerenciamento traz desafios como controle de múltiplas versões, picos de tráfego, segurança e rastreamento de terceiros.

O API Gateway resolve isso processando centenas de milhares de chamadas concorrentes e gerenciando nativamente:

Gerenciamento de Tráfego e Throttling

Suporte a CORS (Cross-Origin Resource Sharing)

Autorização e Controle de Acesso

Monitoramento e Versionamento de APIs

**Exemplos Reais de Uso:**

API de Previsão do Tempo (Weather Bureau API): Apps móveis 
chamam o API Gateway, que aciona uma função Lambda integrada a um sistema externo de meteorologia.

Provedores de Identidade Social (Social IdP): Autenticação de usuários via Amazon, 
Facebook ou Google antes de liberar o acesso aos dados de backend.
