# Nexus BWM — Best Worst Method

Este repositório é o módulo independente do ecossistema **NEXUS MCDM**, configurado para operar exclusivamente com o método **BWM (Best Worst Method)**.

---

## 🎨 Identidade Visual e Branding
- **Nome Oficial:** Nexus BWM
- **Cores Oficiais:** Coral (`#F43F5E`) e Slate (`#64748B`)
- **Conceito Visual:** Dois vetores direcionais apontando para polos opostos (Melhor e Pior critério).
- **Copyright:** Direitos Reservados © 2026 NEXUS-MCDM.

---

## 🌟 Recursos e Matemática

- **Comparações Reduzidas:** Reduz as comparações par a par de $n(n-1)/2$ (do AHP) para apenas $2n-3$, avaliando a importância relativa do Melhor Critério (Best) para todos os outros, e de todos os outros para o Pior Critério (Worst).
- **Programação Linear Minimax:** Resolve a inconsistência $\xi^*$ minimizando o desvio máximo absoluto entre as relações de peso e as comparações físicas relatadas:
  - `Minimizar xi*` sujeito a restrições de consistência e pesos normalizados.
- **Relatório Técnico PDF:** Geração de PDF Report das otimizações.

---

## 🚀 Instalação e Execução
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
