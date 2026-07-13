# 🔍 Análise de Incongruências: Frontend ↔ Backend

## Resumo Executivo
Foram identificadas **9 incongruências críticas** entre o código frontend (`index.html`) e o backend Flask (`app.py` + `kiwify_webhook.py`).

---

## 🚨 1. ENDPOINTS DE AUTENTICAÇÃO INCOMPATÍVEIS

### Frontend espera:
```javascript
// Linhas 2704, 2741 do index.html
POST /api/auth/register  → body: {name, email, password, disciplina, escola, cidade}
POST /api/auth/login     → body: {email, password}
GET  /api/auth/verificar → query: ?token=XXX
```

### Backend implementa:
```python
# kiwify_webhook.py - SEM registro por senha!
POST /api/auth/solicitar-link → body: {email}
GET  /api/auth/verificar      → query: ?token=XXX
```

### ❌ Problema:
- O frontend tem telas de **login/senha e cadastro com senha** (linhas 2674-2756)
- O backend usa **apenas link mágico por e-mail** (sem senha)
- Os endpoints `/api/auth/register` e `/api/auth/login` **NÃO EXISTEM** no backend

### ✅ Solução:
**Opção A (Recomendada):** Remover do frontend as telas de login/senha e usar apenas o fluxo de link mágico (já implementado nas linhas 3026-3081).

**Opção B:** Implementar no backend os endpoints `/api/auth/register` e `/api/auth/login` com autenticação por senha.

---

## 🚨 2. VARIÁVEL `window.LOGO_URL` NÃO DEFINIDA

### Frontend (linha 2017):
```javascript
var logoResp = await fetch(window.LOGO_URL);
```

### Problema:
- `window.LOGO_URL` **nunca é inicializada** em nenhum lugar do código
- Vai gerar erro ou tentar buscar em `undefined`

### ✅ Solução:
Adicionar no `<head>` ou antes do uso:
```html
<script>
  // URL do logo institucional para exportação em DOCX
  window.LOGO_URL = 'https://planosc.apsjtech.com.br/logo.png';
</script>
```

---

## 🚨 3. DUAS FUNÇÕES DE URL DO BACKEND (INCONSISTÊNCIA)

### Frontend tem:
```javascript
// Linha 2261
function getMpBackendUrl(){
  try{return localStorage.getItem('bncc_backend_url')||'';}catch(e){return '';}
}

// Linha 2634
function getApiBase(){
  try{return (localStorage.getItem('bncc_backend_url')||'').replace(/\/+$/,'');}catch(e){return '';}
}
```

### Problema:
- `getMpBackendUrl()` não remove barra final
- `getApiBase()` remove barra final (mais seguro)
- Códigos diferentes para a mesma função causam inconsistência

### ✅ Solução:
Remover `getMpBackendUrl()` e substituir todas as chamadas por `getApiBase()`.

**Locais para substituir:**
- Linha 1551, 2164, 2223, 2282, 2453, 2559, 2576, 2593

---

## 🚨 4. ENDPOINTS MERCADO PAGO INEXISTENTES

### Frontend chama (linhas 2308, 2375):
```javascript
POST /api/mp/criar-preferencia
GET  /api/mp/verificar/:ref
```

### Backend:
- ❌ **Nenhum endpoint do Mercado Pago implementado**
- Backend só integra com **Kiwify**

### ✅ Solução:
**Opção A (Recomendada):** Remover toda a integração com Mercado Pago do frontend.

**Opção B:** Implementar endpoints no backend Flask (requer conta MP, credentials, etc).

---

## 🚨 5. ENDPOINT `/api/status` FALTANDO NO BACKEND

### Frontend chama (linha 2580):
```javascript
GET /api/status
```

### Backend tem:
```python
GET /         → {"status": "ok", "servico": "PlanoSC backend"}
GET /health   → {"status": "healthy"}
```

### ✅ Solução:
Adicionar em `app.py`:
```python
@app.route("/api/status")
def api_status():
    return jsonify({"status": "ok", "servico": "PlanoSC backend", "versao": "1.0.0"}), 200
```

---

## 🚨 6. ERRO DE DIGITAÇÃO NO `.env` - `SMTP_POR`

### Seu `.env`:
```env
SMTP_POR=465  # ❌ ERRADO
```

