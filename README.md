# Microservices Architecture Demo

This project demonstrates a microservices architecture using Spring Boot, Spring Cloud Gateway, and Consul Service Discovery. It consists of two functional microservices (Car and Client) accessed via a central API Gateway.

## 🚀 Technologies Used
*   **Java 17+**
*   **Spring Boot 3.x**
*   **Spring Cloud Gateway**
*   **HashiCorp Consul** (Service Registry & Discovery)
*   **Maven**

## ✨ Features

### Service Discovery (Consul)
All microservices register themselves with the Consul Discovery Service.
<img width="571" height="279" alt="Consul Interface" src="https://github.com/user-attachments/assets/c26e408c-5745-47f8-a140-f29f8e835f88" />

### API Gateway Access
The Gateway serves as the single entry point, routing requests to the appropriate services.

**Accessing Car Service via Gateway:**
`http://localhost:8888/SERVICE-CAR/api/car`
<img width="571" height="279" alt="Gateway Car Service" src="https://github.com/user-attachments/assets/fe34bae1-6f4c-40b1-94bf-c889f3fb75bd" />

**Accessing Client Service via Gateway:**
`http://localhost:8888/SERVICE-CLIENT/api/client`
<img width="571" height="279" alt="Gateway Client Service" src="https://github.com/user-attachments/assets/2848d023-516c-496a-b4c3-771717d7989f" />

### Direct Service Access
Services can also be accessed directly if needed (bypass gateway).

**Car Service (Direct):**
`http://localhost:8082/api/car/{id}`
<img width="571" height="279" alt="Car Service Direct" src="https://github.com/user-attachments/assets/e406b7c3-8915-4f28-8f8d-6bbd8353bd10" />

**Client Service (Direct):**
`http://localhost:8081/api/client/{id}`
<img width="571" height="279" alt="Client Service Direct" src="https://github.com/user-attachments/assets/4982a8cb-ca88-43d2-8930-de7ea8913418" />

## 🛠️ How to Run
1.  Start the **Consul** service/container.
2.  Start the **Gateway** application.
3.  Start the **Car** and **Client** services.
4.  Access the services via the Gateway URL: `http://localhost:8888/...`.
