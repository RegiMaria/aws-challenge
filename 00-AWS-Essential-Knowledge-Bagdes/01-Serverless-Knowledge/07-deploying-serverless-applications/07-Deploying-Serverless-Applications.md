## 1. Gerenciando Deployments: Serverfull vs. Serverless

Em arquiteturas tradicionais (Serverfull), implantar uma atualização significa enviar o novo código
para cada instância EC2, contêiner ou servidor físico atrás de um Load Balancer.
No mundo Serverless, não existem servidores para gerenciar - um deploy pode ser tão 
simples quanto uma chamada de API atualizando o código de uma função Lambda.

```
[ ARQUITETURA SERVERFULL ]
  ┌──────────┐     ┌────────────────┐     ┌─────────────────────────┐
  │  Código  │ ──► │ Load Balancer  │ ──► │ EC2 / Containers / VMs  │ (Atualiza cada servidor)
  └──────────┘     └────────────────┘     └─────────────────────────┘

  [ ARQUITETURA SERVERLESS ]
  ┌──────────┐     ┌────────────────┐     ┌─────────────────────────┐
  │  Código  │ ──► │  Chamada API   │ ──► │ AWS Lambda / Gerenciado │ (Atualização atômica/gerenciada)
  └──────────┘     └────────────────┘     └─────────────────────────┘
```
**Pilares de um Bom Deployment Serverless:**

- Auditoria e Monitoramento: Usar AWS CloudTrail 
para registrar alterações de estado e Amazon 
CloudWatch para acompanhar métricas automáticas 
(requisições, duração e erros).

- Rollback Rápido: Capacidade de interromper ou reverter automaticamente um deploy
defeituoso caso um alarme seja disparado.

- Automação (CI/CD): Eliminar edições manuais no console em produção, garantindo processos repetíveis e
testados entre os ambientes de Dev, Staging e Prod.

## 2. A Jornada do Desenvolvedor & AWS SAM

Editar funções diretamente no console da AWS serve apenas para experimentos iniciais. 
Para produção, utiliza-se Infraestrutura como Código (IaC) com o AWS Serverless Application Model (AWS SAM) — 
um framework open-source que estende o AWS CloudFormation usando sintaxe simplificada (shorthand).
```
 ┌───────────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────────┐
 │  1. Template SAM  │ ──► │ 2. Teste Local   │ ──► │ 3. Empacotar     │ ──► │ 4. Implantar         │
 │  (template.yaml)  │     │ (sam local ...)  │     │ (sam package)    │     │ (sam deploy)         │
 └───────────────────┘     └──────────────────┘     └────────┬─────────┘     └──────────┬───────────┘
                                                             ▼                          ▼
                                                    [ Bucket Amazon S3 ]       [ Stack CloudFormation ]



```
**Componentes Principais do AWS SAM:**
1. SAM Template (template.yaml): Exige a diretiva Transform: AWS::Serverless-2016-10-31 no topo para
expandir recursos como AWS::Serverless::Function, AWS::Serverless::Api e AWS::Serverless::SimpleTable. Se houver erro no deploy, o CloudFormation executa rollback automático

2.SAM CLI: Permite emular o ambiente do Lambda localmente para executar testes unitários, depurar e invocar funções antes de subir para a nuvem.

3.Deploy em Um Comando (sam deploy --guided): Empacota os artefatos, cria/gerencia o bucket S3 automaticamente, 
exibe o Change Set (prévia do que será criado/alterado) e implanta a pilha no CloudFormation.

4.Serverless Patterns Collection: Repositório oficial (no site e no GitHub) com modelos prontos em 
SAM e AWS CDK para integrar serviços (ex: ALB + Lambda, Amplify + API Gateway + Cognito).

## 3. Compartilhando Dados de Configuração (Configuration Data)

Nunca insira credenciais ou strings de conexão diretamente no código (hardcoding). Compare as abordagens recomendadas:

