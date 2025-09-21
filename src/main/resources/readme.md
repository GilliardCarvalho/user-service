# Email Service (Spring Boot)

Serviço de envio de e-mail via SMTP (Gmail/Outlook) com status gravado no banco.

## Rodando
1. Copie `src/main/resources/application-example.properties` para `application.properties`.
2. Preencha `spring.mail.username` e `spring.mail.password` (senha de app).
3. `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).

## Endpoints
POST `/users`  (exemplo do seu outro serviço)
