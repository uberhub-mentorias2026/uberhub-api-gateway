# uberhub-api-gateway

Porta 8080

# 🚀 UberHub API Gateway

Gateway centralizador de requisições do ecossistema **UberHub**, desenvolvido com **Spring Cloud Gateway (WebFlux)**. Atua como ponto único de entrada para o front-end e integrações externas, gerenciando políticas globais de CORS e roteando cada chamada para o microsserviço correspondente.

---

## 🌐 URL Base (Produção / Nuvem)

Todas as requisições do sistema devem utilizar o endereço público do Gateway hospedado no Render:

```text
[https://uberhub-api-gateway.onrender.com](https://uberhub-api-gateway.onrender.com)
