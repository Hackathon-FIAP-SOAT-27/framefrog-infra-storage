# framefrog-infra-storage

Terraform da **camada base** do FrameFrog: os recursos que ficam sempre ligados, porque custam
quase nada parados e recriá-los a cada teste daria trabalho (DNS, chaves, buckets). Também
guarda os buckets de dados e a distribuição da SPA.

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> A alocação de recursos entre os repositórios de infra é *proposta* e será confirmada na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Recursos

| Recurso | Uso |
|---|---|
| Bucket de estado do Terraform (com lock) | Estado remoto de todos os repositórios de infra (bootstrap) |
| Route 53 — hosted zone `framefrog.com.br` | Registros `app.`, `api.`, `auth.`, `ws.`; validação ACM; SPF, DKIM e DMARC do SES |
| ACM | Certificados TLS (o do CloudFront em `us-east-1`) |
| KMS | Chaves para S3, RDS, SQS/SNS e Secrets Manager |
| S3 — vídeos | Upload multipart; vídeo apagado após o processamento; limpeza de multipart incompleto |
| S3 — zips | Lifecycle de **7 dias** |
| S3 — site | Bundle da SPA, privado, acessível só pelo CloudFront (OAC) |
| CloudFront | Distribuição de `app.framefrog.com.br` |
| ECR | Repositórios das imagens, com scan e imutabilidade de tag |
| Secrets Manager | Segredos da plataforma (valores inseridos fora do código) |
| IAM — OIDC do GitHub | Roles assumidas pelos pipelines, uma por repositório, com privilégio mínimo |
| AWS Budgets | Teto de **US$ 30/mês**, alertas em 50/80/100% e de previsão; Cost Anomaly Detection |
| SES | Identidade do domínio (DKIM) |

Custo estimado parado: ~US$ 3–5/mês.

## Segurança

- Todos os buckets: bloqueio de acesso público, criptografia KMS, TLS obrigatório na política,
  versionamento no bucket de estado.
- CORS do bucket de vídeos restrito a `https://app.framefrog.com.br`.
- Roles do GitHub limitadas por `repo` e `ref` (`refs/heads/master` para apply).

## Estrutura (proposta)

```text
bootstrap/        # Bucket de estado (aplicado uma única vez, estado local)
terraform/
├── main.tf
├── dns.tf  certs.tf  kms.tf  s3.tf  cdn.tf  ecr.tf  iam-oidc.tf  budgets.tf  ses.tf
├── variables.tf
└── outputs.tf    # IDs e ARNs lidos pelos outros repositórios via remote_state
```

## Passo manual após o primeiro apply

Trocar os nameservers de `framefrog.com.br` no painel do **Registro.br** pelos quatro
nameservers da hosted zone (saída `name_servers`).

## CI/CD

- **PR**: `terraform fmt -check`, `validate`, Checkov/tfsec, `plan` comentado no PR.
- **`master`**: `terraform apply`.
- Este repositório **não** tem workflow de destroy (camada base).