| **Abordagem** | **Escopo** | **Latência** | **Ideal Para** |
|---|---|---|---|
| **Hardcoding no Código** | Fixo no pacote | Nenhuma | ❌ **Nunca usar** (risco grave de vazamento no Git). |
| **Variáveis de Ambiente** | Única função Lambda | Baixíssima | Configurações simples e isoladas por função (suporta KMS). |
| **AWS Systems Manager Parameter Store** | Compartilhado entre funções/projetos | Pode adicionar latência no *Cold Start* | Gerenciamento centralizado, gratuito, hierárquico (`/dev/`, `/prod/`) e versionado. |

> Dica de Performance (Knowledge Check): Para evitar buscar o parâmetro no Parameter Store a cada invocação,
> carregue o valor fora do handler (armazenando-o em uma variável global). Assim, as invocações Warm reutilizam o
> dado em memória sem latência extra.

## 4. Estratégias de Deployment e Traffic Shifting

No AWS Lambda, a versão editável chama-se $LATEST. Ao publicar uma versão, o Lambda cria um snapshot imutável
(v1, v2, etc.). Um Alias (ex: PROD) é um ponteiro que direciona o tráfego entre versões.

```
1. ALL-AT-ONCE (Tudo de uma vez)
     Alias PROD ─────────────────────────► 100% Versão 2 (Imediato)

  2. CANARY (Canário)
     Alias PROD ──┬── 90% ───────────────► Versão 1 (Estável)
                  └── 10% (por X min) ───► Versão 2 (Nova) ──► Valida ──► 100% Versão 2

  3. LINEAR (Linear)
     Alias PROD ──┬── 90% ──► 80% ──► ... ──► 0%   Versão 1
                  └── 10% ──► 20% ──► ... ──► 100% Versão 2 (Incremento gradual por tempo)
```

**Integração AWS SAM + AWS CodeDeploy***

- DeploymentPreferences: Propriedade no template SAM onde você define regras nativas como AllAtOnce,
Canary10Percent5Minutes, Canary10Percent30Minutes, Linear10PercentEvery1Minute, Linear10PercentEvery10Minutes, etc.

- Alarms: Alarmes do CloudWatch monitoram taxas de erro ou latência durante o traffic shifting. Se dispararem,
o CodeDeploy faz rollback imediato (100% do tráfego volta para a versão anterior).

-Hooks (Pre-Traffic e Post-Traffic): Funções Lambda de validação executadas antes de liberar tráfego para a nova versão (Pre-Traffic)
e depois da mudança de tráfego (Post-Traffic).

## 5. Automatizando o Pipeline de CI/CD & SAM Pipelines

Um pipeline CI/CD automatiza as etapas de `Source -> Build -> Test -> Production`,
idealmente isolando cada ambiente em contas AWS separadas.

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌───────────────────┐     ┌──────────────────┐
 │ Git Repo    │ ──► │ AWS CodePipeline │ ──► │  AWS CodeBuild   │ ──► │  AWS CodeDeploy   │ ──► │  CloudFormation  │
 │ (Push Code) │     │ (Orquestração)   │     │ (Test/Lint/Build)│     │ (Traffic Shifting)│     │ (Atualiza Stack) │
 └─────────────┘     └──────────────────┘     └──────────────────┘     └───────────────────┘     └──────────────────┘
```
**AWS SAM Pipelines**
Recurso do SAM CLI que gera automaticamente templates de CI/CD prontos para AWS CodePipeline,
GitHub Actions, GitLab CI, Jenkins e Bitbucket, seguindo boas práticas multi-conta:

- sam pipeline bootstrap: Executado pelo administrador/operador para criar os recursos base na AWS
(usuário IAM de deploy, permissões e buckets de artefatos para dev e prod).

- sam pipeline init: Executado pelo desenvolvedor para gerar o arquivo de configuração do pipeline (ex: codepipeline.yaml).

- sam pipeline init --bootstrap: Executa ambos os processos em um único fluxo guiado.
