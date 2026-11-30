# Baozi Store

API REST da Baozi Store, uma loja de pão chinês. O sistema cadastra clientes, produtos e pedidos.

Aluno: Acir Mandello Junior  
RU: 5226721

Disciplina: Desenvolvimento Web Back-End

## Tecnologias

- Java 17
- Spring Boot 3.2
- Spring Data JPA
- Banco H2
- JSON

A organização segue a aula 6: pacotes `model`, `repository` e `controller`.

## Como executar

Importe a pasta no Eclipse como projeto Maven e rode a classe `BaozistoreApplication`.

A API fica em `http://localhost:8080`.

O console do H2 fica em `http://localhost:8080/h2-console`.

| Campo | Valor |
|---|---|
| JDBC URL | `jdbc:h2:file:./data/baozistore` |
| Usuário | `sa` |
| Senha | `senha123` |

## Entidades

**Cliente:** `id` (Long), `nome` (String), `clienteDesde` (LocalDate)

**Produto:** `id` (Long), `nome` (String), `preco` (BigDecimal), `estoque` (Boolean)

**Pedido:** `id` (Long), `clienteId` (Long), `produtoId` (Long), `quantidade` (Integer)

O `id` é gerado pelo banco. No pedido, `clienteId` e `produtoId` indicam quem comprou e qual produto foi vendido.

## Endpoints

O mesmo conjunto existe para `/clientes`, `/produtos` e `/pedidos`.

| Método | Endereço | Função |
|---|---|---|
| POST | `/clientes` | Cadastrar |
| GET | `/clientes` | Listar todos |
| GET | `/clientes/{id}` | Consultar por id |
| PUT | `/clientes/{id}` | Atualizar |
| DELETE | `/clientes/{id}` | Apagar |

Troque `/clientes` por `/produtos` ou `/pedidos` para as outras entidades.

### Exemplos

```http
POST http://localhost:8080/clientes
Content-Type: application/json

{
  "nome": "Acir Mandello Junior5226721",
  "clienteDesde": "2026-11-30"
}
```

```http
POST http://localhost:8080/produtos
Content-Type: application/json

{
  "nome": "Baozi de carne",
  "preco": 12.50,
  "estoque": true
}
```

```http
POST http://localhost:8080/pedidos
Content-Type: application/json

{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 3
}
```
