# User Management API

API REST com autenticação JWT para gerenciamento de usuários.

## Tecnologias

- Java 17
- Spring Boot 4.0.2
- Spring Security + JWT
- Spring Data JPA
- H2 Database
- Maven

## Funcionalidades

- Registro e autenticação de usuários
- CRUD completo de usuários
- Autenticação stateless com JWT
- Controle de acesso por roles
- Criptografia de senhas (BCrypt)

## Arquitetura

```
controller/   → Endpoints REST
service/      → Regras de negócio
repository/   → Acesso a dados
entity/       → Modelos
dto/          → Transfer objects
security/     → Configuração JWT e Spring Security
```

## Como executar

```bash
# Clone e entre no diretório
git clone https://github.com/annakkarolyne/usermanagement.git
cd usermanagement

# Execute
mvn spring-boot:run
```

Aplicação disponível em `http://localhost:8080`

## Endpoints principais

### Registro
```http
POST /api/auth/register
{
  "username": "usuario",
  "email": "email@exemplo.com",
  "password": "senha123"
}
```

### Login
```http
POST /api/auth/login
{
  "username": "usuario",
  "password": "senha123"
}
```

Retorna token JWT para usar nas próximas requisições.

### Usuários (autenticado)
```http
GET    /api/users        # Listar
GET    /api/users/{id}   # Buscar
PUT    /api/users/{id}   # Atualizar
DELETE /api/users/{id}   # Deletar
```

Header necessário: `Authorization: Bearer {token}`

## Banco de dados

H2 Console: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (vazio)

## Notas técnicas

- Tokens JWT com validade de 24h
- Dependência circular resolvida com `@Lazy`
- Senhas nunca expostas nas respostas
- Validação de dados em todos os endpoints

