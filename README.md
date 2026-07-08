# Technical Test Senior Software Engineer

Bootstrap em Kotlin/JVM para uma arquitetura de armazenamento de arquivos grandes baseada em upload direto para S3, processamento assíncrono e metadados transacionais.

Este repositório ainda não implementa a solução. A intenção aqui é deixar apenas a base do projeto pronta para evoluir a partir da proposta arquitetural, sem endpoints, workers, integrações AWS ou modelo de dados produtivo.

## Escopo deste bootstrap

Incluído:

- Projeto Gradle Kotlin DSL.
- Kotlin/JVM com Java 21.
- Spring Boot como base da API.
- Dependências mínimas para API HTTP, validação, JSON Kotlin, actuator e testes.
- Classe principal da aplicação.
- Teste de carregamento de contexto.

Fora do escopo por enquanto:

- Upload multipart para S3.
- Presigned URLs.
- Persistência em PostgreSQL/Aurora.
- Redis.
- SNS/SQS.
- Workers de antivírus, OCR, thumbnails ou metadados.
- CloudFront, Terraform/CDK ou infraestrutura AWS.

## Tese arquitetural

A API deve ser stateless e não deve receber o corpo dos arquivos. Ela autentica, autoriza, cria sessões de upload, gera URLs pré-assinadas e finaliza o multipart upload. Os bytes fluem diretamente do cliente para o S3.

Componentes previstos para a implementação:

| Responsabilidade | Escolha proposta |
| --- | --- |
| API principal | Kotlin/JVM + Spring Boot |
| Armazenamento binário | Amazon S3 privado |
| Upload grande | S3 Multipart Upload + presigned URLs |
| Metadados | Aurora PostgreSQL ou PostgreSQL em RDS |
| Cache e coordenação leve | Redis/ElastiCache opcional |
| Eventos | Transactional Outbox + SNS |
| Filas | SQS Standard + DLQ |
| Processamento pesado | ECS/Fargate, EKS ou AWS Batch |
| Download | CloudFront + S3 privado + signed URLs/cookies |

## Fluxo de alto nível

1. Cliente solicita uma sessão em `POST /v1/uploads`.
2. API valida usuário, permissões, quota, tamanho e tipo do arquivo.
3. API cria a sessão de upload e inicia o multipart upload no S3.
4. Cliente envia partes diretamente ao S3 usando URLs pré-assinadas.
5. Cliente chama `POST /v1/uploads/{uploadSessionId}/complete`.
6. API finaliza o multipart upload, valida o objeto com `HeadObject` e registra evento na outbox.
7. Publisher envia evento para SNS.
8. SQS distribui tarefas para antivírus e, depois do arquivo limpo, para thumbnails, OCR e extração de metadados.
9. Download só é liberado quando a versão estiver pronta e com `scan_status = CLEAN`.

## Estrutura atual

```text
.
├── build.gradle.kts
├── gradle/
├── gradlew
├── settings.gradle.kts
└── src/
    ├── main/
    │   ├── kotlin/com/viniciusandrade/technicaltest/
    │   │   └── TechnicalTestSeniorSoftwareEngineerApplication.kt
    │   └── resources/application.properties
    └── test/kotlin/com/viniciusandrade/technicaltest/
        └── TechnicalTestSeniorSoftwareEngineerApplicationTests.kt
```

## Requisitos

- JDK 21.
- Bash ou shell compatível para usar o Gradle Wrapper.

## Como rodar

```bash
./gradlew test
```

```bash
./gradlew bootRun
```

Com a aplicação rodando:

```bash
curl http://localhost:8080/actuator/health
```

## Próximos passos naturais

Quando a implementação começar, a evolução deve ser incremental:

1. Criar o modelo de metadados e migrations PostgreSQL.
2. Implementar criação de sessão de upload.
3. Adicionar geração de URLs pré-assinadas para partes.
4. Implementar finalização idempotente do multipart upload.
5. Publicar evento via outbox.
6. Criar workers SQS idempotentes.
7. Implementar autorização de download via CloudFront signed URL.

Esses passos não foram implementados neste bootstrap para manter o repositório fiel ao escopo inicial: setup primeiro, solução depois.