### Backend espera:
```python
SMTP_PORT = int(os.environ.get("SMTP_PORT", "465"))
```

### ✅ Correção:
```env
SMTP_PORT=465  # ✅ CORRETO
```

---

## 🚨 7. TIMEOUT APENAS EM `/api/status`

### Frontend (linha 2580):
```javascript
fetch(base+'/api/status', {signal: AbortSignal.timeout(5000)})
```

### Problema:
- Apenas `/api/status` tem timeout (5s)
- Outras requisições podem travar a UI indefinidamente

### ✅ Solução:
Adicionar timeout na função `apiFetch()`:
```javascript
async function apiFetch(path, opts){
  var base=getApiBase();
  if(!base) throw new Error('Backend não configurado.');
  
  var controller = new AbortController();
  var timeoutId = setTimeout(function(){ controller.abort(); }, 15000);
  
  var cfg = opts || {};
  cfg.signal = controller.signal;
  cfg.headers = cfg.headers || {};
  if(SESSION_TOKEN) cfg.headers['Authorization']='Bearer '+SESSION_TOKEN;
  
  try {
    var resp = await fetch(base+path, cfg);
    clearTimeout(timeoutId);
    var data = await resp.json().catch(function(){return {};});
    if(!resp.ok) throw new Error(data.error||('Erro '+resp.status));
    return data;
  } catch(e) {
    clearTimeout(timeoutId);
    if(e.name === 'AbortError') {
      throw new Error('Tempo de resposta excedido.');
    }
    throw e;
  }
}
```

---

## 🚨 8. SALDO NÃO ATUALIZA APÓS CONSUMO

### Fluxo atual:
1. Frontend chama `POST /api/kiwify/consumir`
2. Backend desconta crédito e retorna novo saldo
3. **Frontend não atualiza a UI com o novo saldo**

### ✅ Solução:
Após consumir crédito, recarregar saldo:
```javascript
// Após sucesso em /api/kiwify/consumir
await carregarSaldo();
```

---

## 🚨 9. TRATAMENTO DE ERRO 429 (RATE LIMITING)

### Backend retorna:
```python
return jsonify({"erro": "limite de uso por hora atingido"}), 429
```

### Frontend:
- Não trata especificamente erro 429
- Usuário vê mensagem genérica de erro

### ✅ Solução:
Adicionar em `apiFetch()`:
```javascript
if(resp.status === 429) {
  throw new Error('Muitas requisições. Aguarde alguns instantes.');
}
```

---

## 📋 CHECKLIST DE PRIORIDADES

| # | Problema | Prioridade | Impacto |
|---|----------|-----------|---------|
| 1 | Autenticação incompatível | 🔴 Crítica | Login não funciona |
| 2 | `window.LOGO_URL` undefined | 🔴 Crítica | Erro em produção |
| 3 | Endpoints MP inexistentes | 🔴 Crítica | Pagamentos falham |
| 4 | `/api/status` faltando | 🟡 Média | Monitoramento parcial |
| 5 | Duas funções de URL | 🟡 Média | Bugs sutis |
| 6 | `SMTP_POR` errado | 🟡 Média | E-mails não enviam |
| 7 | Timeout ausente | 🟢 Baixa | UX ruim |
| 8 | Saldo não atualiza | 🟢 Baixa | Dados desatualizados |
| 9 | Erro 429 não tratado | 🟢 Baixa | UX ruim |

---

## 📁 ARQUIVOS GERADOS

- **`.env.example`** - Configuração correta para Render
- **`ANALISE_INCONGRUENCIAS.md`** - Este documento

---

## 🎯 PRÓXIMOS PASSOS RECOMENDADOS

1. **Corrigir `.env`** → `SMTP_PORT=465`
2. **Definir `window.LOGO_URL`** no frontend
3. **Unificar funções de URL** → remover `getMpBackendUrl()`
4. **Decidir sobre autenticação** → remover login/senha OU implementar no backend
5. **Decidir sobre Mercado Pago** → remover OU implementar endpoints
6. **Adicionar `/api/status`** no backend
7. **Adicionar timeout** em `apiFetch()`
8. **Tratar erro 429** no frontend
<script>
  window.LOGO_URL = "https://seusite.com/logo.png"; // ou URL relativa
