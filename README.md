
## 📦 Projeto: AWS Step Functions + Lambda para Acesso Condicional ao S3

### ✨ Descrição

Este projeto implementa uma máquina de estado usando **AWS Step Functions** que executa uma lógica condicional baseada no ano retornado por uma função **Lambda**. Se o ano for 2025, o fluxo acessa um objeto específico no **Amazon S3**. O objetivo é demonstrar como integrar Lambda e S3 dentro de um fluxo de decisão automatizado.

---

### 🧩 Arquitetura

<img center width="684" height="492" alt="image" src="https://github.com/user-attachments/assets/6c195f1c-8a55-434b-bbd9-4c14d8773a17" />

```mermaid
graph TD
    Start --> LambdaCheckYear
    LambdaCheckYear --> CheckYear
    CheckYear -->|year == 2025| AccessS3
    CheckYear -->|outro| EndState
    AccessS3 --> EndState
```

- **LambdaCheckYear**: retorna o ano como dado de entrada para o fluxo.
- **CheckYear**: verifica se o ano é 2025.
- **AccessS3**: acessa um objeto no S3 via Lambda.
- **EndState**: finaliza o fluxo.

---

### 🛠️ Componentes

#### 1. Função Lambda: `LambdaCheckYear`

```python
def lambda_handler(event, context):
    return {
        "year": 2025
    }
```

#### 2. Função Lambda: `AccessS3Object`

```python
import boto3

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    bucket = event.get('bucket', 'meu-bucket')
    key = event.get('key', 'dados/2025.json')

    try:
        response = s3.get_object(Bucket=bucket, Key=key)
        content = response['Body'].read().decode('utf-8')
        return {
            'statusCode': 200,
            'body': content
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'error': str(e)
        }
```

#### 3. Política IAM para Lambda acessar S3

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3Access",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::meu-bucket/dados/2025.json"
    }
  ]
}
```

---

### 🔁 Máquina de Estado (Step Functions)

```json
{
  "StartAt": "LambdaCheckYear",
  "States": {
    "LambdaCheckYear": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:sa-east-1:SEU_ID_DE_CONTA:function:LambdaCheckYear",
      "Next": "CheckYear"
    },
    "CheckYear": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.year",
          "NumericEquals": 2025,
          "Next": "AccessS3"
        }
      ],
      "Default": "EndState"
    },
    "AccessS3": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:sa-east-1:SEU_ID_DE_CONTA:function:AccessS3Object",
      "Parameters": {
        "bucket": "meu-bucket",
        "key": "dados/2025.json"
      },
      "Next": "EndState"
    },
    "EndState": {
      "Type": "Succeed"
    }
  }
}
```

---

### 🚀 Como executar

1. Crie as duas funções Lambda no console da AWS.
2. Configure a role da Lambda com a política de acesso ao S3.
3. Crie a máquina de estado no Step Functions com o JSON acima.
4. Execute o fluxo com input vazio `{}`.
5. Se o ano for 2025, o objeto será acessado no S3.

---

### 📚 Referências

- [AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [Amazon S3](https://docs.aws.amazon.com/s3/)
- [IAM Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)

---

Se quiser, posso gerar os arquivos `LambdaCheckYear.py`, `AccessS3Object.py` e `state-machine.json` para você colar direto no repositório. Quer que eu faça isso?
