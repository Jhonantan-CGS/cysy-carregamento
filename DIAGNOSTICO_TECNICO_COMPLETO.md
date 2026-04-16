# DIAGNÓSTICO TÉCNICO COMPLETO
## Cysy Fertilizantes — App Web PWA
## Data: 2026-04-16

---

## 1. PROBLEMA PRINCIPAL: TRAVAMENTO EM "CARREGANDO"

**Status**: CONFIRMADO EM MÚLTIPLAS CAUSAS

O app trava na tela "Carregando" principalmente no iPhone/iOS porque há VÁRIAS cadeia de inicialização podem ficar bloqueadas simultaneamente.

---

## 2. CAUSAS RAIZ IDENTIFICADAS

### 2.1 CAUSA CRÍTICA #1: Modal de Identificação Bloqueante
**Arquivo**: index.html, linha 3799-3808  
**Função**: `appController.initApp()`

```javascript
try {
  await userIdentityManager.ensureReady();  // ← BLOQUEANTE E SEM TIMEOUT
} catch (e) {
  console.log('[INIT] 5. Identificação pendente/tempo esgotado:', e.message);
}
```

**Problemas**:
- `ensureReady()` é uma promise que nunca resolve em casos de:
  - Modal não responde (bug de JS)
  - Teclado virtual não fecha (iOS)
  - Usuário minimiza app sem fechar modal
  - Erro silencioso em `userIdentityManager.init()`
- Não há timeout definido (linhas 1829-2135)
- Exceção é capturada mas **resto da inicialização continua** — bom, mas loader pode não desligar
- Em iOS, modal pode permanecer invisível e inacessível

**Impacto**: 🔴 CRÍTICO — Especialmente em iOS/Safari

---

### 2.2 CAUSA CRÍTICA #2: handleRefresh() sem Timeout e Promises Pendurendes
**Arquivo**: index.html, linhas 3824, depois linhas ~4050-4120

```javascript
async handleRefresh() {
  uiBuilder.toggleLoader(true, "Acessando banco de dados da CYSY...");
  try {
    const [rawValues, historicoRaw, rncRaw] = await Promise.all([
      apiService.fetchSheetData(),           // ← SEM TIMEOUT
      apiService.fetchHistoricoData(),       // ← SEM TIMEOUT
      apiService.fetchRncData()              // ← SEM TIMEOUT
    ]);
    // ... processamento
  } catch (error) {
    uiBuilder.setFatalError(true);
  } finally { 
    uiBuilder.toggleLoader(false);  // ← Desliga aqui
  }
}
```

**Problemas**:
1. `apiService.fetchSheetData()` (linha 2560) faz `fetch()` sem timeout:
   ```javascript
   const res = await fetch(config.api.scriptUrl, { ... });
   ```
   Se o servidor não responde, a promise fica pendente indefinidamente

2. `fetchEstoqueData()`, `fetchHistoricoData()`, `fetchRncData()` têm o mesmo problema

3. Em caso de rede lenta ou servidor não-responsivo:
   - `Promise.all()` aguarda todos os 3 fetches
   - Se 1 fica pendurado, TODOS ficam
   - O `finally` não executa até o timeout do fetch (30-60s em browsers)

4. Em iOS com rede LTE ruim ou 3G:
   - Fetch pode congelar se a rede cai no meio
   - Promise fica presa
   - Loader não desliga

**Impacto**: 🔴 CRÍTICO — Principal causa de travamento em "Carregando"

---

### 2.3 CAUSA CRÍTICA #3: Service Worker Precache Incompleto
**Arquivo**: sw.js, linhas 17-21

```javascript
const PRECACHE_ASSETS = [
  './index.html',
  './offline.html',
  './manifest.webmanifest',
  './icons/icon.svg'  // ← DEVE EXISTIR
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_STATIC)
      .then((cache) => cache.addAll(PRECACHE_ASSETS))  // ← FALHA SE 1 NÃO EXISTIR
      .then(() => self.skipWaiting())
  );
});
```