</script>
```

---

## 🚨 3. ENDPOINT `/api/status` ESPERADO PELO FRONTEND

### Frontend (linha 2580):
```javascript
var r = await fetch(base+'/api/status', {...});
```

### Backend:
- **NÃO IMPLEMENTA** `/api/status`
- Implementa apenas `/` e `/health`

### ✅ Solução:
Adicionar no backend:
```python
@app.route("/api/status", methods=["GET"])
def api_status():
    return jsonify({"status": "ok"}), 200
```

---

## 🚨 4. ENDPOINTS DO MERCADO PAGO NÃO EXISTEM NO BACKEND

### Frontend espera (linhas 2308, 2375):
```javascript
POST /api/mp/criar-preferencia
GET  /api/mp/verificar/:ref
```

### Backend:
- **Nenhum endpoint do Mercado Pago está implementado**
- O backend só integra com **Kiwify**, não com Mercado Pago

### ❌ Problema Crítico:
- Todo o fluxo de pagamento via Mercado Pago (linhas 2260-2450) **não vai funcionar**
- O usuário não conseguirá comprar créditos via MP

### ✅ Solução:
**Opção A:** Implementar os endpoints do Mercado Pago no backend Flask

**Opção B (Recomendada se já usa Kiwify):** Remover do frontend todo o código relacionado ao Mercado Pago e usar apenas Kiwify

---

## 🚨 5. FORMATO DA RESPOSTA DO `/api/kiwify/saldo`

### Backend retorna (linha 240 do kiwify_webhook.py):
```json
{
  "email": "usuario@email.com",
  "saldo": 10,
  "planos_gratis_usados": 2,
  "limite_gratuito": 3
}
```

### Frontend espera (linha 2440-2441):
```javascript
var r = await fetch(base+'/api/kiwify/saldo', {
  headers: {'Authorization': 'Bearer '+SESSION_TOKEN}
});
// Mas não há tratamento dos dados retornados!
```

### Problema:
- O frontend faz a chamada mas **não processa a resposta** para atualizar a UI
- Deveria atualizar exibição de saldo e planos grátis usados

### ✅ Solução:
Adicionar após o fetch:
```javascript
var data = await r.json();
atualizarExibicaoSaldo(data.saldo, data.planos_gratis_usados, data.limite_gratuito);
```

---

## 🚨 6. INCONSISTÊNCIA NAS FUNÇÕES DE URL DO BACKEND

### Frontend tem DUAS funções diferentes:
```javascript
// Linha 2261-2263
function getMpBackendUrl() {
  try { return localStorage.getItem('bncc_backend_url') || ''; }
  catch(e) { return ''; }
}

// Linha 2634-2636
function getApiBase() {
  try { return (localStorage.getItem('bncc_backend_url') || '').replace(/\/+$/, ''); }
  catch(e) { return ''; }
}
```

### Problema:
- `getMpBackendUrl()` **não remove** barras finais
- `getApiBase()` **remove** barras finais
- Isso pode gerar URLs duplicadas como: `https://backend.com//api/...`

### ✅ Solução:
Unificar em uma única função:
```javascript
function getApiBase() {
  try {
    return (localStorage.getItem('bncc_backend_url') || '').replace(/\/+$/, '');
  } catch(e) {
    return '';
  }
}
// Substituir TODAS as chamadas de getMpBackendUrl() por getApiBase()
```

---

## 🚨 7. TIMEOUT APENAS EM `/api/status`

### Frontend (linha 2580):
```javascript
fetch(base+'/api/status', {signal: AbortSignal.timeout(5000), ...})
```

### Problema:
- Apenas `/api/status` tem timeout de 5s
- Todas as outras requisições (`/api/groq/gerar`, `/api/kiwify/consumir`, etc.) **não têm timeout**
- Pode travar a UI se o backend demorar

### ✅ Solução:
Adicionar timeout em TODAS as requisições:
```javascript
fetch(url, {
  signal: AbortSignal.timeout(10000), // 10s para IA, 5s para outras
  ...
})
```

---

## 🚨 8. TRATAMENTO DE ERRO 429 (RATE LIMITING)

### Backend implementa (linhas 330-332, 385-387):
```python
if not _rate_limit_ok("groq:" + email):
    return jsonify({"erro": "limite de uso por hora atingido..."}), 429
```

### Frontend:
- **Não há tratamento específico** para erro 429
- Vai mostrar mensagem genérica de erro

