# 🧮 Exercício 01 – Sistema de Notas

## 📌 Objetivo

Implementar um sistema simples de cálculo de média aplicando conceitos de:

- Validação e Verificação (V&V)
- Testes Unitários
- Testes Positivos e Negativos
- Tratamento de exceções
- Fundamentos de Erro, Defeito e Falha

---

## 🧠 Conceitos Aplicados da Aula 01

✔ Erro, Defeito e Falha  
✔ Teste Funcional  
✔ Teste de Unidade  
✔ Teste Positivo  
✔ Teste Negativo  
✔ Verificação e Validação  

---

## ⚙️ Funcionalidades

- Validação de nota (0 a 10)
- Separação de notas válidas e inválidas
- Lançamento de exceção para lista vazia
- Cálculo da média apenas das notas válidas

---

## 🧪 Estratégia de Testes

Tipo de Teste: Unidade  
Técnica: Caixa-Branca  
Critério: Cobertura de Fluxo (if/else)

### Casos de Teste

✔ Lista válida  
✔ Lista vazia  
✔ Todas notas inválidas  
✔ Mistura de válidas e inválidas  

---

## ▶️ Como Executar

Instalar dependências:

```bash
pip install -r requirements.txt

pytest

