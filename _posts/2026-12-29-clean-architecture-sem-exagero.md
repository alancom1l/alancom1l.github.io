---
layout: post
title: "Clean Architecture sem exagero: onde a separação em camadas ajuda (e onde vira burocracia)"
date: 2026-12-29
tags: [java, spring-boot, arquitetura, clean-architecture, backend]
---

Clean Architecture virou quase um sinônimo de "código bem feito" em vagas de backend. Mas, na prática, já vi os dois extremos: projeto sem separação nenhuma, onde a regra de negócio mora dentro do controller, e projeto com tanta camada que mudar um campo vira uma peregrinação por seis arquivos.

Minha posição hoje é simples: separação em camadas é uma ferramenta, não um ritual. Ela vale a pena onde protege alguma coisa de verdade.

## Onde a separação ajuda de verdade

**Regra de negócio isolada do framework.** Se a regra central do sistema não depende de anotação do Spring, de entidade JPA nem de DTO de API, ela pode ser testada rápido, sem subir contexto nenhum. E, se um dia a borda mudar — outra API, um consumidor de fila, um job — a regra continua a mesma.

**Trocar a borda sem tocar no centro.** Banco, fila, cliente HTTP: são detalhes que mudam com mais frequência do que a regra. Quando o centro depende de uma interface e a implementação fica na borda, trocar a implementação é um trabalho localizado, não uma cirurgia no sistema inteiro.

**Leitura do código por quem chega depois.** Uma estrutura previsível — entrada, caso de uso, domínio, saída — reduz o tempo de quem precisa entender onde cada coisa mora. Isso conta muito em time, e conta ainda mais quando você volta ao seu próprio código meses depois.

Um exemplo enxuto, sem cerimônia:

```java
// Centro: regra de negócio, sem framework
public class ConfirmarPedido {

    private final PedidoRepository pedidos;
    private final NotificadorDePedido notificador;

    public ConfirmarPedido(PedidoRepository pedidos,
                           NotificadorDePedido notificador) {
        this.pedidos = pedidos;
        this.notificador = notificador;
    }

    public void executar(Long pedidoId) {
        Pedido pedido = pedidos.buscarPorId(pedidoId)
                .orElseThrow(() -> new PedidoNaoEncontrado(pedidoId));

        pedido.confirmar(); // a regra mora no domínio

        pedidos.salvar(pedido);
        notificador.pedidoConfirmado(pedido);
    }
}
```

```java
// Borda: o Spring monta as peças e expõe a API
@RestController
@RequestMapping("/pedidos")
public class PedidoController {

    private final ConfirmarPedido confirmarPedido;

    public PedidoController(ConfirmarPedido confirmarPedido) {
        this.confirmarPedido = confirmarPedido;
    }

    @PostMapping("/{id}/confirmacao")
    public ResponseEntity<Void> confirmar(@PathVariable Long id) {
        confirmarPedido.executar(id);
        return ResponseEntity.noContent().build();
    }
}
```

Um detalhe de montagem: `ConfirmarPedido` não leva anotação do Spring; quem o registra como bean é uma classe de configuração na borda, recebendo as implementações de `PedidoRepository` e `NotificadorDePedido`. É essa fiação que mantém o centro sem conhecer o framework.

Repare no que **não** tem aí: nenhum mapper entre cinco representações do mesmo pedido, nenhuma interface criada só para ter interface. As interfaces que existem (`PedidoRepository`, `NotificadorDePedido`) protegem fronteiras reais: persistência e notificação.

## Onde vira burocracia

**Camada que só repassa.** Se uma classe recebe um objeto, chama outra classe com o mesmo objeto e devolve o resultado, sem decidir nada, ela não é arquitetura — é pedágio. Cada camada precisa justificar a existência com uma decisão, uma tradução ou uma proteção.

**DTO para tudo, sempre.** Separar o contrato da API da entidade de persistência costuma valer a pena. Criar DTO de entrada, DTO de caso de uso, entidade de domínio e entidade de banco para um CRUD simples, não. O custo aparece em toda mudança: um campo novo exige tocar em quatro lugares e em três conversores.

**Abstração antes da necessidade.** Interface para uma única implementação que nunca vai variar, factory para objeto que só nasce de um jeito, genericidade para um segundo caso que talvez nunca exista. Abstrair cedo demais congela a decisão errada; é mais barato extrair a abstração quando o segundo caso real aparece e mostra o que de fato varia.

**Pureza como objetivo.** Se para manter o domínio "puro" você precisa de malabarismo com transação, lazy loading ou validação, a pureza virou o problema. Arquitetura serve ao sistema, não o contrário.

## Meu critério prático

Antes de criar uma camada, uma interface ou um DTO novo, eu me faço três perguntas:

1. **O que isso protege?** Se a resposta for "a regra de negócio de uma mudança na borda", provavelmente vale. Se for "o padrão do projeto", talvez não.
2. **Qual mudança fica mais barata com isso?** Arquitetura boa barateia a mudança provável, não a mudança imaginária.
3. **Quanto custa no dia a dia?** Toda camada cobra pedágio em leitura, navegação e alteração. O benefício precisa ser maior que o pedágio.

Em projeto pequeno ou CRUD direto, um controller fino, um service com a regra e um repository costumam bastar — e isso não é "código sujo", é proporcionalidade. Conforme a regra de negócio cresce e as bordas se multiplicam, a separação passa a se pagar.

Arquitetura, para mim, é decisão de custo: onde investir separação para a mudança futura sair barata, sem pagar pedágio em toda alteração de hoje.

E você: no seu projeto, onde a separação em camadas mais ajuda — e onde ela só atrapalha?
