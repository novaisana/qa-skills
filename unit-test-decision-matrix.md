# unit-test-decision-matrix


## QUICK DECISION GUIDE
  
 *  Unit Test SE:
 * - [ ] Função tem IF/ELSE ou SWITCH
 * - [ ] Função faz cálculos matemáticos
 * - [ ] Função valida dados (CPF, email, etc)
 * - [ ] Função formata strings/datas/números
 * - [ ] Função gera dados de teste
 * - [ ] Função tem lógica de negócio
 * - [ ] Função é reutilizada (DRY)
 * 
 *  NÃO Unit Test SE:
 * - [ ] Apenas chama APIs do Playwright
 * - [ ] Apenas define locators
 * - [ ] Apenas organiza ações em sequência
 * - [ ] Função é trivial (getter/setter simples)
 */

## ⚠️ DECISÃO CONTEXTUAL

### Extrair e Testar SE:

| Situação | Decisão |
|----------|---------|
| Page Object com cálculo dentro | ✅ Extrair cálculo para helper e testar |
| Fixture com lógica complexa | ✅ Extrair lógica e testar separadamente |
| Utility com Playwright inside | ❌ Testar via E2E, não unit test |
| Helper que usa filesystem/network | ⚠️ Considerar integration test |

---

## 🔍 Checklist de Decisão Rápida

```typescript
// Para cada função, pergunte:

1. [ ] Tem IF/ELSE ou SWITCH? 
2. [ ] Tem loops complexos (while, for com lógica)?
3. [ ] Faz cálculos matemáticos?
4. [ ] Valida formatos (email, CPF, phone)?
5. [ ] Transforma/formata dados?
6. [ ] Tem edge cases conhecidos?
7. [ ] É reutilizada em 3+ lugares?
8. [ ] Pode falhar de formas não óbvias?

SE 5+ SIM → Unit Test é ESSENCIAL
SE 3-4 SIM → Recomendado
SE 0-2 SIM → Provavelmente não precisa
```

---

## 📊 Matriz de Priorização

### Alta Prioridade (Testar Primeiro)

```typescript
// 1. Validadores críticos de negócio
BrazilianValidators.isValidCPF()      // ⭐⭐⭐⭐⭐
EmailValidator.isValid()               // ⭐⭐⭐⭐⭐

// 2. Cálculos financeiros
CartCalculator.calculateTotal()        // ⭐⭐⭐⭐⭐
PriceCalculator.applyDiscount()        // ⭐⭐⭐⭐⭐

// 3. Transformações de dados
DataTransformer.normalize()            // ⭐⭐⭐⭐
JSONParser.parse()                     // ⭐⭐⭐⭐
```

### Média Prioridade (Testar Se Tiver Tempo)

```typescript
// 1. Formatadores simples
DateFormatter.format()                 // ⭐⭐⭐
StringFormatter.capitalize()           // ⭐⭐⭐

// 2. Geradores básicos
RandomGenerator.generateString()       // ⭐⭐⭐
IDGenerator.generate()                 // ⭐⭐⭐
```

### Baixa Prioridade (Opcional)

```typescript
// 1. Utilities muito simples
StringUtils.isEmpty()                  // ⭐⭐
ArrayUtils.first()                     // ⭐⭐

// 2. Constants e Enums
// Geralmente não precisa testar
```

---

## 🎨 Templates de Teste por Tipo

### Template: Validador

```typescript
describe('MyValidator', () => {
  describe('isValid', () => {
    it('should accept valid input')
    it('should reject invalid format')
    it('should reject empty input')
    it('should handle null/undefined')
    it('should handle edge cases')
  });
});
```

### Template: Calculador

```typescript
describe('MyCalculator', () => {
  describe('calculate', () => {
    it('should calculate correctly for normal values')
    it('should handle zero')
    it('should handle negative numbers')
    it('should handle decimal precision')
    it('should handle very large numbers')
    it('should handle boundary values')
  });
});
```

### Template: Formatador

```typescript
describe('MyFormatter', () => {
  describe('format', () => {
    it('should format correctly')
    it('should handle already formatted input')
    it('should throw on invalid input')
    it('should preserve valid characters')
    it('should remove invalid characters')
  });
});
```

### Template: Gerador

```typescript
describe('MyGenerator', () => {
  describe('generate', () => {
    it('should generate valid format')
    it('should generate unique values')
    it('should handle custom parameters')
    it('should respect constraints')
    it('should be deterministic when seeded')
  });
});
```

---

## 🚀 ROI de Unit Testing

### Alto ROI (Vale Muito a Pena)

```
✅ Validadores de CPF/CNPJ
   - Bugs são caros (dados inválidos em produção)
   - Testes rápidos (<1ms)
   - Evita regressões

✅ Cálculos de preço/desconto
   - Bugs custam dinheiro real
   - Muitos edge cases
   - Fácil de testar

✅ Formatadores de dados críticos
   - Bugs afetam UX
   - Rápido de testar
   - Muitas variações
```

### Baixo ROI (Não Compensa)

```
❌ Page Objects simples
   - E2E já cobre
   - Testes lentos
   - Duplicação de esforço

❌ Wrappers do Playwright
   - Já testado pelo framework
   - Sem valor adicional
   - Manutenção extra
```

---

## 💡 Regras de Ouro

1. **"Pode testar sem abrir browser?"** → Unit Test
2. **"Tem lógica que pode quebrar?"** → Unit Test
3. **"Apenas chama API do Playwright?"** → Não precisa
4. **"É crítico para o negócio?"** → Unit Test SEMPRE
5. **"Tem mais de 3 IFs?"** → Provavelmente precisa

---

## 📈 Métricas de Qualidade

### Bons Indicadores

- ✅ Coverage de helpers: 80%+
- ✅ Coverage de validators: 95%+
- ✅ Coverage de calculators: 90%+
- ✅ Tempo de execução: <100ms total
- ✅ Testes independentes (podem rodar em paralelo)

### Sinais de Alerta

- 🚨 Coverage < 60% em validators
- 🚨 Testes > 1s cada
- 🚨 Testes dependentes (ordem importa)
- 🚨 Muitos `it.skip` ou `it.todo`
- 🚨 Testes flakey (às vezes passam/falham)

---

## 🎯 Action Items

### Começando do Zero

1. **Identifique** helpers e utilities existentes
2. **Classifique** por prioridade (alta/média/baixa)
3. **Comece** pelos validadores e calculadores
4. **Expand** para formatadores e geradores
5. **Monitor** coverage e qualidade

### Já Tem Código Legacy

1. **Audite** código existente
2. **Extraia** lógica dos Page Objects
3. **Refatore** para helpers testáveis
4. **Teste** incrementalmente
5. **Documente** padrões para o time

---

## 🔄 Workflow Recomendado

```
1. Escrever Helper
   ↓
2. Aplicar Checklist
   ↓
3a. SE precisa Unit Test → Escrever testes
3b. SE não precisa → Apenas E2E
   ↓
4. Usar no E2E Test
   ↓
5. Refatorar conforme necessário
```

---

## ✨ Resumo Executivo

**UNIT TESTAR:**
- Validators, Calculators, Formatters
- Geradores de dados
- Transformadores de dados
- Qualquer lógica de negócio

**NÃO UNIT TESTAR:**
- Page Objects simples
- Locators
- Wrappers do Playwright
- Código trivial sem lógica

**REGRA DE OURO:**
> "Se tem lógica que pode quebrar de formas não óbvias,  
> e pode ser testado sem abrir um browser → Unit Test!"