**Problemas**:
- `cache.addAll()` é "all-or-nothing" — se 1 arquivo não existe, TODA a operação falha
- Se algum arquivo foi renomeado ou movido, precache falha
- Em iOS, cache pode ficar corrompido e SW nunca ativa completamente
- Sem ativação do SW, fallback offline não funciona

**Verificação**: ✅ CONFIRMADO — Todos os arquivos existem com nomes corretos

**Impacto**: 🟠 ALTO — Causa fallback offline inoperante e possível estado inconsistente do SW

---

### 2.4 CAUSA ALTA #4: Listeners DOMContentLoaded Duplicados
**Arquivo**: index.html, múltiplas linhas

Encontrados:
- Linha 2459: `swManager._handleShortcutTabs()` → `window.addEventListener('DOMContentLoaded', ...)`
- Linha 4361: `window.addEventListener('DOMContentLoaded', () => appController.initApp())`

**Problemas**:
- Se `DOMContentLoaded` é registrado duas vezes, a função pode ser executada 2x
- Em iOS, pode causar re-inicialização duplicada
- Pode causar duplicação de listeners, intervals, timers

**Impacto**: 🟠 MÉDIO — Causa race conditions e comportamento inconsistente

---

### 2.5 CAUSA ALTA #5: Sem Proteção contra Dupla Inicialização
**Arquivo**: index.html, appController.initApp(), linha 3789

```javascript
async initApp() {
  try {
    console.log('[INIT] 1. uiBuilder.init()');
    uiBuilder.init();           // ← Pode ser chamado 2x
    perdasController.init();    // ← Pode ser chamado 2x
    // ... resto
  }
}
```

**Problemas**:
- Sem flag `initialized` para prevenir dupla chamada
- Se app abre 2x (erro, re-carregamento), everything initializes 2x
- Lidos duplicados, listeners duplicados, promises duplicadas

**Impacto**: 🟠 MÉDIO — Causa falha por recurso já alocado

---

### 2.6 CAUSA ALTA #6: userIdentityManager.ensureReady() sem Timeout
**Arquivo**: index.html, linhas 1829-2135

```javascript
const userIdentityManager = {
  async ensureReady() {
    if (this.identityResolve) return this.identity;
    return new Promise((resolve, reject) => {
      this.identityResolve = resolve;
      this.identityReject = reject;
      this.showIdentificationModal();
      // ← NENHUM TIMEOUT AQUI
    });
  }
}
```

**Problemas**:
- Promise never times out
- Se modal não responde, await nunca resolve
- Em iOS, modal pode não renderizar corretamente (viewport, safe area, teclado virtual)

**Impacto**: 🔴 CRÍTICO — Especialmente em iOS

---

### 2.7 CAUSA ALTA #7: Cache Antigo do iPhone/Safari
**Problema**: Específico do iOS/Safari

- Safari iOS caches páginas de forma agressiva
- Ao voltar do app (multitarefa), pode servir cache antigo
- Service Worker antiga pode estar presa
- Novo SW não consegue "assumir o controle"

**Impacto**: 🔴 CRÍTICO — App travado em versão antiga

---

### 2.8 CAUSA MÉDIA #8: Não há Fallback Visual se Init Falhar
**Arquivo**: index.html

```html
<div id="loader" style="display:none;">Carregando...</div>
```

**Problemas**:
- Se `toggleLoader(false)` nunca for chamado, loader fica preso
- Não há mecanismo de "sair do travamento" (timeout visual, botão forçado)
- Usuário está preso em tela branca

**Impacto**: 🔴 CRÍTICO — Sem escape do travamento

---

### 2.9 CAUSA MÉDIA #9: IndexedDB Pode Falhar em iOS
**Arquivo**: index.html, linhas 871-945 (dbManager)

```javascript
const dbManager = {
  async open() {
    return new Promise((resolve, reject) => {
      const req = indexedDB.open('cysy_db', 1);
      req.onerror = () => reject(new Error('IDB error'));
      // ← SEM TIMEOUT
      // ← EM iOS, pode falhar silenciosamente em modo privado
    });
  }
}
```

