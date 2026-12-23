# Emerson Lourenzi

**Engenheiro de Software Sênior · Java Backend**

![Java](https://img.shields.io/badge/Java-102844?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-123858?style=flat-square) ![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-11476B?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-075B83?style=flat-square)

Desenvolvo serviços em Java e Spring há mais de sete anos. Trabalhei com pagamentos e integrações bancárias no ATF Bank, consórcios no Sicredi pela SoftDesign e crédito estruturado na SRM Asset. Na Panvel, ajudei a integrar o carrinho de compras do aplicativo, do site e das lojas físicas.

Gosto de investigar como os sistemas se comportam quando várias operações acontecem ao mesmo tempo. Um exemplo está no projeto abaixo.

## Mini Autorizador

**Se duas compras de R$ 10 chegam ao mesmo tempo e o cartão tem R$ 10 de saldo, como garantir que só uma seja aprovada?**

Na [API de autorização de transações](https://github.com/emersonlourenzi/mini-autorizador), a verificação do saldo e o débito acontecem na mesma operação no banco de dados. Assim, mesmo que as compras cheguem a instâncias diferentes da aplicação, a segunda só consegue debitar se ainda houver saldo suficiente.

Documentei como validei esse comportamento com quatro instâncias da aplicação e 420 requisições em 120 rodadas. O objetivo foi verificar a consistência do saldo sob concorrência.

[Decisões técnicas e execução local](https://github.com/emersonlourenzi/mini-autorizador/blob/master/IMPLEMENTACAO.md) · [Código do débito condicional](https://github.com/emersonlourenzi/mini-autorizador/blob/master/src/main/java/br/com/miniautorizador/repository/cartao/JpaCartaoRepository.java) · [Integração contínua](https://github.com/emersonlourenzi/mini-autorizador/actions)

## Outros projetos

| Projeto | O que explorar | Tecnologias |
| --- | --- | --- |
| [Votação em cooperativas](https://github.com/emersonlourenzi/vote) | API de votação e integração com mensageria | Java, Kafka, MongoDB, Docker Compose |
| [RabbitMQ](https://github.com/emersonlourenzi/rabbitmq) | Publicação e consumo de mensagens em filas | Java, Spring Boot, RabbitMQ |
| [Armazenamento de arquivos](https://github.com/emersonlourenzi/challengedropbox) | Cadastro de usuários, envio e consulta de arquivos | Java, MongoDB, FTP |

## Ferramentas de trabalho

- **Back-end** · Java, Spring Boot, Spring MVC, WebFlux e APIs REST
- **Mensageria e dados** · Apache Kafka, RabbitMQ, PostgreSQL, MongoDB, Oracle e SQL Server
- **Infraestrutura e entrega** · AWS, Docker, Kubernetes, Jenkins e GitLab CI/CD
- **Qualidade** · JUnit, testes automatizados e revisão de código

---

Porto Alegre, RS · [LinkedIn](https://www.linkedin.com/in/emerson-lourenzi/) · [GitLab](https://gitlab.com/emersonlourenzi)
