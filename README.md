# Sistema de Controle de Pedidos — Padrões de Projeto

API REST para controle de pedidos de e-commerce, desenvolvida como projeto acadêmico na FEF (UNIFEF) com foco na aplicação prática dos padrões de projeto **State** e **Strategy**.

## Funcionalidades

- Criar, consultar, atualizar e excluir pedidos (`/pedidos`)
- Gerenciar o ciclo de vida do pedido com transições de estado:
  - `POST /pedidos/{id}/pagar`
  - `POST /pedidos/{id}/enviar`
  - `POST /pedidos/{id}/cancelar`
- Calcular o frete conforme a modalidade de envio (terrestre: 5% do valor do pedido; aéreo: 10%)
- Persistência em banco de dados com Spring Data JPA
- Validação dos dados de entrada e tratamento padronizado de erros

## Padrões de projeto utilizados

### State
O ciclo de vida do pedido (aguardando pagamento → pago → enviado, ou cancelado) é gerenciado pelo padrão **State**: cada estado (`AguardandoPagamentoState`, `PagoState`, `EnviadoState`, `CanceladoState`) define quais ações são válidas naquele momento, evitando condicionais espalhadas pelo código.

### Strategy
O cálculo de frete usa o padrão **Strategy**: a interface `FreteStrategy` é implementada por `FreteTerrestre` e `FreteAereo`, e a escolha é feita pela `FreteStrategyFactory` a partir do enum `TipoFrete`. Novas modalidades podem ser adicionadas sem alterar a lógica do pedido.

## Tecnologias

- Java 17
- Spring Boot 3.4.5 (Web, Data JPA, Validation)
- PostgreSQL (perfil dev) e H2 (perfil test)
- Maven

## Como executar

Pré-requisito: JDK 17.

```bash
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080` e pode ser testada com ferramentas como o Postman.

## Estrutura do projeto

```
src/main/java/com/trabalho/
├── config/        # Configurações dos perfis dev/test
├── domains/       # Entidade Pedido, DTOs, enums, State e Strategy
├── repositories/  # Spring Data JPA
├── resources/     # Controller REST e tratamento de exceções
└── services/      # Regras de negócio
```

## Autores

- Igor Gabriel
- Mateus Tomaz Siqueira — [@Siikera](https://github.com/Siikera)
- Victor Chicas