**Problemas**:
- Em modo privado do Safari iOS, IndexedDB é limitado/inválido
- Sem fallback, app falha ao tentar abrir DB
- Sem tratamento robusto, erro é silencioso

**Impacto**: 🟠 ALTO — Especialmente em modo privado/incógnito iOS

---

### 2.10 CAUSA MÉDIA #10: Modal de Identificação Sem Safe Area no iOS
**Arquivo**: index.html, linha ~2060-2080 (modal HTML/CSS)

**Problemas**:
- Modal pode estar oculto por "notch" ou safe area do iPhone
- Teclado virtual pode cobrir campos de entrada
- Modal não responde a gestos iOS (swipe, shake)
- Modal sem padding para teclado

**Impacto**: 🟠 ALTO — Modal não funcional no iPhone

---

## 3. AVALIAÇÃO ESTRUTURAL

### 3.1 Arquitetura Atual
- ✅ Arquivo único HTML (4361 linhas) — bom para PWA simples
- ❌ Sem modularização — difícil de manter
- ❌ Sem separação de responsabilidades claras
- ❌ Múltiplos objetos globais (`appController`, `apiService`, `uiBuilder`, etc)
- ❌ Sem guards contra dupla inicialização
- ❌ Sem timeouts em operações críticas

### 3.2 Service Worker
- ✅ Estratégia network-first + cache é correta
- ✅ Precache existe
- ❌ Sem tratamento de erro em precache
- ❌ Sem versionamento robusto para iOS

### 3.3 Manifest
- ✅ Válido
- ✅ Ícones em SVG (bom para PWA)
- ✅ start_url correto

### 3.4 Tratamento de Erro
- ❌ Muitos `catch () => {}` vazios
- ❌ Erros silenciosos
- ❌ Sem logs claros
- ❌ Sem fallback visual

### 3.5 iOS/Safari Específicos
- ❌ Sem detecção de modo privado
- ❌ Sem safe area handling
- ❌ Sem viewport correto
- ❌ Sem teclado virtual handling
- ❌ Sem timeout para modal

---

## 4. RISCOS IDENTIFICADOS

| Risco | Severidade | Descrição |
|-------|-----------|-----------|
| Travamento em "Carregando" | 🔴 CRÍTICO | Múltiplas causas simultâneas |
| Modal de ID quebrado no iOS | 🔴 CRÍTICO | Sem fallback |
| Fetches sem timeout | 🔴 CRÍTICO | Promesses pendurendes indefinidamente |
| Cache preso no iPhone | 🔴 CRÍTICO | Safari iOS caches agressivamente |
| Dupla inicialização | 🟠 ALTO | Pode falhar tudo |
| IndexedDB em modo privado | 🟠 ALTO | App não abre em privado |
| Listeners duplicados | 🟠 ALTO | Memory leaks e race conditions |
| Sem fallback offline | 🟠 ALTO | App completamente quebrado offline |

---

## 5. CONCLUSÃO

**O travamento é causado por UMA COMBINAÇÃO de problemas**:

1. **Primeiro**: Modal de ID fica preso (sem timeout)
2. **Depois**: handleRefresh() começa e trava esperando APIs
3. **Resultado**: Loader fica preso enquanto awaits nunca resolvem
4. **No iPhone**: Pior porque caches, IndexedDB e viewport tornam tudo mais frágil

**Sem ser um problema ÚNICO, é uma CASCATA de 10 pequenos bugs que, juntos, travam o app.**

---

## 6. SOLUÇÃO PROPOSTA

1. ✅ Adicionar timeouts em TODOS os fetches
2. ✅ Adicionar timeout na modal de identificação
3. ✅ Adicionar guard contra dupla inicialização
4. ✅ Adicionar fallback visual se init falhar
5. ✅ Proteger IndexedDB para modo privado iOS
6. ✅ Melhorar modal para iOS (safe area, teclado, viewport)
7. ✅ Reorganizar com estrutura profissional
8. ✅ Adicionar limpeza de cache robusta
9. ✅ Adicionar detecção de iOS/Safari
10. ✅ Adicionar logs claros para debug

