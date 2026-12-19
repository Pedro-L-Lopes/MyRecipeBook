# MyRecipeBook

API em construção para um livro de receitas, escrita em C# com ASP.NET Core. O projeto está no início: hoje expõe o endpoint de cadastro de usuário (`POST /api/Users`, que recebe nome, e-mail e senha) e ainda não tem os endpoints de receitas.

## Tecnologias

- C# e .NET 10 (ASP.NET Core)
- Swagger/OpenAPI (Swashbuckle e Microsoft.AspNetCore.OpenApi)
- Solução organizada em camadas, com projeto compartilhado de comunicação (`MyRecipeBook.Communication`)

## Estrutura

```text
src/
  Backend/
    MyRecipeBook.Api/            # API: controllers e configuração
    MyRecipeBook.Application/    # camada de aplicação
    MyRecipeBook.Domain/         # camada de domínio
    MyRecipeBook.Infrastructure/ # camada de infraestrutura
  Shared/
    MyRecipeBook.Communication/  # contratos de requisição/resposta
```

## Como rodar

Pré-requisito: SDK do .NET 10.

```bash
dotnet run --project src/Backend/MyRecipeBook.Api
```

Com a API rodando em ambiente de desenvolvimento, a documentação dos endpoints fica disponível no Swagger.
