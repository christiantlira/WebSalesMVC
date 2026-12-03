# WebSalesMVC

Aplicação web em **ASP.NET Core MVC (.NET 8)** para cadastro de vendedores e departamentos e consulta de vendas, com persistência em **MySQL** via **Entity Framework Core**.

> **Projeto de curso.** Este repositório é o projeto final do curso de C# do professor [Nelio Alves](https://github.com/acenelio), que segui fielmente. O domínio (vendedores, departamentos e vendas) é o do curso. Não é um produto original: serve como portfólio do que aprendi sobre MVC, EF Core e LINQ.
>
> **O que adaptei em relação ao curso:**
> - **Bootstrap 5** (o curso usa a versão 3), com ajuste das views.
> - **Remoção do `Startup.cs`**: toda a configuração está no `Program.cs` (modelo moderno do .NET).
> - **Connection string fora do código-fonte**: removida do `appsettings.json` e mantida em **User Secrets**.
> - **Versões mais recentes** do .NET e do Entity Framework Core do que as usadas no curso (.NET 8 e EF Core 9).

## Funcionalidades

- **CRUD de vendedores**: listar, cadastrar, editar, ver detalhes e excluir.
- **CRUD de departamentos**: listar, cadastrar, editar, ver detalhes e excluir.
- **Pesquisa simples** de vendas por período, com data mínima e/ou máxima.
- **Pesquisa agrupada** de vendas por departamento, também filtrada por data mínima e/ou máxima.
- Validação de formulários (Data Annotations, jQuery Validation e Unobtrusive).
- Tratamento de erros de negócio, por exemplo: impedir a exclusão de um vendedor que possui vendas.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Plataforma | .NET 8 (`net8.0`), C# |
| Web | ASP.NET Core MVC com **Razor Views** (`AddControllersWithViews()`) |
| Acesso a dados | Entity Framework Core 9.0.0, Migrations, LINQ |
| Banco de dados | MySQL, via Pomelo.EntityFrameworkCore.MySql 9.0.0 |
| Front-end | Bootstrap 5 (tema Lux), jQuery, jQuery Validation, jQuery Validation Unobtrusive |
| Outros | ViewModels, Data Annotations, injeção de dependência nativa, `async/await` |

## Arquitetura

```
Requisição HTTP
      │
      ▼
 Controller  ──►  Service  ──►  DbContext (EF Core)  ──►  MySQL
      │
      ▼
 View (Razor) ◄── Model / ViewModel
```

- **Controllers** recebem a requisição, validam o `ModelState` e escolhem a view ou o redirecionamento. Exceção: o `DepartmentsController` acessa o `DbContext` diretamente, sem passar por um service.
- **Services** concentram o acesso a dados e as regras simples. Eles interceptam exceções de acesso a dados do EF Core (`DbUpdateException`, `DbUpdateConcurrencyException`) e as relançam como exceções de serviço (`IntegrityException`, `DbConcurrencyException`, `NotFoundException`), que os controllers tratam.
- **DbContext** (`Data/WebSalesMVCContext.cs`) mapeia as entidades para o MySQL.
- **Injeção de dependência:** `SeedingService`, `SellerService`, `DepartmentService` e `SalesRecordService` são registrados com `AddScoped`, como classes concretas (sem interfaces).
- **Seed:** o `SeedingService` popula o banco **apenas em ambiente Development**.
- **Produção:** usa `UseExceptionHandler("/Home/Error")` e `UseHsts`.
- **Localização:** fixada em `en-US` (`UseRequestLocalization`).

## Como executar

### Pré-requisitos

