# Adiciona experiência profissional atual

- **Data:** 2026-12-27
- **Tipo:** feat
- **Branch:** main

## Motivo
Adicionar ao portfólio a experiência profissional atual como Desenvolvedor Full Stack na Opportunity, incluindo período, modalidade e principais tecnologias.

## O que foi alterado
- `index.html`: novo item na seção Experiência, antes das experiências anteriores — marcador `INICIO DA MODIFICACAO: ADICIONA EXPERIENCIA ATUAL NA TIMELINE`.
- O novo item apresenta cargo, status Atual, empresa Opportunity, período `Nov/2026 – Atual · Remoto · Internacional`, resumo das atividades e tecnologias PHP, SQL, JavaScript, HTML/CSS, Git, MadBuilder e Adianti.

Localizar no código: `grep -rn "27/12/2026 - INICIO DA MODIFICACAO" .`

## Impacto e riscos
A seção Experiência passa a mostrar quatro itens. O novo conteúdo é estático e não altera o comportamento de navegação, modal ou outras seções.

## Verificação feita pelo Claude
- Diagnóstico do HTML: nenhum erro encontrado.
- Validação no navegador: o novo cargo foi confirmado como primeiro item da timeline, com quatro experiências no total.
- Conferido: status Atual, empresa Opportunity, período, descrição e sete tecnologias.
- Não foram executados testes automatizados nem testes em ambiente publicado.

## Banco de dados (executar manualmente)
Sem alterações de banco.

## Cenários de teste manual

**Ambiente:** navegador local ou site publicado  
**Pré-requisitos gerais:** abrir o portfólio em uma janela desktop e outra janela móvel.

| ID | Prioridade | Tipo | Cenário |
|----|-----------|------|---------|
| CT-01 | Alta | Caminho feliz | Conferir o novo cargo atual na seção Experiência |
| CT-02 | Alta | Regressão | Conferir a ordem das experiências anteriores |
| CT-03 | Média | Responsivo | Conferir o novo card em telas estreitas |

### CT-01 — Novo cargo atual
- **Pré-condições:** página carregada sem cache antigo.
- **Passos:**
  1. Role até a seção Experiência.
  2. Observe o primeiro card da timeline.
- **Dados de teste:** Desenvolvedor Full Stack, Opportunity, Nov/2026 – Atual · Remoto · Internacional.
- **Resultado esperado:** o primeiro card deve mostrar cargo, status Atual, empresa, período e as tecnologias PHP, SQL, JavaScript, HTML/CSS, Git, MadBuilder e Adianti.
- **Resultado obtido:**
- **Status:** ☐ Passou ☐ Falhou

### CT-02 — Ordem das experiências anteriores
- **Pré-condições:** seção Experiência visível.
- **Passos:**
  1. Compare os cards abaixo do novo item.
  2. Confirme que Técnico de suporte de informática, Estagiário e Bolsista PIBID continuam presentes.
- **Dados de teste:** não aplicável.
- **Resultado esperado:** os três cards anteriores continuam na mesma ordem e com seus textos originais.
- **Resultado obtido:**
- **Status:** ☐ Passou ☐ Falhou

### CT-03 — Responsivo
- **Pré-condições:** abrir o portfólio em viewport de 375 px ou equivalente.
- **Passos:**
  1. Role até Experiência.
  2. Verifique o novo card e a linha da timeline.
  3. Aumente a largura para desktop.
- **Dados de teste:** viewport 375 px e desktop.
- **Resultado esperado:** o card fica legível, sem cortar texto ou causar rolagem horizontal; a linha permanece à esquerda e o conteúdo aparece à direita dela.
- **Resultado obtido:**
- **Status:** ☐ Passou ☐ Falhou

## Commit sugerido
Antes do commit: `git pull`.
Arquivos: `index.html`, `docs/alteracoes/2026-12-27-adiciona-experiencia-atual.md`
Mensagem: `feat: adiciona experiência profissional atual`
