# Guia de Uso: Busca Inteligente de Lotes (4 Últimos Dígitos)

**Data**: 2026-04-16  
**Para**: Operadores de Carregamentos  
**Versão**: 1.0

---

## 🎯 O Que É Novo?

O campo **"Lote Utilizado (Saldo)"** agora permite **busca rápida** digitando apenas os **4 últimos números do lote**.

```
Antes: Precisava conhecer o número completo ou scrollar pelo dropdown
Depois: Digita 4 números e o sistema encontra automaticamente
```

---

## 📝 Como Usar

### Passo 1: Selecione o Produto
1. Clique no campo **"Produto"**
2. Escolha o produto que está carregando
3. O campo **"Lote Utilizado (Saldo)"** será automaticamente habilitado

```
✓ Campo de lote fica disponível
✓ Mostra sugestões de lotes disponíveis
```

### Passo 2: Busque o Lote (3 Opções)

#### Opção A: Selecionar do Dropdown
1. Clique no campo **"Lote Utilizado (Saldo)"**
2. Veja a lista de lotes disponíveis
3. Clique no lote desejado

```
Útil quando: Há poucos lotes disponíveis
```

#### Opção B: Digitar 4 Últimos Dígitos (RECOMENDADO)
1. Clique no campo **"Lote Utilizado (Saldo)"**
2. Veja o número completo do lote que está carregando
3. Digite **apenas os 4 últimos números**

Exemplo:
```
Lote no documento: 9043890
Você digita: 3890
Sistema encontra: 9043890 automaticamente ✓
```

#### Opção C: Digitar Número Completo
1. Clique no campo **"Lote Utilizado (Saldo)"**
2. Digite o número completo do lote

Exemplo:
```
Você digita: 9043890
Sistema encontra: 9043890 automaticamente ✓
```

---

## 🎨 O Que Significa Cada Cor?

### Verde ✅
```
Significado: Lote encontrado e selecionado
Ação: Tudo certo, pode prosseguir
Exemplo: Campo fica verde, mostra "✓ Saldo: 150.500 t"
```

### Amarelo ⚠️
```
Significado: Vários lotes correspondem aos números digitados
Ação: Seja mais específico digitando mais números
Exemplo: Campo fica amarelo, mostra "⚠️ 3 lotes encontrados — seja mais específico"
```

### Branco (Sem cor)
```
Significado: Nenhuma busca foi feita (campo vazio)
Ação: Digite algo para começar a busca
```

### Vermelho ❌
```
Significado: Nenhum lote encontrado
Ação: Verifique o número digitado ou selecione outro lote
Exemplo: Campo fica vermelho, mostra "❌ Lote não encontrado ou indisponível"
```

---

## 💡 Exemplos Reais

### Exemplo 1: Busca Simples
```
Situação: Carregando 150 toneladas de NPK 10-10-10
Lote no documento: 9043890
Saldo disponível: 150.500 t

Ação do Operador:
  1. Seleciona "NPK 10-10-10" em Produto ✓
  2. Clica em "Lote Utilizado (Saldo)"
  3. Digita: 3890
  4. Sistema encontra: 9043890 ✓
  5. Campo fica verde
  6. Mostra: "✓ Saldo: 150.500 t"
  7. Campo já está preenchido, pode prosseguir

Resultado: Rápido, sem erros ✓
```

### Exemplo 2: Desambiguação
```
Situação: Dois lotes têm o mesmo final
Lotes disponíveis: 9043890 (150.5t) e 8023890 (75.5t)

Ação do Operador:
  1. Seleciona produto ✓
  2. Clica em "Lote Utilizado (Saldo)"
  3. Digita: 3890
  4. Sistema encontra DOIS lotes (mesma terminação)
  5. Campo fica amarelo
  6. Mostra: "⚠️ 2 lotes encontrados — seja mais específico"
  
Ação do Operador (corrigir):
  7. Digita mais um número: 90438 (ou 9043890 completo)
  8. Sistema encontra exatamente: 9043890
  9. Campo fica verde
  10. Mostra: "✓ Saldo: 150.500 t"

Resultado: Sistema ajuda a eliminar ambiguidade ✓
```

### Exemplo 3: Lote Bloqueado
```
Situação: Tentando usar um lote que está em análise
Lote: 8023890 (Status: "EM ANALISE" — bloqueado)

Ação do Operador:
  1. Seleciona produto ✓
  2. Clica em "Lote Utilizado (Saldo)"
  3. Digita: 3890
  4. Sistema procura...
  5. Encontra outro lote: 9043890
  6. Lote 8023890 é IGNORADO (está bloqueado)
  7. Campo fica verde
  8. Mostra: "✓ Saldo: 150.500 t" (do lote 9043890)

Resultado: Sistema protege contra lotes inválidos ✓
```

---

## ⚡ Dicas Rápidas

### Dica 1: Use Sempre 4 Dígitos
```
✓ Mais rápido que digitar tudo
✓ Geralmente encontra exatamente o que quer
✓ Funciona 90% das vezes com sufixo simples
```

### Dica 2: Se Não Encontrar, Tente Mais Dígitos
```
Situação: "⚠️ 3 lotes encontrados"
Solução: Adicione mais números (ex: 90438 ao invés de 3890)
Resultado: Sistema reduz as opções até encontrar 1 único
```

