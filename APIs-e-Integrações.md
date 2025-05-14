# APIs e Integrações

## Dependências
O aplicativo está integrado a **API do Banco Central**, onde vai ser buscada as informações cotação atual da moeda requisitada.

## Endpoints
Os endpoints que o front end deverá buscar são:

### Payment
* `GET` | `/payment/`: Busca por todos os pagamentos.
* `GET` | `/payment/{id}`: Busca pelo pagamento específico.
* `POST` | `/payment/`: Cria um novo pagamento.
* `PUT` | `/payment/{id}`: Atualiza o pagamento especificado.

**Obs.:** Não será possível apagar pagamentos, visto que isso poderá dar problemas. Caso um pagamento for cancelado, apenas alterar o seu status.

### Login  (TODO)
* `/login/`
  
### Register (TODO)
* `/register/`

### User (TODO)
* `GET` | `/user/{id}/config/{1}`: Busca a configuração do usuário. 
* `PUT` | `/user/{id}/config/{1}`: Cria a configuração inicial caso ela não existir, porém se existir, apenas atualiza.

**Obs.:** Cada usuário sempre terá apenas uma configuração.

### Car
* `GET` | `/car/`: Busca todos os carros.
* `GET` | `/car/{id}`: Busca todos os carros.
* `POST` | `/car/`: Cria um novo carro.
* `PUT` | `/car/{id}`: Atualiza o carro especificado.
* `DELETE` | `/car/{id}`: Remove o carro especificado.
