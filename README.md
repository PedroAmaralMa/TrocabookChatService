# Trocabook ChatService

Microsservico de mensageria e comunicacao em tempo real da plataforma **Trocabook**, desenvolvido no Centro Paula Souza - **Fatec Diadema** como parte de um projeto de economia circular voltado a troca e venda de livros usados. A iniciativa esta alinhada ao **ODS 12 - Consumo e Producao Responsaveis**.

O `TrocabookChatService` viabiliza negociacoes instantaneas e sincronizadas entre usuarios das plataformas Web e Mobile Android. O servico combina WebSockets/STOMP para entrega em tempo real, RabbitMQ para processamento orientado a eventos, MongoDB para persistencia do historico e Firebase Cloud Messaging (FCM) para push de novas mensagens no Android.

## Ecossistema

- **Aplicacao Web:** https://github.com/Viniacamp/Trocabook-web
- **Aplicativo Mobile Android:** https://github.com/Viniacamp/Trocabook-mobile
- **Documentacao Tecnica:** https://github.com/PedroAmaralMa/trocabook-docs

## Funcionalidades

- Envio e recebimento de mensagens em tempo real pela aplicacao Web e pelo aplicativo Android.
- Sincronizacao de mensagens por conversa e anuncio.
- Persistencia do historico no MongoDB, incluindo backup antes de alteracoes e exclusoes.
- Consulta de mensagens por ID, conversas recentes e historico entre usuarios.
- Edicao e exclusao propagadas em tempo real para os participantes.
- Verificacao de presenca da conversa aberta por meio do registro de sessoes WebSocket.
- Registro de token FCM, e-mail e ultima atualizacao para notificacoes.
- Envio de notificacao push por Firebase quando o destinatario nao esta acompanhando o chat aberto.
- Fallback por e-mail quando o dispositivo nao possui token FCM.
- Hospedagem principal no Microsoft Azure, com Render como alternativa de contingencia, conforme a arquitetura documentada.

## Demonstracao

### Conversa em Tempo Real (Visao Web)





https://github.com/user-attachments/assets/941faddc-1306-4d65-a4b5-1f01a55709df



### Conversa em Tempo Real (Visao Mobile Android)





https://github.com/user-attachments/assets/75a29743-262f-4528-91bc-641a2fa556e5



### Notificacao Push no Mobile

<img width="329" height="121" alt="Captura de tela 2026-12-04 165253" src="https://github.com/user-attachments/assets/b58c8b3b-6bab-471e-a6bb-1b7a8f1efa5a" />


## Arquitetura

```text
Web / Android
      |
      | REST ou STOMP/SockJS
      v
TrocabookChatService
      |
      +--> RabbitMQ Topic Exchange
      |      +--> fila de persistencia
      |      +--> fila de entrega WebSocket
      |      +--> fila de notificacoes
      |      +--> fila de sincronizacao silenciosa
      |
      +--> MongoDB
      |      historico de mensagens e status de notificacao
      |
      +--> Firebase Cloud Messaging
             push Android e sincronizacao silenciosa
```

O cliente envia mensagens por `/app/chat.enviarMensagem` no WebSocket STOMP ou pelo endpoint REST `POST /api/chat/mensagens`. O microsservico publica o payload no exchange `chat.exchange`; a fila de persistencia grava a mensagem no MongoDB e encaminha o resultado para entrega; a fila de entrega publica o evento no topico da conversa; e a fila de notificacoes verifica se o destinatario esta inscrito no canal WebSocket antes de enviar push/e-mail.

Os topicos sao associados a anuncio e aos dois UIDs da conversa, ordenados lexicograficamente para manter o mesmo canal independentemente do lado que envia:

```text
/topic/conversa.<uidAnuncio>.<uidUsuarioMenor>.<uidUsuarioMaior>
```

O suporte a SockJS esta habilitado no endpoint `/ws-chat`. Os destinos da aplicacao usam `/app`, os destinos publicos usam `/topic` e `/queue`, e o prefixo de destino de usuario e `/user`.

### Stack real

| Categoria | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot 3.5.6 |
| APIs REST | Spring Web |
| Tempo real | Spring WebSocket, STOMP e SockJS |
| Mensageria | Spring AMQP e RabbitMQ |
| Persistencia | Spring Data MongoDB |
| Notificacoes | Firebase Admin SDK 9.2.0 / FCM |
| E-mail | Spring Mail / SMTP Gmail |
| Configuracao | dotenv-java |
| Serializacao | Jackson com suporte a Java Time |
| Testes | JUnit 5 e Mockito |
| Empacotamento | Maven Wrapper |
| Container | Docker com imagem Eclipse Temurin 21 |
| Hospedagem documentada | Microsoft Azure App Service com fallback no Render |

### Configuracoes RabbitMQ

