# AWS-Step-Functions
Este repositório faz parte do desafio da DIO sobre **Workflows Automatizados com AWS Step Functions**.   O objetivo é aplicar os conceitos aprendidos e documentar o processo de construção de um fluxo prático na AWS

Objetivo
Criar, testar e documentar uma **State Machine** usando o AWS Step Functions para orquestrar funções AWS Lambda.

 Tecnologias Utilizadas
- **AWS Step Functions**
- **AWS Lambda**
- **Amazon CloudWatch**
- **Amazon S3** (opcional)
- **AWS Console ou AWS CLI**

![Diagrama do fluxo](./images/diagrama.png)

Fluxo proposto:
1. A Step Function inicia o processo.
2. Invoca uma função Lambda para processar dados.
3. Registra o resultado no CloudWatch.
4. Retorna o status de execução.

```json
{
  "Comment": "Exemplo simples de Step Function",
  "StartAt": "ProcessarDados",
  "States": {
    "ProcessarDados": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIÃO:ID:function:MinhaFuncaoLambda",
      "End": true
    }
  }
}
