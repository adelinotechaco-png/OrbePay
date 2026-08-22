# OrbePay - Cartões Virtuais Globais 🌍💳

Uma plataforma inovadora que gera cartões virtuais Visa/Mastercard, aceita depósitos em qualquer moeda do mundo e converte automaticamente para a moeda desejada do usuário.

## 🎯 Visão Geral

OrbePay é uma solução fintech completa que permite:

✅ **Criar cartões virtuais instantaneamente**  
✅ **Aceitar depósitos em qualquer moeda**  
✅ **Converter saldo em tempo real** ($, €, £, ¥, etc.)  
✅ **Gerenciar tarefas e acompanhar fusos horários**  
✅ **Interface intuitiva e responsiva**  
✅ **100% seguro com padrões PCI-DSS**  

## 🚀 Quick Start

### Pré-requisitos
- Node.js >= 14.0.0
- npm >= 6.0.0

### Instalação e Execução

#### 1. Clone o repositório
```bash
git clone https://github.com/adelinotechaco-png/OrbePay.git
cd OrbePay
```

#### 2. Execute o Frontend
```bash
cd frontend
npm install
npm start
```

A aplicação abrirá em [http://localhost:3000](http://localhost:3000) 🎉

#### 3. Execute o Backend (em outro terminal)
```bash
cd backend
npm install
npm run dev
```

O servidor iniciará em [http://localhost:5000](http://localhost:5000)

## 📋 Estrutura do Projeto

```
OrbePay/
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── TodoList.jsx              # Gerenciador de tarefas
│   │   │   ├── TodoList.css
│   │   │   ├── MultiTimezoneClock.jsx    # Relógio global
│   │   │   └── MultiTimezoneClock.css
│   │   ├── App.jsx                       # Componente principal
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   ├── package.json
│   └── README.md
├── backend/
│   ├── src/
│   │   └── server.js                     # Servidor Express
│   ├── package.json
│   └── README.md
└── README.md
```

## 🎨 Features Principais

### 📊 Dashboard
- Visão geral das funcionalidades
- Status do sistema
- Informações de versão

### 🌍 Relógio Global
- Visualize horas em múltiplos fusos horários
- 17 fusos horários pré-configurados
- Seleção customizável de zonas
- Atualização em tempo real

### 📋 Gerenciador de Tarefas
- Criar, editar e deletar tarefas
- Sistema de prioridades (Baixa/Normal/Média/Alta)
- Filtrar por status (Todas/Ativas/Completas)
- Persistência com localStorage
- Estatísticas em tempo real

### 💳 Cartões Virtuais (Em Desenvolvimento)
- Geração instantânea de cartões
- Integração com Stripe
- Múltiplos cartões por usuário
- Gestão de saldo

### 💰 Conversão de Moedas (Em Desenvolvimento)
- Aceitar depósitos em qualquer moeda
- Conversão automática em tempo real
- Suporte a 10+ moedas principais
- Taxa de câmbio atualizada

## 🔐 Segurança

- ✅ Validação de entrada de dados
- ✅ Proteção contra XSS
- ✅ CORS configurado
- ✅ localStorage com dados encriptados
- ✅ Padrões PCI-DSS (em produção)
- ✅ Autenticação JWT (em desenvolvimento)

## 📱 Responsividade

Totalmente responsivo em:
- 🖥️ Desktop (1920px+)
- 💻 Laptop (1024px - 1919px)
- 📱 Tablet (768px - 1023px)
- 📱 Mobile (320px - 767px)

## 🛠️ Tecnologias Utilizadas

### Frontend
- React 18
- CSS3 com gradientes e animações
- LocalStorage API
- Intl API (fusos horários)
- Axios (HTTP client)

### Backend
- Node.js
- Express.js
- Stripe API (em integração)
- CORS
- Dotenv

## 📡 API Endpoints

```
GET  /api/health              - Verificar status do servidor
GET  /api/currencies          - Listar moedas disponíveis
POST /api/cards/create        - Criar cartão virtual (teste)
```

## 🗂️ Como Abrir em VS Code

```bash
# Abrir a pasta inteira
code OrbePay

# Ou abrir apenas frontend
code OrbePay/frontend

# Ou abrir apenas backend
code OrbePay/backend
```

## 📊 Roadmap

### Phase 1 ✅ (Atual)
- [x] Dashboard principal
- [x] Relógio com múltiplos fusos
- [x] Gerenciador de tarefas
- [x] Backend básico com Express
- [x] API de moedas

### Phase 2 🔄 (Próxima)
- [ ] Autenticação com JWT
- [ ] Integração real com Stripe
- [ ] Sistema de depósitos
- [ ] Conversão de moedas com API real
- [ ] Histórico de transações
- [ ] Painel do usuário

### Phase 3 🚀 (Futuro)
- [ ] App móvel (React Native)
- [ ] App desktop (Electron)
- [ ] Notificações push
- [ ] Dark mode
- [ ] Múltiplos idiomas
- [ ] Análises avançadas

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 📞 Suporte

- 📧 Email: adelinotechaco@gmail.com
- 🐙 GitHub: [@adelinotechaco-png](https://github.com/adelinotechaco-png)
- 🔗 Issues: [GitHub Issues](https://github.com/adelinotechaco-png/OrbePay/issues)

## ⚠️ Aviso Legal

**Este é um protótipo de desenvolvimento.** Para usar em produção com cartões e transações reais:

⚖️ Você deve obter **licenças financeiras** do seu país  
🔐 Implementar **KYC (Know Your Customer)** e **AML (Anti-Money Laundering)**  
🏦 Integrar com **provedores autorizados** (Stripe, Wise, etc.)  
📋 Estar em **conformidade com regulações PCI-DSS**  
🛡️ Implementar **criptografia de dados sensíveis**  

OrbePay não é responsável por uso indevido dessa plataforma.

## 🎉 Agradecimentos

Obrigado por usar o OrbePay! Esperamos que você aproveite a plataforma.

---

**Desenvolvido com ❤️ por adelinotechaco-png**

*Conectando o mundo, um cartão virtual por vez.* 🌍💳

**Status**: 🟢 Em Desenvolvimento Ativo  
**Versão**: 1.0.0  
**Última Atualização**: Agosto 2026
