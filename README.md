# Spring Boot com RDS MySQL e AWS Secrets Manager

Este exemplo usa o driver JDBC do AWS Secrets Manager para conectar uma aplicação Spring Boot a um banco MySQL no Amazon RDS. O driver recebe o nome ou ARN do segredo e consulta o Secrets Manager para obter o usuário e a senha do banco.

[Vídeo da demonstração](https://www.youtube.com/watch?v=N_4JmLH4ylc)

## Autenticação na AWS

Use um perfil local do SDK com credenciais temporárias ou uma role associada ao ambiente de execução. Essa identidade precisa de `secretsmanager:GetSecretValue` para o segredo do lab e, se ele usar uma chave KMS gerenciada pelo cliente, acesso a `kms:Decrypt` nessa chave. Mantenha as chaves de acesso e as senhas fora do repositório.

As chaves exibidas em uma versão antiga deste README foram invalidadas e removidas do texto. Use a identidade AWS do seu ambiente para executar o exemplo.

## Configurar e executar

Use Java 11, um RDS MySQL acessível pela rede a partir da aplicação e um segredo com as credenciais do banco. No exemplo abaixo, substitua os nomes ilustrativos pelo seu perfil, região, endpoint e segredo:

```sh
export AWS_PROFILE="perfil-do-lab"
export AWS_REGION="us-east-1"
export AWS_SECRET_JDBC_REGION="$AWS_REGION"
export SPRING_DATASOURCE_URL="jdbc-secretsmanager:mysql://endpoint-do-rds:3306/nome-do-banco"
export SPRING_DATASOURCE_USERNAME="nome-ou-arn-do-segredo"

aws sts get-caller-identity --profile "$AWS_PROFILE"
sh ./mvnw spring-boot:run
```

Com a conexão ativa, a aplicação executa `SELECT curtime()` periodicamente e imprime a hora do banco no terminal.

`SPRING_DATASOURCE_USERNAME` identifica o segredo para o driver. O usuário do MySQL e sua senha vêm do Secrets Manager. O comando do STS confere a identidade AWS que você selecionou sem retornar o valor do segredo.

Consulte o [guia JDBC do AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_jdbc.html) e a [documentação de credenciais do SDK Java 1.x](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html).
