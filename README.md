# Sistema de Gerenciamento de Pedidos
 
## Descrição
 
Sistema desenvolvido em Java utilizando o padrão MVC para gerenciamento de pedidos, clientes e notas fiscais.
 
## Tecnologias Utilizadas
 
- Java
- NetBeans
- MySQL
- JDBC
- JUnit
- GitHub
 
## Padrões de Projeto
 
- MVC
- DAO
- Factory
- Command
- Decorator
 
## Funcionalidades
 
### Cliente
 
- Inserir Cliente
- Atualizar Cliente
- Buscar Cliente
- Excluir Cliente
- Listar Clientes
 
### Pedido
 
- Inserir Pedido
- Atualizar Pedido
- Buscar Pedido
- Excluir Pedido
- Listar Pedidos
 
### Nota Fiscal
 
- Inserir Nota Fiscal
- Atualizar Nota Fiscal
- Buscar Nota Fiscal
- Excluir Nota Fiscal
- Listar Notas Fiscais
 
## Relacionamentos
 
### 1:N
 
Um Cliente pode possuir vários Pedidos.
 
### 1:1
 
Um Pedido possui uma única Nota Fiscal.
 
## Estrutura do Projeto
 
src/
 
├── model
 
├── dao
 
├── controller
 
├── command
 
├── decorator
 
├── factory
 
├── main
 
└── test
 
## Banco de Dados
 
Nome do banco:
 
```sql
sistema_pedidos
```
 
## Testes
 
Foram implementados testes automatizados utilizando JUnit.
 
## Autor
 
Vanessa Gomes
