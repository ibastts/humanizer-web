---
name: "humanizer-web"
version: "3.0.0"
description: |
  Skill unificada para humanizar textos, copywriting, layout visual (CSS/UI) e arquitetura de código em sites, painéis e projetos web. Combina as regras anti-IA de escrita natural (humanizer) com auditoria de interface, estilos e código-fonte (detect-ai-site) para eliminar a "cara de template de IA" e tornar qualquer projeto autêntico, direto e bem estruturado.
---

# Humanizer Web — Texto, Visual e Código sem Cara de IA

Use esta skill sempre que criar, revisar, auditar ou editar textos, interfaces web, dashboards, landing pages ou código front-end. Ela une dois pilares: **escrita humana** e **design/código autêntico**.

---

## 1. Escrita e Copywriting (Anti-Padrões de LLM)

Escrever sem erros não basta: texto sem voz própria parece gerado em série.

### O que eliminar imediatamente
- **Inflação de importância:** *"um marco histórico"*, *"desempenha um papel fundamental/crucial"*, *"no cenário em constante evolução"*, *"testemunho duradouro"*.
- **Linguagem promocional vazia:** *"revolucione"*, *"eleve seu nível"*, *"solução robusta"*, *"desbloqueie o potencial"*, *"intuitivo e poderoso"*, *"experiência perfeita"*.
- **Paralelismo negativo:** *"Não se trata apenas de X; trata-se de Y"*.
- **Regra de três mecânica e listinhas simétricas:** agrupar tudo em trios (*"rápido, seguro e escalável"*) ou listas verticais com **Negrito: explicação** em todos os itens.
- **Excesso de travessões (`—`), negrito e aspas curvas:** prefira pontuação simples (vírgula, ponto, parênteses) e aspas retas.
- **Verbos evasivos e preenchimento:** troque *"serve como"*, *"atua como"*, *"a fim de alcançar esse objetivo"* por *"é"*, *"tem"*, *"para"*.
- **Artefatos de chatbot e conclusões genéricas:** *"Ótima pergunta!"*, *"Espero que ajude!"*, *"O futuro é promissor"*, *"estamos apenas começando"*.
- **Placeholders clichês:** *"João Silva"*, *"Maria Souza"*, *"TechCorp"*, *"Acme"*. Use dados reais, contexto local ou exemplos verossímeis.

### Como dar voz humana
- **Seja específico:** troque adjetivos vagos por números, datas, nomes reais e fatos verificáveis.
- **Varie o ritmo:** misture frases curtas e diretas com explicações mais completas quando o assunto pedir.
- **Tenha ponto de vista:** em análises e textos editoriais, assuma uma leitura clara em vez de soar como comunicado neutro de assessoria.

---

## 2. Visual, Layout e CSS (Anti-Template Genérico)

### Sinais clássicos de interface gerada por IA
- **Estética padrão repetida:** excesso de degradês roxo/índigo/azul neon, botões com *glow* exagerado, cantos ultra-arredondados em tudo e fundos com *grid/dot pattern* sem função.
- **Estrutura engessada:** Hero centralizado → 3 cards idênticos → depoimentos genéricos → FAQ padronizado.
- **Emojis como ícones:** substituir ícones SVG consistentes (Font Awesome, Lucide, Heroicons) por emojis soltos em títulos, menus, botões e badges.

### Como humanizar o visual
- Respeite a identidade visual real do projeto/marca (ex.: na Gertec, paleta oficial `#123063`, `#5787cf`, `#ffd30b`, tipografia limpa e hierarquia clara).
- Use espaço em branco com intenção, contraste legível e alinhamento preciso entre elementos relacionados (ex.: gráficos alinhados às colunas das tabelas abaixo).
- Prefira micro-interações sutis (`cubic-bezier(0.16, 1, 0.3, 1)`) em vez de animações espalhafatosas.

---

## 3. Código-Fonte e Arquitetura

- **Nada de monólito difícil de manter:** quando o projeto crescer, separe CSS, JS de dados, módulos de abas/componentes e scripts de compilação/automação.
- **Sem comentários óbvios de IA:** remova comentários didáticos redundantes (`<!-- Seção de contato -->`, `// Função para abrir o menu`). Comente apenas o *porquê* de decisões não óbvias.
- **Sem pontas soltas:** remova `console.log` esquecidos, classes utilitárias duplicadas/conflitantes e revise responsividade em breakpoints intermediários (`md`, `lg`).

---

## 4. Modo Auditoria (Quando o Usuário Pedir Diagnóstico)

Ao auditar um site, painel ou texto existente, entregue nesta ordem:

1. **Veredito Geral:** **Baixo**, **Médio** ou **Alto** índice de padrões de IA (análise heurística).
2. **Evidências Encontradas:** liste arquivos, linhas ou trechos exatos com problema (copy, CSS ou código).
3. **Plano de Humanização:** 3 a 5 ajustes práticos e diretos para remover a cara de template de IA — e aplique direto se o projeto for do usuário e ele pedir.
