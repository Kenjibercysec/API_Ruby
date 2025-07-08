
# 🚀 API Foda - Rails API Boilerplate

<div align="center">
  <img src="https://img.shields.io/badge/Ruby-3.4.4-red.svg" alt="Ruby">
  <img src="https://img.shields.io/badge/Rails-8.0.2-red.svg" alt="Rails">
  <img src="https://img.shields.io/badge/PostgreSQL-16-blue.svg" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-7.2-orange.svg" alt="Redis">
</div>

## 📌 Índice
- [✨ Features](#-features)
- [🛠️ Stack](#%EF%B8%8F-stack)
- [🚀 Começando](#-começando)
- [🔧 Configuração](#-configuração)
- [🐳 Docker](#-docker)
- [🧪 Testes](#-testes)
- [📊 Monitoramento](#-monitoramento)
- [🤝 Contribuição](#-contribuição)

## ✨ Features
- **🔐 Autenticação** JWT com Devise
- **⚡ Jobs Assíncronos** via Sidekiq + Redis
- **📡 API RESTful** com JSON:API
- **🛡️ Segurança** reforçada
- **📦 Serialização** com Blueprinter
- **🌐 CORS** configurado
- **📈 Escalável** com Docker

## 🛠️ Stack
| Componente       | Tecnologia          |
|------------------|---------------------|
| Backend          | Ruby on Rails 8     |
| Banco de Dados   | PostgreSQL 16       |
| Cache/Fila       | Redis + Sidekiq     |
| Autenticação     | Devise + JWT        |
| Serialização     | Blueprinter         |
| Testes           | RSpec               |

## 🚀 Começando
git clone https://github.com/seu-usuario/api-foda.git
cd api-foda
bundle install
rails db:create db:migrate
cp .env.example .env

## 🔧 Configuração

Edite `.env` com suas credenciais

Inicie os serviços:

- Terminal 1 - Servidor
```rails server```

- Terminal 2 - Redis
```redis-server```

- Terminal 3 - Sidekiq
```bundle exec sidekiq```


## 🐳 Docker
```docker-compose up --build```

## Acesse

- ```API: http://localhost:3000``` 
- ```Sidekiq: http://localhost:3000/sidekiq```

## Testes

```bundle exec rspec```

## Monitoramento
```
Painel Sidekiq: /sidekiq

Health Check: /api/v1/health
```

## Contribuição

    Faça fork do projeto

    Crie sua branch (git checkout -b feature/foo)

    Commit suas mudanças (git commit -am 'Add foo')

    Push para a branch (git push origin feature/foo)

    Abra um Pull Request
    
    


