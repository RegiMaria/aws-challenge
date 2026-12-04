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
1. SAM Template (template.yaml): Exige a diretiva Transform: AWS::Serverless-2016-10-31 no topo para expandir recursos
como AWS::Serverless::Function, AWS::Serverless::Api e AWS::Serverless::SimpleTable. Se houver erro no deploy, o CloudFormation executa rollback automático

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
