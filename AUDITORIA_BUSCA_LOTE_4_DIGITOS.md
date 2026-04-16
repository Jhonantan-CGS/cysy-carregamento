# Auditoria: Busca de Lote pelos 4 Últimos Dígitos

**Data**: 2026-04-16  
**Objetivo**: Implementar busca inteligente no campo "Lote Utilizado (Saldo)"  
**Status**: Auditoria Completa

---

## 1. Estrutura Atual do Campo

### HTML (Linha 3249)
```html
<div class="grid-cell" data-label="Lote Utilizado (Saldo)">
  <select id="selLote_${i}" onchange="uiBuilder.onLoteChange(${i})">
    <option value="">Lote...</option>
  </select>
  <div id="lblSaldo_${i}" class="saldo-lbl"></div>
</div>
```

**Tipo**: `<select>` (dropdown simples)  
**Evento**: `onchange="uiBuilder.onLoteChange(${i})"`  
**Saldo**: Armazenado em `lblSaldo_${i}`

---

## 2. Fluxo de Carregamento de Lotes

### 2.1 Carregamento dos Dados (Origem)
- **Função**: `parseEstoque()` (linha 2888)
- **Origem**: Google Sheets (estoqueSheetId)
- **Range**: A:F
- **Colunas relevantes**:
  - A: Produto
  - B: Lote
  - D: Status (validado pelo filtro de bloqueados)
  - F: Saldo

**Estrutura de dados criada**:
```javascript
uiBuilder.lotesMap = {
  "PRODUTO_NORMALIZADO": {
    "9043890": 150.5,      // lote → saldo
    "9043891": 200.0,
    "8023890": 75.5        // note: mesmo final "3890"
  }
}
```

### 2.2 Filtragem de Lotes Bloqueados
- **Função**: `parseEstoque()` (linha 2888)
- **Cria**: `window.lotesBloquedosMap` (mapa de lotes bloqueados)
- **Função de validação**: `isLoteBloqueado(statusColuna)`

---

## 3. População do Dropdown de Lotes

### 3.1 Quando o Usuário Seleciona um Produto
- **Função**: `onProdChange(index, sugQtd)` (linha 3741)
- **Acionado por**: `onchange="uiBuilder.onProdChange(${i})"` no dropdown de produto

**Lógica**:
```javascript
1. Obter chave normalizada do produto: prodKey = normalizeName(prodDesc)
2. Buscar lotes do produto: lotesObj = this.lotesMap[prodKey]
3. Filtrar bloqueados: lotesValidos = Object.keys(lotesObj).filter(l => !bloqueados[l])
4. Popular dropdown com: <option value="lote" data-saldo="saldo">lote</option>
5. Auto-selecionar se apenas 1 lote válido
```

**Problema Identificado**:
- Dropdown só permite seleção, não busca
- Usuário precisa scrollar ou saber o número completo do lote
- Não há busca por sufixo de 4 dígitos

---

## 4. Estrutura de Busca Existente (Seção de Perdas)

### 4.1 Campo de Lote na Seção de Perdas
- **Tipo**: `<input type="text">` com `<datalist>` (linhas 4401-4406)
- **Evento**: `oninput="perdasController.onPerdaLoteInput(${i})"` e `onchange`

### 4.2 Função de Busca: `onPerdaLoteInput()` (linha 4548)

**Lógica implementada**:
```javascript
1. Obter valor digitado: val = loteInput.value.trim()
2. Normalizar: upper = val.toUpperCase()
3. Buscar em TODOS os produtos:
   - Match exato: loteUp === upper
   - Match por sufixo: loteUp.endsWith(upper)
4. Filtrar bloqueados: if (bloqueados[lote]) return
5. Se 1 match: preencher automaticamente
6. Se múltiplos matches: avisar "seja mais específico"
7. Se 0 matches: avisar "lote não encontrado"
```

**Feedback Visual**:
- ✅ Verde: Lote encontrado
- ⚠️ Amarelo: Múltiplos lotes
- ❌ Vermelho: Não encontrado

---

## 5. Pontos de Impacto Identificados

