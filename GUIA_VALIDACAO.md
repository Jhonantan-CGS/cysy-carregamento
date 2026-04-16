# Guia de Validação: Filtro de Lotes Bloqueados

**Data**: 2026-04-16  
**Objetivo**: Validar que a filtragem de lotes está funcionando corretamente  
**Tempo Estimado**: 15 minutos

---

## 1. Pré-Requisitos

- [ ] Arquivo `index.html` atualizado com as mudanças
- [ ] Acesso ao Google Sheets com dados de estoque
- [ ] Coluna D preenchida com status dos lotes
- [ ] Navegador moderno (Chrome, Firefox, Safari, Edge)
- [ ] Conexão com internet (para carregar dados do Sheets)

---

## 2. Checklist de Validação

### 2.1 Testes de Carregamento

**Passo 1**: Abrir a aplicação
- [ ] Aplicação carrega sem erros
- [ ] Console do navegador sem erros críticos
- [ ] Dados são carregados do Sheets

**Passo 2**: Verificar mapa de bloqueados
```javascript
// No console do navegador (F12), execute:
console.log(window.lotesBloquedosMap);
```
- [ ] `lotesBloquedosMap` é um objeto
- [ ] Contém lotes com palavras-chave
- [ ] Não é vazio se há lotes bloqueados

**Passo 3**: Verificar estrutura de lotes
```javascript
// No console:
console.log(uiBuilder.lotesMap);
```
- [ ] Mapa tem estrutura correta
- [ ] Lotes bloqueados não estão no mapa
- [ ] Lotes válidos estão no mapa

---

### 2.2 Testes do Dropdown (Seção Carregamentos)

**Passo 4**: Abrir aba "Carregamentos"
- [ ] Aba está visível
- [ ] Campo "Produto" aparece
- [ ] Campo "Lote (Saldo)" aparece

**Passo 5**: Selecionar um produto
1. Clique no dropdown "Selecione..."
2. Escolha um produto
3. Observe o dropdown de lotes
   - [ ] Dropdown de lotes aparece
   - [ ] Mostra apenas lotes válidos
   - [ ] Lotes com "Analise", "Amostra", etc. não aparecem
   - [ ] Saldos são exibidos corretamente

**Passo 6**: Testar com múltiplos produtos
- [ ] Repita o passo 5 para pelo menos 3 produtos
- [ ] Cada produto mostra apenas lotes válidos
- [ ] Auto-select funciona (se apenas 1 lote válido)

---

### 2.3 Testes do Autocomplete (Seção Perdas)

**Passo 7**: Abrir aba "Perdas"
- [ ] Aba está visível
- [ ] Campos "Produto" e "Lote" aparecem
- [ ] Campo "Lote" tem sugestões (datalist)

**Passo 8**: Selecionar um produto na seção de perdas
1. Clique em "Produto" da primeira linha
2. Escolha um produto
3. Observe o campo "Lote"
   - [ ] Datalist de lotes aparece ao clicar
   - [ ] Mostra apenas lotes válidos
   - [ ] Lotes bloqueados não aparecem

**Passo 9**: Buscar lote por autocomplete
1. Clique no campo "Lote"
2. Digite os primeiros 3 dígitos de um lote válido
3. Observe as sugestões
   - [ ] Lote válido aparece
   - [ ] Pode selecionar via datalist
   - [ ] Campo fica verde (sucesso)

**Passo 10**: Tentar buscar lote bloqueado
1. Clique no campo "Lote"
2. Digite uma parte de um lote que contém "Analise"
   - [ ] Lote bloqueado NÃO aparece
   - [ ] Campo fica vermelho (não encontrado)
   - [ ] Mensagem "Lote não encontrado" aparece

---

### 2.4 Testes de Filtragem de Texto

**Passo 11**: Testar case-insensitive
Crie um lote de teste no Sheets com status:
- "REPROVADO" → Deve ser bloqueado ✓
- "Reprovado" → Deve ser bloqueado ✓
- "reprovado" → Deve ser bloqueado ✓
- "RePrOvAdO" → Deve ser bloqueado ✓

**Teste**:
1. Recarregue a aplicação (F5)
2. Verifique o dropdown de lotes
   - [ ] Nenhuma variação aparece
   - [ ] Filtragem é case-insensitive ✓

**Passo 12**: Testar sem acentos
Crie um lote de teste com status:
- "Em análise" → Deve ser bloqueado ✓
- "Em analise" → Deve ser bloqueado ✓
- "EM ANÁLISE" → Deve ser bloqueado ✓

**Teste**:
1. Recarregue a aplicação
2. Verifique o dropdown
   - [ ] Ambos estão bloqueados ✓
   - [ ] Filtragem remova acentos ✓

**Passo 13**: Testar contém (não exato)
Crie lotes com status:
- "Produto aguardando liberação" → Bloqueado ✓
- "Material para amostra" → Bloqueado ✓
- "Resultado em análise final" → Bloqueado ✓

**Teste**:
1. Recarregue a aplicação
2. Verifique o dropdown
   - [ ] Lotes com frases longas são bloqueados ✓
   - [ ] Filtragem detecta palavras dentro de frases ✓

---

### 2.5 Testes de Dados Não Bloqueados

