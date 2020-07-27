# Logstore Solution

Depois de analisado os requisitos concluímos que o melhor cenário é usar princípios de responsabilidades única, onde dividimos em três contextos conforme segue abaixo.

> Person
### 
Esse contexto será responsável pela criação de APIs de cadastros.
Aqui você irá encontrará os seguintes endpoints:
* Listar todos os clientes - [HttpGet("query")]
* Localizar clientes por e-mail - [HttpGet("query/email/{email}")]
* Inserir ou atualizar cliente - [HttpPost("save")]
* Excluir cliente - [HttpDelete("delete/{customerId}")]
> Menu
### 
Esse contexto será responsável pela criação de APIs que dão sustentabilidade ao produto.
Aqui você irá encontrará os seguintes endpoints:
* Listar todos os sabores - [HttpGet("query")]
* Inserir ou atualizar um sabor [HttpPost("save")]
* Excluir sabor [HttpDelete("delete/{flavorId}")]

> Sales
###
Esse contexto será responsável pela criação de APIs que compõem a venda e seu histórico.
Aqui você irá encontrará os seguintes endpoints:
* Criar um pedido sem que o cliente esteja cadastrado - [HttpPost("new/no/customer")]
* Criar um pedido com cliente cadastrado [HttpPost("new/yes/customer")]
* Histórico do Pedido [HttpGet("query/email")] e [HttpGet("query/orderid")]

Todas essas API se encontram na Solution do projeto na camada 01-Presentation.
 
> Tecnologias Utilizadas
* SQL Server,
* Dapper,
* Swaager,
* Versionamento de API,
* Injeção de Dependência,
* Cors configurado para as aplicações clientes exemplo Angular, Ionic...
* Fluent Validation,
* Auto Mapper,
* Repositório de dados,
* Teste unitário,
* Custom Response

> Criar o banco de dados
###
Na pasta sql do projeto contem o script para criar o banco de dados da aplicação.

> Configurar o banco de dados nas APIs.
###
Será necessário alterar a connection string de cada API para que você possa executar a aplicação. Uma alternativa seria baixar a imagem do SQL Server via Docker com as mesmas configurações que seguem no mesmo.

>Testes
###
Na solution existem casos de testes onde alguns são obrigatórios para que aplicação funcione corretamente, independente disso segue a ordem de execução conforme segue abaixo.

* Para criar todos os sabores - Obrigatório
05 – Test – Logstore.Test – Context – Menu – FlavorTest.cs

* Para criar um cliente  - Obrigatório
05 – Test – Logstore.Test – Context – Person – CustomerTest.cs

* Para criar pedidos com ou sem cliente cadastrado
05 – Test – Logstore.Test – Context – Sale – OrderTest.cs
###
Outra alternativa seria criar pelo o próprio Swagger de cada contexto.