### ✅ Solução:
Adicionar no frontend:
```javascript
if (resp.status === 429) {
  alert('⚠️ Você atingiu o limite de uso por hora. Aguarde alguns minutos.');
  return;
}
```

---

## 🚨 9. VARIÁVEIS DE AMBIENTE DO `.env` vs CÓDIGO

### render.yaml declara:
```yaml
- key: RESEND_API_KEY
  sync: false
- key: RESEND_FROM
  value: "PlanoSC <onboarding@resend.dev>"
```

### Backend usa SMTP próprio:
```python
SMTP_HOST = os.environ.get("SMTP_HOST", "")
SMTP_PORT = int(os.environ.get("SMTP_PORT", "465"))
SMTP_USER = os.environ.get("SMTP_USER", "")
SMTP_PASS = os.environ.get("SMTP_PASS", "")
```

### ❌ Problema:
- O `.env` menciona **Resend** (serviço de e-mail transacional)
- O backend está configurado para **SMTP próprio**
- São abordagens incompatíveis

### ✅ Solução:
**Opção A (Usar Resend):** Reescrever `_enviar_email()` para usar a API do Resend em vez de SMTP

**Opção B (Usar SMTP):** Remover `RESEND_API_KEY` e `RESEND_FROM` do render.yaml e adicionar:
```yaml
- key: SMTP_HOST
  sync: false
- key: SMTP_PORT
  sync: false
- key: SMTP_USER
  sync: false
- key: SMTP_PASS
  sync: false
- key: SMTP_FROM_NAME
  value: "PlanoSC"
- key: SMTP_FROM_EMAIL
  sync: false
```

---

## 📋 CHECKLIST DE CORREÇÕES PRIORITÁRIAS

| # | Problema | Prioridade | Esforço |
|---|----------|------------|---------|
| 1 | Autenticação incompatível | 🔴 CRÍTICO | Médio |
| 2 | window.LOGO_URL não definida | 🔴 CRÍTICO | Baixo |
| 3 | Endpoints MP inexistentes | 🔴 CRÍTICO | Alto |
| 4 | /api/status faltando | 🟡 ALTA | Baixo |
| 5 | Inconsistência getApiBase | 🟡 ALTA | Baixo |
| 6 | Timeout nas requisições | 🟡 ALTA | Baixo |
| 7 | Tratamento erro 429 | 🟢 MÉDIA | Baixo |
| 8 | Saldo não atualiza UI | 🟢 MÉDIA | Baixo |
| 9 | Conflito Resend vs SMTP | 🟡 ALTA | Médio |

---

## 🔧 ARQUIVOS QUE PRECISAM SER MODIFICADOS

### Frontend (`index.html`):
1. **Linhas 2674-2756:** Remover ou adaptar funções `fazerCadastro()` e `fazerLogin()`
2. **Linha 2017:** Definir `window.LOGO_URL` antes do uso
3. **Linhas 2261-2263:** Unificar `getMpBackendUrl()` com `getApiBase()`
4. **Linhas 2308, 2375:** Remover chamadas ao Mercado Pago OU implementar no backend
5. **Linha 2580:** Adicionar timeout em todas as requisições
6. **Várias:** Adicionar tratamento para erro 429

### Backend (`kiwify_webhook.py`):
1. **Adicionar:** `@app.route("/api/status")` 
2. **Opcional:** Implementar `/api/auth/register` e `/api/auth/login` se quiser manter senha
3. **Opcional:** Implementar endpoints do Mercado Pago

### Render (`render.yaml`):
1. **Remover:** `RESEND_API_KEY` e `RESEND_FROM`
2. **Adicionar:** `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM_NAME`, `SMTP_FROM_EMAIL`

---

## 💡 RECOMENDAÇÕES GERAIS

1. **Padronizar autenticação:** Usar apenas link mágico (mais seguro e simples)
2. **Centralizar configuração de URL:** Uma única função `getApiBase()`
3. **Sempre usar timeout:** Evita UI travada
4. **Tratar erros HTTP específicos:** 401, 403, 429, 500, 502
5. **Documentar endpoints:** Criar um README com todos os endpoints esperados
6. **Validar no deploy:** Testar TODO o fluxo após subir para produção

---

*Gerado em: 2025 | Análise baseada nos arquivos index.html, app.py, kiwify_webhook.py e render.yaml*