### Dica 3: Use o Dropdown para Visualizar Opções
```
Quando: Tem muitos lotes e quer ver todos disponíveis
Como: Clique no campo e veja a lista completa
Resultado: Pode selecionar direto sem digitar
```

### Dica 4: O Saldo Aparece Automaticamente
```
Quando você encontra um lote:
  ✓ Número completo é preenchido
  ✓ Saldo disponível é mostrado
  ✓ Tudo calculado automaticamente
Não precisa fazer nada além de digitar os números
```

---

## 🚫 Erros Comuns

### Erro 1: Campo fica vermelho
```
❌ "Lote não encontrado ou indisponível"

Causa Possível:
  • Digitou número errado
  • Lote está bloqueado (em análise, amostra, reprovado)
  • Lote não existe para este produto

Solução:
  1. Verifique o número no documento
  2. Tente selecionar outro lote
  3. Converse com o supervisor
```

### Erro 2: Campo fica amarelo
```
⚠️ "3 lotes encontrados — seja mais específico"

Causa:
  • Vários lotes terminam com esses números

Solução:
  1. Procure o lote específico no documento
  2. Digite mais números (mais específico)
  3. Selecione diretamente do dropdown
```

### Erro 3: Campo está desabilitado (cinzento)
```
❌ Não consigo digitar

Causa:
  • Nenhum produto foi selecionado
  • Não há lotes disponíveis para o produto

Solução:
  1. Volte para o campo "Produto"
  2. Selecione um produto válido
  3. O campo "Lote" será habilitado automaticamente
```

---

## 📱 Em Celular/Tablet?

O sistema funciona igual no celular, apenas com pequenas diferenças:

### Mobile
```
✓ Teclado virtual aparece automaticamente ao clicar
✓ Toque para abrir o dropdown
✓ Sugestões aparecem enquanto você digita
✓ Mesmas cores (verde, amarelo, vermelho)
```

### Dica Mobile
```
• Use os 4 últimos dígitos para evitar muito teclado
• Teclado numérico aparece automaticamente (mais rápido)
• Dedique um dedo à digitação enquanto segura o tablet
```

---

## ✅ Checklist Antes de Enviar

Antes de enviar o carregamento:

- [ ] Produto está selecionado?
- [ ] Campo de lote está com cor verde?
- [ ] Saldo está sendo exibido?
- [ ] Quantidade de carregamento foi preenchida?
- [ ] Avarias (se houver) foram preenchidas?

Se tudo está verde ✅, você está pronto para enviar!

---

## 📞 Suporte Rápido

### Se o Lote Não Aparecer
```
1. Verifique o número no documento
2. Tente digitar número completo
3. Tente selecionar do dropdown
4. Se ainda não aparecer, verifique com o supervisor:
   - Lote está no estoque?
   - Lote está bloqueado (em análise)?
   - É o lote correto?
```

### Se o Campo Ficar Congelado
```
1. Pressione Ctrl+F5 (reload forçado) ou Cmd+Shift+R (Mac)
2. Recarregue a página
3. Tente novamente
```

### Se a Busca Estiver Lenta
```
1. Aguarde alguns segundos (está processando)
2. Nem sempre há muitos lotes, pode ser normal
3. Se muito lento, contate o supervisor (possível problema de conexão)
```

---

## 🎯 Workflow Recomendado

```
1. CARREGAMENTO INICIADO
   └─ Você tem documento com número do lote

2. SELECIONE O PRODUTO
   └─ Campo "Produto" = "NPK 10-10-10" (ex)

3. BUSQUE O LOTE (4 dígitos finais)
   └─ Campo "Lote" = "3890" (ex)
   └─ Sistema encontra automaticamente

4. CONFIRME O SALDO
   └─ Verifique se está verde ✅
   └─ Verifique se o saldo está correto

5. PREENCHA A QUANTIDADE
   └─ Campo "Carregado (t)" = "150.000" (ex)

6. PREENCHA AVARIAS (se houver)
   └─ Campo "Avaria (t)" = "0.250" (ex)
   └─ Campo "Motivo" = "Rasgo na embalagem" (ex)

7. ENVIE OS DADOS
   └─ Clique em "Enviar Carregamento"
   └─ Aguarde confirmação
```

---

## 💻 Compatibilidade

A busca de lotes funciona em:
```
✓ Chrome / Edge (Microsoft)
✓ Firefox
✓ Safari (Mac/iPhone)
✓ Navegadores antigos
✓ Celular
✓ Tablet
✓ Desktop
✓ Com ou sem internet (cache local)
```

---

## 📋 Resumo

**Benefícios**:
- ✅ Mais rápido (4 dígitos vs número completo)
- ✅ Menos erro (busca inteligente)
- ✅ Interface clara (cores visuais)
- ✅ Automático (encontra e preenche)

**Compatibilidade**:
- ✅ Mantém funcionalidades antigas
- ✅ Valida contra lotes bloqueados
- ✅ Calcula saldo corretamente

**Testes**:
- ✅ Funciona em desktop
- ✅ Funciona em mobile
- ✅ Sem quebra de funcionalidades

---

**Guia Completo**: ✅  
**Pronto para Uso**: ✅  
**Data**: 2026-04-16
