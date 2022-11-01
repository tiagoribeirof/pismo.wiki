## O que é o projeto:
Projeto que lida com rotinas de transações.(Criação de conta, Consulta de conta e Criação de transação). Desenvolvido com Java, SpringBoot com uso de Postgres e Redis.
## Regras de negócio aplicadas:
### Sobre a conta:
- Cada portador de cartão de crédito possui uma conta com seus dados. 
- Uma conta deve ser associada á um numero de documento e os dois devem ser únicos.
### Sobre a Transação:
- Cada transação possui um tipo (Compra á vista, compra parcelada, saque e pagamento).
- Para pagamento deve-se salvar o valor da transação de forma positiva, para as demais transações o valor salvo deverá ser negativo.
- Uma transação pertence a uma conta e a um tipo de operação.

## Modelo de dados:

Para banco de dados foi utilizado o Postgres.

### Tabela Accounts:
- account_id: Integer: Pk
- document_number: varchar(20), Not Null
### Tabela Operation_Type:
- operation_type_id: Integer. Not Null
- description: varchar(255), Not Null
### Tabela Transactions:
- transaction_id: Integer: Pk
- account_id: Integer, FK, Not Null
- operation_id: Integer, FK, Not null
- amount: numeric(19,2), Not Null
- event_date: timestamp, Not null

## Operações:
- Criação de contra: POST:/accounts
- Buscar conta por id: GET:/accountd/{account_id}
- Salvar transação: POST:/transactions 

Obs: checar no swagguer da aplicação para maiores informações a respeito do contrato e retornos.

## Considerações sobre frameworks e plugins utilizados no projeto:
### Actuator:
Utilizado para health check da aplicação.
### Swagguer:
Documentação de Api com contratos de entrada e saída e seus possíveis retornos.
### Jaccoco:
Plugin que gera relatório de cobertura de código da aplicação, utilizado para manter um rastreio sobre a cobertura testes.
### Devtools:
Framework para facilitar o desenvolvimento da aplicação, uma das suas vantagens é o live-reload quando alteramos o código, evitando a necessidade de restart do servidor.
### Spring-data-redis:
Utilizado para cache de dados na operação de busca de conta por id no banco de dados, evitando assim acesso desnecessário ao banco.
### WebFlux:
Framework para programação reativa, assíncrona e não bloqueante do Spring.
### Lombok:
Framework que facilita a criação de classes POJOS.
### Junit:
Utilizado para testes unitários.
### Model Mapper:
Framework utilizado para facilitar a conversão entre objetos.

## Considerações arquiteturais:
- Projeto foi dividido seguindo a arquitetura MVC, com pacote controller para os controles, service para interfaces e classes que contém as regras de negócio e repository para camada do banco de dados.
- Toda operação retorna 200 por padrão porém sempre é retornado um objeto do tipo **ResponseDTO** contendo dois campos. 
- **Status** para retornar o status equivalente a operação. ex: 200, 201 para sucesso ou 404 se não encontrar recurso, 400 para bad request, etc.
- **Value**: retorna o objeto se a operação esperar um objeto de retorno.
- A classe **RestResponseEntityExceptionHandler** trata dos retornos quando o usuário tenta salvar uma conta com documento duplicado (409 - Conflict) e quando usuário tenta salvar valores nulos em campos obrigatórios (400 - Bad request).




