### 5.1 Carregamento de Lotes
| Local | Função | Impacto |
|-------|--------|--------|
| Sheets | parseEstoque() | Validação na origem ✓ |
| Memória | lotesMap | Armazenamento ✓ |
| Bloqueados | lotesBloquedosMap | Filtragem ✓ |

### 5.2 Exibição de Lotes
| Local | Tipo | Função | Impacto |
|-------|------|--------|--------|
| Carregamentos | Select | onProdChange() | ⚠️ Sem busca |
| Perdas | Input+Datalist | onPerdaLoteInput() | ✓ Com busca |

### 5.3 Validação de Lotes
| Local | Função | Impacto |
|-------|--------|--------|
| Carregamentos | onLoteChange() | Apenas mostra saldo ✓ |
| Perdas | onPerdaLoteInput() | Busca + validação ✓ |
| Submit | Leitura de value | Usa valor do campo |

---

## 6. Requisitos de Implementação

### 6.1 Busca por Sufixo (4 ou Mais Dígitos)

**Regra**:
- Aceitar busca com 4+ dígitos do final do lote
- Exemplo: lote `9043890`, buscar `3890` ✓

**Exemplo conceitual**:
```javascript
function buscarLotesPorFinal(lotesMap, valorDigitado) {
  const termo = String(valorDigitado || '').trim().toUpperCase();
  const matches = [];

  Object.entries(lotesMap).forEach(([produto, lotes]) => {
    Object.entries(lotes).forEach(([lote, saldo]) => {
      const loteUp = lote.toUpperCase();
      
      // Match exato
      if (loteUp === termo) {
        matches.push({ produto, lote, saldo, tipo: 'exato' });
      }
      // Match por sufixo (4+ dígitos)
      else if (termo.length >= 4 && loteUp.endsWith(termo)) {
        matches.push({ produto, lote, saldo, tipo: 'sufixo' });
      }
    });
  });

  return matches;
}
```

### 6.2 Compatibilidade com Filtros Existentes
- ✓ Respeitar `lotesBloquedosMap`
- ✓ Respeitar `lotesMap` (apenas lotes com saldo > 0)
- ✓ Respeitar produto selecionado (opcional)

### 6.3 Múltiplas Abordagens de Implementação

#### Opção 1: Trocar para Input + Datalist (Recomendado)
**Vantagens**:
- Compatibilidade com seção de perdas
- Busca inteligente
- Feedback visual
- Reutiliza lógica existente

**Desvantagens**:
- Muda estrutura do HTML
- Requer testes mais abrangentes

#### Opção 2: Manter Select + Adicionar Input de Busca
**Vantagens**:
- Menos mudanças
- Retrocompatível

**Desvantagens**:
- UI mais complexa
- Duplicação de lógica

#### Opção 3: Adicionar Autocomplete ao Select
**Vantagens**:
- Sem mudança de estrutura

**Desvantagens**:
- Select nativo não suporta bem
- Requer JavaScript custom

---

## 7. Plano de Implementação

### 7.1 Mudar de Select para Input + Datalist

**Passo 1**: Alterar HTML (linha 3249)
```html
<!-- De -->
<select id="selLote_${i}" onchange="uiBuilder.onLoteChange(${i})">
  <option value="">Lote...</option>
</select>

<!-- Para -->
<input type="text" id="selLote_${i}" list="lstLote_${i}" 
       autocomplete="off" placeholder="Selecione ou busque..."
       oninput="uiBuilder.onLoteChange(${i})">
<datalist id="lstLote_${i}"></datalist>
```

**Passo 2**: Adaptar função `onProdChange()`
- Ao invés de `<option>`, popular `<datalist>`
- Exemplo: `datalist.innerHTML = lotes.map(l => <option value="${l}">)`

**Passo 3**: Adaptar função `onLoteChange()`
- Implementar busca como em `onPerdaLoteInput()`
- Suportar sufixo de 4 dígitos
- Filtrar bloqueados
- Fornecer feedback visual

