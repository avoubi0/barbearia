# ✂️ BarberBook PWA — Barbearia Scheduling App

Mobile-First Progressive Web App para agendamento de barbearia.  
**Python (Flask) + SQLite + HTML5/CSS3/JS**

---

## 📁 Estrutura

```
barbearia-pwa/
├── app.py                  ← Flask backend (API + serve static)
├── requirements.txt
├── barbearia.db            ← criado automaticamente na 1ª execução
└── static/
    ├── index.html          ← Frontend PWA (Mobile-First)
    ├── manifest.json       ← PWA manifest
    └── sw.js               ← Service Worker (offline support)
```

---

## 🚀 Como Rodar

### 1. Instalar dependências
```bash
pip install -r requirements.txt
```

### 2. Iniciar o servidor
```bash
python app.py
```

### 3. Abrir no celular
```
http://<seu-ip-local>:5000
```
> Dica: use `ipconfig` (Windows) ou `ifconfig` (Mac/Linux) para pegar seu IP.

Para testar no celular na mesma rede Wi-Fi:
```bash
python app.py --host=0.0.0.0
```
No `app.run`, mude para: `app.run(debug=True, host='0.0.0.0', port=5000)`

---

## 📱 Instalar como App (PWA)

**Android (Chrome):**  
Menu ⋮ → "Adicionar à tela inicial"

**iOS (Safari):**  
Compartilhar → "Adicionar à Tela de Início"

---

## 🔧 Configurações Importantes

### WhatsApp
Em `static/index.html`, localize e altere o número:
```js
const telefone = '5511999999999'; // ← número da barbearia (DDD + número, sem espaços)
```

### Horário de Funcionamento
Em `app.py`, função `horarios_disponiveis()`:
```python
abertura   = datetime.strptime(f"{data} 09:00", ...)  # ← hora de abertura
fechamento = datetime.strptime(f"{data} 19:00", ...)  # ← hora de fechamento
```

### Produção (HTTPS obrigatório para PWA)
```bash
pip install gunicorn
gunicorn app:app -b 0.0.0.0:5000
```
Configure um reverse proxy (Nginx) + certificado SSL (Let's Encrypt).

---

## 🌐 Endpoints da API

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/barbeiros` | Lista barbeiros ativos |
| GET | `/api/servicos` | Lista serviços e preços |
| GET | `/api/horarios-disponiveis?barbeiro_id=&servico_id=&data=` | Slots livres |
| GET | `/api/agendamentos?tel=` | Agendamentos futuros por telefone |
| POST | `/api/agendamentos` | Criar agendamento |
| DELETE | `/api/agendamentos/:id?tel=` | Cancelar agendamento |

### POST /api/agendamentos — Body
```json
{
  "cliente_nome": "João Silva",
  "cliente_tel":  "11999999999",
  "barbeiro_id":  1,
  "servico_id":   2,
  "data":         "2025-06-15",
  "hora":         "10:00"
}
```

---

## 🎨 Personalização

- **Cores**: edite as CSS variables em `static/index.html` (`:root { --gold: ... }`)
- **Logo / Nome**: busque por `BarberBook` e `Studio & Barbearia` no HTML
- **Seed de barbeiros/serviços**: edite o `init_db()` em `app.py`

---

## ✅ Funcionalidades

- [x] Design Mobile-First, Dark Mode, touch-friendly (botões ≥ 44px)
- [x] Fluxo de agendamento em 4 passos
- [x] Verificação de conflitos de horário no backend
- [x] Busca de agendamentos por telefone
- [x] Cancelamento de agendamentos
- [x] Botão "Chamar no WhatsApp" com dados do agendamento
- [x] PWA: manifest.json + Service Worker (offline-ready)
- [x] API JSON para atualização dinâmica de slots
- [x] Modo offline / demo quando servidor não disponível
- [x] Animações e micro-interações