**Passo 14**: Verificar lotes válidos
Crie lotes com status que NÃO devem ser bloqueados:
- "Aprovado"
- "OK"
- "Disponível"
- "Em estoque"
- "" (vazio)

**Teste**:
1. Recarregue a aplicação
2. Selecione um produto
   - [ ] Lotes válidos aparecem no dropdown ✓
   - [ ] Podem ser selecionados normalmente ✓
   - [ ] Saldo é exibido corretamente ✓

---

### 2.6 Testes de Edge Cases

**Passo 15**: Produto sem lotes válidos
Crie um produto onde todos os lotes estão bloqueados.

**Teste**:
1. Recarregue a aplicação
2. Selecione esse produto
   - [ ] Dropdown mostra "Sem Lote Disponível" ✓
   - [ ] Campo de saldo fica vazio ✓
   - [ ] Não pode ser selecionado ✓

**Passo 16**: Produto com apenas 1 lote válido
Crie um produto com 1 lote válido e vários bloqueados.

**Teste**:
1. Recarregue a aplicação
2. Selecione esse produto na seção de perdas
   - [ ] Lote válido é auto-selecionado ✓
   - [ ] Campo fica verde (sucesso) ✓
   - [ ] Saldo é exibido ✓

**Passo 17**: Sem dados de estoque
Teste quando os dados não carregam.

**Teste**:
1. Desconecte a internet temporariamente
2. Recarregue a aplicação
   - [ ] Aplicação não quebra ✓
   - [ ] `lotesBloquedosMap` é um objeto vazio ✓
   - [ ] Dropdowns funcionam normalmente ✓

---

## 3. Testes de Performance

**Passo 18**: Tempo de carregamento
1. Abra a aplicação e observe o tempo de carregamento
   - [ ] Carregamento em menos de 5 segundos
   - [ ] Sem travamentos

**Passo 19**: Seleção de lotes
1. Selecione múltiplos produtos rapidamente
   - [ ] Dropdown responde instantaneamente
   - [ ] Sem atraso perceptível
   - [ ] Filtros aplicados imediatamente

**Passo 20**: Busca por lote
1. Digite rapidamente no campo de lote
   - [ ] Sugestões aparecem sem delay
   - [ ] Filtros aplicados instantaneamente

---

## 4. Checklist Final

**Validação Completa**:
- [ ] Todos os 20 passos foram executados
- [ ] Nenhum erro apareceu no console
- [ ] Todos os lotes bloqueados foram filtrados
- [ ] Todos os lotes válidos aparecem
- [ ] Filtragem é case-insensitive
- [ ] Filtragem remove acentos
- [ ] Performance é aceitável
- [ ] Sem quebra de funcionalidades existentes

---

## 5. Casos de Teste Automáticos (Opcional)

Se você quiser testar programaticamente:

```javascript
// Teste 1: Normalização
console.assert(
  normalizarTextoCompleto('Análise') === 'analise',
  'Normalização falhou'
);

// Teste 2: Bloqueio
console.assert(
  isLoteBloqueado('EM ANALISE') === true,
  'Detecção de análise falhou'
);

// Teste 3: Sem Bloqueio
console.assert(
  isLoteBloqueado('Aprovado') === false,
  'Falso positivo de bloqueio'
);

// Teste 4: Mapa de Bloqueados
console.assert(
  typeof window.lotesBloquedosMap === 'object',
  'Mapa de bloqueados não inicializado'
);

// Teste 5: Lotes Válidos
console.assert(
  Object.keys(uiBuilder.lotesMap).length > 0,
  'Mapa de lotes vazio'
);
```

---

## 6. Checklist de Regressão

Certifique-se de que essas funcionalidades NÃO foram quebradas:

- [ ] Carregamento de dados do Sheets funciona
- [ ] Produtos aparecem nos dropdowns
- [ ] Quantidades podem ser inseridas
- [ ] Seção de perdas funciona
- [ ] Dados podem ser salvos/enviados
- [ ] Histórico de carregamentos carrega
- [ ] Busca de placas funciona
- [ ] Filtros de status funcionam
- [ ] RNC carrega e exibe corretamente
- [ ] Checklist de qualidade funciona

---

## 7. Relatório de Testes

**Após completar todos os testes**, preencha:

```
Data: __________
Validador: __________

Resultado: [ ] PASSOU [ ] FALHOU [ ] COM OBSERVAÇÕES

Observações:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Lotes Bloqueados Detectados: _____________
Lotes Válidos no Sistema: _____________

Tempo de Carregamento: _____________ segundos
Tempo de Resposta (lotes): _____________ ms

Navegador: _____________
Sistema Operacional: _____________

Assinatura: __________  Data: __________
```

---

## 8. Próximas Ações (se necessário)

Se algum teste falhar:

1. **Verifique o console** (F12 → Console)
   - Há erros JavaScript?
   - `window.lotesBloquedosMap` existe?

2. **Verifique os dados do Sheets**
   - Coluna D tem dados?
   - Formato correto?

3. **Limpe o cache**
   - Pressione `Ctrl+F5` (hard refresh)
   - Limpe localStorage: `localStorage.clear()`

4. **Reporte o problema**
   - Inclua o erro do console
   - Inclua print da coluna D do Sheets
   - Inclua o nome do lote problemático

---

**Validação Concluída em**: __________  
**Status**: __________  
**Próxima Revisão**: __________