- [.NET SDK](https://dotnet.microsoft.com/download) 8.0 ou superior (o projeto tem como alvo `net8.0`, então o runtime do .NET 8 é necessário)
- MySQL Server em execução localmente (desenvolvido com a versão 8.2.0), com um usuário que possa criar bancos
- Git
- Ferramenta `dotnet-ef`:

```powershell
dotnet tool install --global dotnet-ef --version 9.0.0
```

### Passo a passo

**1. Clone o repositório e entre na pasta do projeto**

```powershell
git clone https://github.com/christiantlira/WebSalesMVC.git
cd WebSalesMVC/WebSalesMVC
```

**2. Configure a connection string com User Secrets**

A connection string **não está** no repositório. Troque os placeholders pelos dados do seu MySQL:

```powershell
dotnet user-secrets set "ConnectionStrings:WebSalesMVCContext" "server=localhost;userid=SEU_USUARIO;password=SUA_SENHA;database=saleswebmvc"
```

> A aplicação lança uma exceção na inicialização se a connection string `WebSalesMVCContext` não existir.

**3. Crie o banco e aplique as migrations**

```powershell
dotnet ef database update
```

**4. Execute a aplicação**

```powershell
dotnet run
```

Abra no navegador o endereço exibido no console (por exemplo, `http://localhost:5145`).

> **Dados de exemplo:** o seed só roda em ambiente **Development**. Se o banco estiver vazio, defina a variável antes de executar:
> ```powershell
> $env:ASPNETCORE_ENVIRONMENT = "Development"
> dotnet run
> ```

### Rotas principais

| Rota | Descrição |
|---|---|
| `/Sellers` | Lista de vendedores (criar, editar, detalhes, excluir) |
| `/Departments` | Lista de departamentos (criar, editar, detalhes, excluir) |
| `/SalesRecords/SimpleSearch` | Vendas filtradas por data mínima e/ou máxima |
| `/SalesRecords/GroupingSearch` | Vendas agrupadas por departamento, filtradas por data mínima e/ou máxima |

## Estrutura de pastas

```
WebSalesMVC/                    (raiz do repositório)
├── WebSalesMVC.sln
├── .gitignore
├── README.md
└── WebSalesMVC/                (projeto ASP.NET Core MVC)
    ├── Controllers/            Recebem requisições e devolvem views
    ├── Data/                   DbContext e SeedingService
    ├── Migrations/             Migrations do EF Core
    ├── Models/                 Entidades de domínio
    │   ├── Enums/              Enumerações (ex.: SaleStatus)
    │   └── ViewModels/         Modelos específicos para as views
    ├── Properties/             Configurações de execução
    ├── Services/               Acesso a dados e regras da aplicação
    │   └── Exceptions/         Exceções de camada de serviço
    ├── Views/                  Razor Views (Departments, Home, SalesRecords, Sellers, Shared)
    └── wwwroot/                Arquivos estáticos (css, js, lib)
```

## Capturas de tela

![Lista de vendedores](images/sellers-list.png)
![Formulário de novo vendedor com validação](docs/images/seller-create-validation.png)
![Lista de departamentos](images/departments-list.png)
![Pesquisa simples de vendas](images/simple-search.png)
![Pesquisa agrupada por departamento](images/grouping-search.png)


## Aprendizados e próximos passos

**O que este projeto me fez praticar**
- Fluxo MVC no ASP.NET Core: roteamento, model binding, validação e Anti-Forgery Token.
- Entity Framework Core com Migrations, relacionamentos e consultas LINQ (incluindo agrupamento).
- Separação de responsabilidades entre controller e service, e tradução de exceções de dados em exceções de serviço.
- Configuração segura de segredos com User Secrets.
- Migração de um projeto com `Startup.cs` para o modelo de `Program.cs` único.

**Próximos passos (o que ainda falta)**
- Extrair **interfaces** para os services (hoje são classes concretas) e registrar por contrato.
- Mover o CRUD de departamentos para o `DepartmentService` (hoje o controller usa o `DbContext` diretamente).
- Adicionar **testes automatizados**: o projeto ainda não tem testes.
- Habilitar `Nullable` (hoje desativado, como no curso) e tratar os possíveis retornos nulos.
- Configurar um pipeline de CI (build) no GitHub Actions.
- Expor as operações como API, separando o backend do front-end.

## Autor

**Christian Torres** — Desenvolvedor C#/.NET

- GitHub: [@christiantlira](https://github.com/christiantlira)
- LinkedIn: [linkedin.com/in/christiantlira](https://linkedin.com/in/christiantlira)
- E-mail: christiantlira@gmail.com
