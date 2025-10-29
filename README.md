# Django Channels WebSocket Chat (POC)

A simple Proof-of-Concept real-time chat demo using **Django Channels** and **WebSockets**.  
Users can join chat rooms dynamically and exchange messages without any database.

---

## 🚀 Features

✅ Real-time bi-directional communication  
✅ Multiple clients can join the same room  
✅ Dynamic chat rooms (URL based)  
✅ Extensible for authentication and persistence

---

## 📌 Technology Stack

| Component | Purpose |
|----------|---------|
| Django | Web framework |
| Channels | WebSockets support |
| Redis | Channel layer / PubSub |
| Daphne | ASGI server to run Channels |

---

## 📂 Project Structure

```daphne -p 8000 chatproject.asgi:application
```
