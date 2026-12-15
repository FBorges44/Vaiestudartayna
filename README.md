# taynavaiestudar

Sistema de organização de estudos de Fisioterapia em HTML, CSS e JavaScript (um único arquivo: `index.html`).

## O que faz

- **Dois modos de rotina:** Férias e Aulas integrais, cada um com datas e horários livres por dia da semana.
- **Matérias com pesos:** peso 1 a 5 por matéria e 1 a 3 por tópico/subtópico. Quanto maior o peso, mais sessões no plano.
- **Importação de PDF, DOCX e TXT:** extrai tópicos e subtópicos (títulos, numeração, listas) para revisar antes de importar.
- **Plano automático:** sessões distribuídas pelos pesos, com revisões espaçadas (1, 7 e 30 dias) e botão para reorganizar atrasos.
- **Visões:** Hoje, Semana, Matérias e pesos, Importar, Rotina.
- **Exportação:** plano em PDF e backup em JSON.

## Plano ENARE Fisioterapia

Na pasta `enare/` está o cronograma de 8 semanas reorganizado por matéria, com pesos baseados na prova do ENARE 2026/2027 (FGV: 20 questões gerais + 80 específicas). Para usar: botão **Carregar edital ENARE (Fisioterapia)** na aba Matérias, ou envie `ENARE-Fisioterapia-taynavaiestudar.pdf` (ou o `.txt`) na aba Importar.

## Como usar

Abra o `index.html` no navegador ou ative o GitHub Pages (Settings → Pages → branch `main`).

Fora do Claude, os dados ficam salvos no navegador (localStorage); use o backup para levar para outro aparelho. O botão “Organizar com IA” só aparece quando a página é aberta como artefato no Claude.

Formato do campo de importação:

```
# Matéria [peso 1–5]
Tópico [peso 1–3]
  - Subtópico [peso 1–3]
```

Bibliotecas carregadas sob demanda pelo cdnjs: pdf.js 3.11.174, mammoth 1.6.0, jsPDF 2.5.1.
