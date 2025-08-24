# Como executar o projeto

## Via Docker (recomendado)

1. Vá para a pasta **raiz** do projeto.
2. Suba os serviços com:

```bash
docker-compose up -d
```

3. Você verá as instâncias inicializadas no app do Docker:

![Instâncias no Docker](https://github.com/user-attachments/assets/f93fb8f0-0da5-42a8-936e-568c876b02ce)

---

## Manualmente (sem Docker)

* Configure os serviços conforme seu `appsettings.development.json`.
* Inicie os serviços necessários e **start** a aplicação manualmente.

---

# Estrutura do projeto

![Estrutura do Projeto](https://github.com/user-attachments/assets/766c1e37-633e-4ee2-bfec-62a155099939)

## 1) API Layer

Camada de **exposição dos endpoints**.
Contém:

* Controllers
* Injeção de dependências
* **Middleware global** de exceção e de logs
* Configuração de **Swagger** e **versionamento**

## 2) Application Layer

Camada **façade** entre **Domain** e **Infra**, fazendo a intermediação entre as duas.
Contém:

* Validadores de requests
* DTOs
* Use cases
* Handlers

## 3) Domain Layer

**Coração da aplicação**: toda a **regra de negócio**.
Contém:

* Regras de aluguel de moto e validações de persistência
* **Aggregates**, **Value Objects**
* Abstrações, **Notifications**, **Errors**

## 4) Infra Layer

Integrações com ferramentas e persistência de dados.
Contém:

* **EF Core** (conexão e repositórios)
* **Migrations**
* Mapeamentos de domínio
* Banco de dados
* **Abstração do MinIO**
* **Outbox**

---

## Visão das integrações

![Componentes e Integrações](https://github.com/user-attachments/assets/838a3411-c5e7-4fec-ae8c-e6cec9c2fc5e)

---

# Testes

Os testes foram divididos entre **API**, **Application** e **Domain**.

> As demais camadas não foram testadas.

![Estrutura dos Testes](https://github.com/user-attachments/assets/50d79f0b-fce3-43ce-9759-eae4ce37d873)

---

# Diagrama (alto nível)

![Diagrama Geral](https://github.com/user-attachments/assets/63edd8c6-db0c-4388-a041-8f67e0b571e6)

---

# Fluxo de Moto (específico)

![Fluxo de Moto Específico](https://github.com/user-attachments/assets/ef019fde-19be-4342-a1b8-732fd82c2cb5)

---

# Fluxo de Upload de CNH

![Fluxo de Upload de CNH](https://github.com/user-attachments/assets/48d639d4-d77b-42b4-b646-1e2b61df9745)

# Tecnologias, frameworks e bibliotecas

Rabbitmq  
Minio  
EF Core  
Migrations  
Outbox   
Xunit  
Postgresql  
Middleware global de exceção  
Serilog  
Docker  
Rebus  
Swagger  
FluentValidation  
Repository, Result, Unit of work, Notification pattern  

<img width="1100" height="942" alt="image" src="https://github.com/user-attachments/assets/8cf16241-f2e9-4e7e-ac80-2356c9ce7e6b" />


Next Steps

Enriquecer a aplicação com testes de integração  
Adicionar Hybrid cache para performance  
Criar autenticação para nao expor os endpoint  
Aplicar api gateway  
Utilizar function para funcoes simples  
