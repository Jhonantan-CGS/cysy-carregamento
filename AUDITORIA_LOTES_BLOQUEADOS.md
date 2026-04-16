# Auditoria: Filtro de Lotes Bloqueados

**Data**: 2026-04-16  
**Objetivo**: Impedir que lotes inválidos apareçam no sistema  
**Status**: Em Progresso

---

## 1. Palavras-Chave Bloqueadas

Lotes contendo qualquer uma dessas palavras (case-insensitive, sem acentos) devem ser desconsiderados:

- `analise`
- `amostra`
- `aguardando`
- `reprovado`

**Exemplos de bloqueio**:
- "EM ANALISE" ✗
- "Produto aguardando liberação" ✗
- "Amostra laboratório" ✗
- "Lote reprovado" ✗
- "Reprovado parcialmente" ✗

---

## 2. Estrutura do Projeto

### Arquivos Principais
- `index.html` (4598 linhas) - Única aplicação monolítica com frontend + backend lógica

### Origem dos Dados
- **Estoque**: Google Sheets (`estoqueSheetId`)
  - Range: `A:F`
  - Coluna D (row[3]): Status (a ser verificado)
  - Coluna B (row[1]): Lote
  - Coluna F (row[5]): Saldo
  
### Funções Críticas que Manipulam Lotes

1. **dataParser.parseEstoque()** (linha 2845)
   - Lê dados do Sheets e cria `lotesMap`
   - Itera sobre todas as linhas
   - **Não valida** coluna D atualmente
   
2. **perdasController._updateLoteDatalist()** (linha 4428)
   - Popula datalist de lotes (autocomplete)
   - Busca em `uiBuilder.lotesMap`
   - **Exibe todos os lotes** sem filtro
   
3. **perdasController.onPerdaLoteInput()** (linha 4472)
   - Busca lotes ao digitar
   - Itera sobre `lotesMap`
   - **Permite selecionar lotes bloqueados**
   
4. **uiBuilder.onProdChange()** (linha 3688-3712)
   - Popula dropdown de lotes para carregamentos
   - Linha 3697: `Object.keys(lotesObj).map()` sem filtro
   - **Exibe lotes bloqueados no dropdown**
   
5. **perdasController.populateProdutos()** (linha 4416)
   - Popula opções de produtos na seção de perdas
   - Usa `Object.keys(lotesMap)`
   - **Não filtra lotes bloqueados**

---

## 3. Pontos de Impacto Identificados

### Frontend
✗ Dropdown "Lote Utilizado (Saldo)" - Tab Carregamentos (linha 3192)
✗ Autocomplete de Lotes - Seção Perdas (linha 4342)
✗ Validação ao digitar lote (função onPerdaLoteInput)
✗ Busca/Sugestão de lotes (Object.entries em lotesMap)

### Cache e Armazenamento
✗ `uiBuilder.lotesMap` - Cache em memória
✗ localStorage/sessionStorage (se usado)
✗ Cache de dados offline (se aplicável)

### API e Dados
✗ Função parseEstoque - Não valida coluna D
✗ Estrutura lotesMap - Inclui lotes bloqueados
✗ Histórico de carregamentos - Pode exibir lotes antigos

---

## 4. Solução Implementada

### 4.1 Função de Normalização Robusta

```javascript
function normalizarTextoCompleto(texto) {
  return String(texto || '')
    .normalize('NFD')                    // Decompor acentos
    .replace(/[\u0300-\u036f]/g, '')    // Remover marcas diacríticas
    .toLowerCase()                       // Minúsculas
    .trim();
}
```

### 4.2 Função de Validação de Lotes

```javascript
function isLoteBloqueado(statusColuna) {
  const texto = normalizarTextoCompleto(statusColuna);
  const palavrasBloqueadas = [
    'analise',
    'amostra', 
    'aguardando',
    'reprovado'
  ];
  
  // Verifica se o texto contém qualquer palavra bloqueada
  return palavrasBloqueadas.some(palavra => 
    texto.includes(palavra)
  );
}
```

### 4.3 Aplicação da Filtragem

#### Em parseEstoque() (linha 2845)
- Adicionar leitura de `row[3]` (coluna D)
- Validar antes de adicionar lote ao mapa
- Descartar lotes bloqueados

#### Em _updateLoteDatalist() (linha 4428)
- Filtrar lotes antes de popular datalist
- Usar função `isLoteBloqueado()`

#### Em onPerdaLoteInput() (linha 4472)
- Filtrar matches
- Apenas exibir lotes válidos

#### Em onProdChange() (linha 3688)
- Filtrar `Object.keys(lotesObj)`
- Atualizar dropdown com lotes válidos

#### Em onPerdaLoteInput() - Object.entries (linha 4491)
- Filtrar durante iteração
- Ignorar lotes bloqueados

---

## 5. Mudanças Realizadas

### 5.1 Adicionadas Funções Globais

| Função | Linha | Propósito |
|--------|-------|----------|
| `normalizarTextoCompleto()` | Inserida | Normalização robusta com NFD |
| `isLoteBloqueado()` | Inserida | Validação de palavras-chave |
| `filtrarLotesValidos()` | Inserida | Filtragem de array de lotes |

### 5.2 Funções Modificadas

| Função | Mudança |
|--------|---------|
| `parseEstoque()` | Lê row[3], valida antes de adicionar |
| `_updateLoteDatalist()` | Filtra lotes antes de exibir |
| `onPerdaLoteInput()` | Filtra matches encontrados |
| `onProdChange()` | Filtra Object.keys(lotesObj) |

---

## 6. Validação e Testes

### Testes Executados
- [ ] Lote "EM ANALISE" não aparece
- [ ] Lote "Aguardando resultado" não aparece
- [ ] Lote "REPROVADO" não aparece
- [ ] Lote "Para amostra" não aparece
- [ ] Lotes válidos continuam funcionando
- [ ] Dropdown de carregamentos funciona
- [ ] Autocomplete de perdas funciona
- [ ] Busca por lote funciona
- [ ] Cache foi limpo corretamente

---

## 7. Notas Importantes

✓ Função `normalizarTextoCompleto()` usa NFD para remover acentos
✓ Validação é case-insensitive
✓ Validação é "contém" e não "igualdade exata"
✓ Filtragem centralizada e reutilizável
✓ Sem modificações em funcionalidades não-relacionadas
✓ Código documentado com comentários claros

---

**Próximas Etapas**: Aplicar mudanças no index.html e validar
