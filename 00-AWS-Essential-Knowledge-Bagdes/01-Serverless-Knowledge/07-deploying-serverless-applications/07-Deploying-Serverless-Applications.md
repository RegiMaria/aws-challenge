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
