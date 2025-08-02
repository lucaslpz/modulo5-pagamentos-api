
# 💳 API de Pagamentos - Módulo 5

Projeto desenvolvido durante o **Módulo 5** do curso, com foco em:

- Pagamentos Pix com QR Code
- Notificações em tempo real com WebSocket.IO
- Estruturação de uma API REST usando Flask
- Integração com banco de dados
- Renderização dinâmica com Jinja2
- Testes unitários

---

## 🚀 Tecnologias Usadas

- Python 3
- Flask
- Flask-SocketIO
- SQLAlchemy
- SQLite
- HTML + Jinja2
- WebSocket.IO
- pytest

---

## 📦 Funcionalidades Implementadas

- Introdução e apresentação do projeto
- Notificações em tempo real com Websockets e Long Polling
- Criação da aplicação Flask
- Conexão com banco de dados e modelagem da tabela de pagamentos
- Rota para criação de pagamentos
- Geração de pagamento Pix com QR Code
- Armazenamento de QR Code e exibição de imagem
- Página de pagamento com dados dinâmicos
- Implementação do WebSocket para escutar confirmação de pagamento
- Confirmação de pagamento e notificação automática ao cliente
- Página 404 customizada e gerenciamento de desconexão
- Testes unitários da classe Pix
- Finalização da API de pagamentos

---

## 🧪 Como Rodar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/lucasfelipe/modulo_5-api-pagamentos.git
   ```

2. **Crie um ambiente virtual:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # ou venv\Scripts\activate no Windows
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Inicie o servidor Flask:**
   ```bash
   flask run
   ```

5. **(Opcional) Rode os testes:**
   ```bash
   pytest
   ```

---

## 📬 Exemplo de Requisição - Criar Pagamento

```http
POST /payments/pix
```

Body (JSON):
```json
{
  "value": 333
}
```

Resposta:
```json
{
  "message": "The payment has been created",
  "payment": {
    "bank_payment_id": "...",
    "expiration_date": "...",
    "id": 10,
    "paid": false,
    "qr_code": "...",
    "value": 333.0
  }
}
```

![Create Payment - POST](assets/create-payment-postman.png)

---

## 💳 Página de Pagamento

Essa é a interface que o cliente vê após a criação do pagamento.  
Contém o QR Code, valor da compra, tempo de expiração e número do pedido.

![Página de Pagamento com QR Code](assets/pagina-pagamento.png)

---

## ✅ Página de Pagamento Confirmado

Exemplo da tela após a confirmação do pagamento via Pix.

![Página Confirmada](assets/pagina-confirmada.png)

---

## ✅ Confirmação de Pagamento

```http
POST /payments/pix/confirmation
```

Body (JSON):
```json
{
  "bank_payment_id": "uuid",
  "value": 333
}
```

Resposta:
```json
{
  "message": "The payment has been confirmed"
}
```

![Confirmação via Postman](assets/confirmacao-postman.png)

---

## 🧠 Autor

Desenvolvido por **Lucas Pinheiro**  
Entrega final do módulo_5 — 02/08/2025 🚀