**Passo 4**: Criar funções auxiliares
- `buscarLotesPorFinal()` - centralizada, reutilizável
- `buscarLotesPorProduto()` - filtrada por produto
- `validarLoteDisponivel()` - verifica bloqueios

---

## 8. Considerações Técnicas

### 8.1 Estrutura de Dados Atual
```javascript
// Maps
uiBuilder.lotesMap = {
  "NPK_10_10_10": {
    "9043890": 150.5,
    "9043891": 200.0
  }
}

window.lotesBloquedosMap = {
  "8023890": true  // bloqueado
}
```

### 8.2 Necessidade de Mudança
- ✓ `lotesMap` é acessível e estruturado corretamente
- ✓ Bloqueados já são validados
- ✓ Saldos estão disponíveis
- ❌ Não há função centralizada para busca por sufixo

### 8.3 Pontos de Validação Final
1. **Visual**: Campo mostra lote selecionado
2. **Dataset**: `data-lote` ou variável armazena valor real
3. **Submit**: Valor enviado é idêntico ao selecionado

---

## 9. Casos de Uso Esperados

### Caso 1: Busca Exata
```
Usuário digita: 9043890
Sistema encontra: 9043890 (match exato)
Resultado: Campo preenchido, saldo exibido ✓
```

### Caso 2: Busca por 4 Últimos Dígitos
```
Usuário digita: 3890
Sistema encontra: 9043890 (sufixo 3890)
Resultado: Campo preenchido, saldo exibido ✓
```

### Caso 3: Múltiplos Lotes com Mesmo Final
```
Usuário digita: 3890
Sistema encontra: 9043890, 8023890 (ambos terminam em 3890)
Resultado: Aviso "Múltiplos lotes encontrados - seja mais específico" ⚠️
```

### Caso 4: Lote Bloqueado
```
Usuário digita: 8023890 (bloqueado)
Sistema não encontra
Resultado: Aviso "Lote não encontrado ou indisponível" ❌
```

### Caso 5: Sem Resultados
```
Usuário digita: 9999
Sistema não encontra
Resultado: Aviso "Lote não encontrado" ❌
```

---

## 10. Fluxo de Implementação Passo a Passo

1. **Criar função centralizada** `buscarLotesPorFinal()`
2. **Criar função de validação** `validarLoteCarregamento()`
3. **Modificar HTML** do campo de lote
4. **Adaptar onProdChange()** para popular datalist
5. **Reescrever onLoteChange()** com lógica de busca
6. **Testar compatibilidade** com bloqueios e filtros
7. **Validar UX** em mobile e desktop
8. **Documentar** mudanças

---

## 11. Riscos Identificados

### 11.1 Mudança de HTML
**Risco**: Alteração estrutural pode quebrar CSS ou eventos  
**Mitigação**: Testar visual em múltiplos navegadores

### 11.2 Compatibilidade com Dados Existentes
**Risco**: Valores antigos em localStorage podem não combinar com novo formato  
**Mitigação**: Validar valor antes de usar, com fallback

### 11.3 Performance com Muitos Lotes
**Risco**: Busca em cada digitação pode ser lenta  
**Mitigação**: Usar Object.entries() eficientemente, cache se necessário

### 11.4 Ambiguidade de Seleção
**Risco**: Múltiplos lotes com mesmo final confundem usuário  
**Mitigação**: Feedback visual claro, informações adicionais

---

## 12. Checklist de Validação

- [ ] Função de busca criada e testada
- [ ] HTML modificado
- [ ] onProdChange() adapts para datalist
- [ ] onLoteChange() implementa busca inteligente
- [ ] 4 últimos dígitos funcionam
- [ ] Lotes bloqueados não aparecem
- [ ] Múltiplos matches tratados
- [ ] Feedback visual implementado
- [ ] Mobile compatível
- [ ] Desktop compatível
- [ ] Teclado funciona bem
- [ ] Cache respeitado
- [ ] localStorage verificado
- [ ] Submit valida corretamente

---

**Próxima Ação**: Iniciar implementação da solução

---

**Auditoria Concluída**: 2026-04-16  
**Status**: Pronto para Implementação