- Exchange duravel: `chat.exchange`
- Filas: `chat.queue.storage`, `chat.queue.delivery`, `chat.queue.notifications` e `chat.queue.silent.sync`
- Routing keys de mensagem: `chat.message.#`
- Routing keys de entrega: `chat.delivery.#`

## Estrutura do Projeto

```text
TrocabookChatService/
├── src/
│   ├── main/
│   │   ├── java/com/trocabook/api/chat/Chat/
│   │   │   ├── Config/       # Configuracoes de WebSocket, RabbitMQ e Firebase
│   │   │   ├── Controller/   # Endpoints REST e entrada STOMP
│   │   │   ├── Listener/     # Consumidores das filas RabbitMQ
│   │   │   ├── Model/        # Entidades MongoDB e DTOs
│   │   │   ├── Repository/   # Repositorios Spring Data MongoDB
│   │   │   ├── Response/     # Resposta padronizada da API
│   │   │   ├── Service/      # Regras de negocio, FCM, e-mail e notificacoes
│   │   │   └── ChatApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── credentials/ # Credencial administrativa do Firebase
│   └── test/java/.../Chat/
│       ├── Controller/       # Testes dos controladores REST e WebSocket
│       ├── Listener/        # Testes dos listeners RabbitMQ
│       └── Service/          # Testes de chat e canais de notificacao
├── Dockerfile
├── pom.xml
└── mvnw / mvnw.cmd
```

## Execucao Local

Configure as variaveis no ambiente ou em um arquivo `.env`:

```dotenv
MONGO_URI=mongodb://localhost:27017
SPRING_RABBITMQ_ADDRESSES=amqp://guest:guest@localhost:5672
PORT=8282
FIREBASE_CREDENTIALS_PATH=classpath:credentials/trocabook-firebase.json
SPRING_MAIL_USERNAME=seu-email@gmail.com
SPRING_MAIL_PASSWORD=sua-senha-ou-senha-de-app
```

No Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Com Maven instalado:

```bash
mvn spring-boot:run
```

O servico usa a porta `8282` por padrao. Em ambientes de nuvem, a propriedade `PORT` pode substituir essa configuracao.

## Endpoints Principais

| Metodo | Endpoint | Responsabilidade |
|---|---|---|
| `POST` | `/api/chat/mensagens` | Despacha uma mensagem para o RabbitMQ |
| `GET` | `/api/chat/mensagens/{id}` | Busca uma mensagem pelo ID |
| `GET` | `/api/chat/mensagens` | Lista conversas recentes ou o historico entre usuarios |
| `PUT` | `/api/chat/mensagens/{id}` | Atualiza o conteudo de uma mensagem |
| `DELETE` | `/api/chat/mensagens/{id}` | Remove uma mensagem e mantem backup |
| `POST` | `/api/chat/notificacoes/status-usuario` | Atualiza token FCM, e-mail e status de notificacao |
| STOMP | `/ws-chat` | Estabelece a conexao WebSocket/SockJS |
| STOMP | `/app/chat.enviarMensagem` | Recebe mensagens enviadas pelo cliente |

## Testes Automatizados

O projeto utiliza JUnit 5, Spring Boot Test e Mockito. A cobertura existente esta distribuida nas seguintes classes reais:

- **`ChatApplicationTests`**: carregamento completo do contexto Spring.
- **`ChatServiceTest`**: persistencia, busca por ID, listagem, agrupamento/deduplicacao de conversas, alteracao, exclusao e backups no MongoDB.
- **`ChatControllerTest`**: respostas REST, despacho ao RabbitMQ, busca/listagem, atualizacao, exclusao e propagacao de eventos via WebSocket.
- **`ChatWebSocketControllerTest`**: roteamento de mensagens STOMP e tratamento de falhas ao publicar no RabbitMQ.
- **`ChatQueueListenerTest`**: persistencia, entrega WebSocket, notificacoes, sincronizacao silenciosa e normalizacao de payloads JSON/AMQP.
- **`UsuarioNotificacaoControllerTest`**: validacao do UID e registro do status de notificacao.
- **`NotificacaoServiceTest`**: chat aberto, registro existente/inexistente, FCM, e-mail e fallback de entrega.
- **`FcmPushServiceTest`**: token ausente/invalido, mascaramento e tratamento dos principais erros do Firebase.
- **`EmailServiceTest`**: composicao, assunto padrao e envio de notificacoes por SMTP.

Execute toda a suite no Windows:

```powershell
.\mvnw.cmd test
```

Ou no ambiente com Maven:

```bash
mvn test
```

> **Os testes end-to-end (E2E)** que exercitam o fluxo completo da interface do chat sao mantidos e executados no repositorio principal da aplicacao Web: https://github.com/Viniacamp/Trocabook-web. Eles nao fazem parte da suite deste microsservico.
