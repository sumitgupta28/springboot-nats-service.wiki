<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/a0eb2f2a-05cb-4266-9f1c-07b937e88e18" />

NATS is an open source messaging system. It is a very simple, scalable messaging server for cloud native applications with its own pros and cons.


## NATS Architecture Component Diagram
<img width="778" height="603" alt="image" src="https://github.com/user-attachments/assets/78d50394-84fc-4708-b2a0-e611c8f62de2" />

### Core Messaging Concepts
* [Subject](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Subject&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIDxAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): A string that identifies a message, similar to a topic or channel. Messages are sent to and received from subjects. 
* [Publisher](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Publisher&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIEhAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): An application that sends a message to a specific subject. 
* [Subscriber](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Subscriber&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIERAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): An application that registers interest in one or more subjects to receive messages published to them. 
* [Message](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Message&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIFxAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): The unit of data exchanged between publishers and subscribers, containing a subject, data payload, and optional reply-to subject and headers. 
* [Publish-Subscribe (Pub/Sub)](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Publish-Subscribe+%28Pub%2FSub%29&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIIhAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): A one-to-many communication pattern where a publisher sends a message, and all subscribers on that subject receive a copy. 
* [Request-Reply](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Request-Reply&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIFRAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): A synchronous pattern where a client sends a request to a subject and waits for a specific reply from another service, often including a "reply-to" subject. 
* **Wildcards (* and >)**: Special characters used in subjects to create patterns. * matches a single token, and > matches zero or more tokens, allowing subscribers to receive messages from multiple related subjects. 


