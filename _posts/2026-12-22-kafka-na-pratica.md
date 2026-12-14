---
layout: post
title: "Kafka na prática: quando mensageria ganha da chamada síncrona"
date: 2026-12-22
tags: [kafka, java, spring-boot, microsservicos]
---

Nem toda integração precisa ser uma chamada síncrona.

Quando um sistema precisa avisar vários outros que algo aconteceu — e nenhum deles precisa responder na hora —, mensageria costuma fazer mais sentido do que uma cadeia de chamadas REST.

## O problema da cadeia síncrona

Imagine um fluxo em que o sistema A chama B, que chama C, que chama D, tudo dentro da mesma requisição. Se D está lento ou fora do ar, a requisição inteira sofre — mesmo que D só precisasse, por exemplo, registrar uma notificação que poderia esperar alguns segundos.

Com eventos, quem produz não fica refém de quem consome. Se um consumidor cai, a mensagem espera no tópico. Se um novo sistema precisa ouvir o mesmo evento depois, ele entra sem mudar quem produz.

## Como fica com Spring Boot

Produzir um evento é simples:

```java
@Service
public class PedidoService {

    private final KafkaTemplate<String, PedidoCriadoEvent> kafkaTemplate;

    public PedidoService(KafkaTemplate<String, PedidoCriadoEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void criarPedido(Pedido pedido) {
        // ... persiste o pedido ...
        var evento = new PedidoCriadoEvent(
                UUID.randomUUID(), pedido.getId(), Instant.now());
        kafkaTemplate.send("pedido-criado", pedido.getId().toString(), evento);
    }
}
```

E consumir também:

```java
@Component
public class NotificacaoConsumer {

    @KafkaListener(topics = "pedido-criado", groupId = "notificacoes")
    public void consumir(PedidoCriadoEvent evento) {
        // envia a notificação referente ao pedido
    }
}
```

A simplicidade do código esconde as decisões importantes, que estão no comportamento, não na sintaxe.

## O preço: idempotência, ordem e reprocessamento

Mensageria não é de graça. Você troca a simplicidade de um request/response por outras preocupações:

- **Idempotência.** A mesma mensagem pode ser entregue mais de uma vez — por exemplo, se o consumidor processa e cai antes de confirmar o offset. O consumidor precisa tolerar repetição: uma estratégia comum é guardar o UUID do evento já processado, com uma constraint UNIQUE no banco como última linha de defesa. A checagem prévia sozinha sempre tem janela de corrida; a constraint, não.
- **Ordem.** O Kafka garante ordem dentro de uma partição, não no tópico inteiro. Se a ordem importa para uma mesma entidade, use a chave da entidade (como o id do pedido acima) para que os eventos dela caiam na mesma partição.
- **Reprocessamento.** Poder reler o tópico é uma vantagem enorme para corrigir um bug e reprocessar — mas exige que o consumidor seja idempotente, senão o remédio vira duplicidade.
- **Observabilidade.** O que ficou parado no tópico? Qual o lag de cada grupo de consumidores? Sem monitorar isso, o problema só aparece quando alguém reclama que "não chegou".

## Consistência eventual é uma decisão, não um defeito

Quem consome um evento enxerga o mundo com um pequeno atraso. Em muitos fluxos isso é perfeitamente aceitável — e mensurável: vale medir a defasagem real do seu fluxo em vez de estimar, porque ela costuma estar onde você não espera (um polling, um intervalo de relay, um batch).

O erro é adotar mensageria sem aceitar essa troca, e depois tentar forçar consistência imediata por cima dela.

## Minha regra prática

Se preciso da resposta agora para continuar o fluxo, chamada síncrona. Se preciso apenas garantir que algo será processado, evento.

E você: no seu projeto, o que pesa mais na hora de escolher entre REST e mensageria?