### JetStream (Persistence & Streaming)
* [JetStream](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=JetStream&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIQBAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): An optional, built-in persistence layer for NATS that adds features like stream-based messaging, at-least-once and exactly-once delivery, and historical data replay. 
* [Stream](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Stream&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIQRAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): A durable, append-only log of messages managed by JetStream. 
* [Consumer](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Consumer&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQIQhAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): An endpoint on a stream that receives messages, with various policies for starting at specific message sequence numbers or times. 
* [Key/Value Store (KV)](https://www.google.com/search?safe=active&rlz=1C5GCEM_enUS1081IN1081&cs=1&sca_esv=dd1bb8bd48a3d6f2&q=Key%2FValue+Store+%28KV%29&sa=X&ved=2ahUKEwi3z97Wh9KPAxX14ckDHVorAXIQxccNegQISBAB&mstk=AUtExfBGa8bVDZKi9Hf7rzmF2plFkAW5xPCa-YQ3R-qSa5QEtjp04WvjNgfcz7vNofABGLE6A2NqeP-ziolGfatrKOXMQJdNLUcnTW-x3MhXKC8pe-Yd8MJ4pdIKM82C0TR8Sukczpar-n4Xh14AjSs4Xn3gDXY6xydo4R3r8L08Ui3WVbgmqGQYYWQDLQ4C1SksIs9xicXQY62vqBJ2DFneBn1lnQ&csui=3): A built-in feature for storing and retrieving key-value data, often used for configuration or metadata.


## Pros:
 * An extremely high throughput messaging system for Microservices!
 * It is really lightweight that it is less than 7 MB in size.
 * Highly scalable and performant!.
 * It has built-in load-balancing, service-discovery etc.
 * Supports pub / sub / streaming (separate NATS-Streaming server).
 * It is part of Cloud Native Computing Foundation – CNCF (a foundation which supports & builds the ecosystems for cloud native open source software ex: Kubernetes).
## Cons:
* It has very minimal (but important) functionalities.


### Subject-Based Messaging
NATS is a system for publishing and listening for messages on named communication channels we call Subjects. Fundamentally, NATS is an interest-based messaging system, where the listener has to subscribe to a subset of subjects.

### Matching a single token
The first wildcard is * which will match a single token. For example, if an application wanted to listen for eastern time zones, they could subscribe to time.*.east, which would match time.us.east and time.eu.east. Note that * can not match a substring within a token time.New*.east.

<img width="565" height="131" alt="image" src="https://github.com/user-attachments/assets/3b0a4bae-ede6-490c-864c-166d039b0791" />


### Matching multiple tokens
The second wildcard is > which will match one or more tokens, and can only appear at the end of the subject. For example, time.us.> will match time.us.east and time.us.east.atlanta, while time.us.* would only match time.us.east since it can't match more than one token.

<img width="675" height="203" alt="image" src="https://github.com/user-attachments/assets/26938d5a-4a35-41a5-86a9-3392087fe1c8" />



## Spring Boot Implementation 

### Gradle dependencies 

```
implementation("io.nats:nats-spring-boot-starter:0.6.2+3.5")
```

### Connection Configuration 
```java

@Configuration
@Slf4j
public class NatsConfig {

    @Value("${nats.url:nats://localhost:4222}")
    private String natsUrl;

    @Bean
    public Connection natsConnection() throws IOException, InterruptedException {
        Options options = new Options.Builder()
                .server(natsUrl)
                .connectionListener((connection, event) -> log.info("Connection Event: " + event))
                .errorListener(new NatsExceptionListener())
                .build();
        return Nats.connect(options);
    }
}
```

### Basic Publisher 

below sendMessage() will publish the given message to **test.subject**

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class NatPublisher {
    private final Connection natsConnection;

    public void sendMessage(String message) {
        Headers headers = new Headers();
        headers.add(HEADER_REQUEST_TIME, DateTimeUtils.gmtNow().toString());
        natsConnection.publish("test.subject", headers, message.getBytes(StandardCharsets.UTF_8));
    }
}
```

### Subscriber 

below Subscriber , listen the messages posted on subject which is **test.subject**

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class NatSubjectSubscriber {

    private final Connection natsConnection;

    @PostConstruct
    public void setupNatsDispatcher() {
        Dispatcher dispatcher = natsConnection.createDispatcher(this::handleNatsMessage);
        dispatcher.subscribe("test.subject"); // Subscribe to a NATS subject

    }

    private void handleNatsMessage(Message message) {
        String data = new String(message.getData(), StandardCharsets.UTF_8);
        log.debug("{} Received NATS message on subject {} > {} with headers {} '", DateTimeUtils.gmtNow().toString(), message.getSubject(), data, message.getHeaders().get(HEADER_REQUEST_TIME));
    }
}

```


### Request-Reply Publisher 

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class NatPublisher {

    private final Connection natsConnection;
    public String sendMessageRequestReply(String subject, String message) {
        Headers headers = new Headers();
        headers.add(HEADER_REQUEST_TIME, DateTimeUtils.gmtNow().toString());
        headers.add(HEADER_REQUEST_ID, UUID.randomUUID().toString());

        CompletableFuture<Message> completableFuture = natsConnection.request(subject, headers, message.getBytes(StandardCharsets.UTF_8));

        return completableFuture.thenApply(Message::getData)
                .thenApply(String::new).join();
    }

}
```

### RequestReply Subscriber


```java
@Service
@RequiredArgsConstructor
@Slf4j
public class NatRequestReplySubscriber {

    private final Connection natsConnection;

    @PostConstruct
    public void setupNatsDispatcher() {
        Dispatcher dispatcher = natsConnection.createDispatcher(this::handleNatsMessage);
        dispatcher.subscribe(SUBJECT_REQUEST_REPLY); // Subscribe to a NATS subject
    }

    private void handleNatsMessage(Message message) {
        final String messageRequestId = message.getHeaders().get(HEADER_REQUEST_ID).stream().findFirst().get();
        String data = new String(message.getData(), StandardCharsets.UTF_8);
        log.debug("{} Received NATS message on subject {} > {} with headers {} '", DateTimeUtils.gmtNow().toString(), message.getSubject(), data, message.getHeaders().get(HEADER_REQUEST_TIME));
        message.getHeaders().put(HEADER_RESPONSE_TIME, DateTimeUtils.gmtNow().toString());
        message.getHeaders().put(HEADER_RESPONSE_ID, messageRequestId);

        natsConnection.publish(message.getReplyTo(), message.getHeaders(), ("[Response] -> " + data.toLowerCase()).getBytes());
    }
}

```


Here by using below code reply can be send to requested messages 

```java
natsConnection.publish(message.getReplyTo(), message.getHeaders(), ("[Response] -> " + data.toLowerCase()).getBytes());
```

where in publisher , below code and use to receive the response by RequestReply Subscriber

```java
        CompletableFuture<Message> completableFuture = natsConnection.request(subject, headers, message.getBytes(StandardCharsets.UTF_8));

        return completableFuture.thenApply(Message::getData)
                .thenApply(String::new).join();
````



NATS systems can be enhanced with [JetStream](https://docs.nats.io/nats-concepts/jetstream), which adds persistence capabilities. While Core NATS provides best-effort, at-most-once message delivery, JetStream introduces at-least-once and exactly-once semantics.


Git Repo - https://github.com/sumitgupta28/springboot-nats-service