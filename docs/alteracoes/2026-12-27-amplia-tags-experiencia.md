# Amplia tags de tecnologia da experiência

- **Data:** 2026-12-27
- **Tipo:** style
- **Branch:** main

## Motivo
Aumentar o fundo e o arredondamento das tags de tecnologias usadas na seção Experiência.

## O que foi alterado
- `style.css`: regra `.timeline-tech` — marcador `INICIO DA MODIFICACAO: AJUSTA ESPACAMENTO DAS TAGS DE TECNOLOGIA`.
- Padding ajustado para `0.2rem 0.7rem` e `border-radius: 999px` aplicado às tags.

Localizar no código: `grep -rn "27/12/2026 - INICIO DA MODIFICACAO: AJUSTA ESPACAMENTO DAS TAGS DE TECNOLOGIA" .`

## Impacto e riscos
Alteração visual limitada às tags de tecnologia da seção Experiência. Nenhum comportamento ou conteúdo foi alterado.

## Verificação feita pelo Claude
- Diagnóstico de CSS: nenhum erro encontrado.
- Validação no navegador: padding aplicado como `5.6px 11.2px`, raio `999px`, sem rolagem horizontal.
- Não foram executados testes automatizados.

## Banco de dados (executar manualmente)
Sem alterações de banco.

## Cenários de teste manual

**Ambiente:** navegador local ou site publicado  
**Pré-requisitos gerais:** abrir o portfólio em desktop e mobile.

| ID | Prioridade | Tipo | Cenário |
|----|-----------|------|---------|
| CT-01 | Alta | Caminho feliz | Conferir o tamanho e arredondamento das tags |
| CT-02 | Média | Responsivo | Conferir as tags em tela estreita |

### CT-01 — Tags ampliadas
- **Pré-condições:** página carregada sem cache antigo.
- **Passos:**
  1. Role até a seção Experiência.
  2. Observe as tags de tecnologias dos cards.
- **Dados de teste:** PHP, SQL, JavaScript e demais tecnologias.
- **Resultado esperado:** o fundo das tags fica visivelmente maior e os cantos ficam totalmente arredondados.
- **Resultado obtido:**
- **Status:** ☐ Passou ☐ Falhou

### CT-02 — Responsivo
- **Pré-condições:** abrir o portfólio em viewport de 375 px.
- **Passos:**
  1. Role até a seção Experiência.
  2. Verifique todas as tags.
- **Dados de teste:** viewport 375 px.
- **Resultado esperado:** tags permanecem legíveis, sem cortar texto ou causar rolagem horizontal.
- **Resultado obtido:**
- **Status:** ☐ Passou ☐ Falhou

## Commit sugerido
Antes do commit: `git pull`.
Arquivos: `style.css`, `docs/alteracoes/2026-12-27-amplia-tags-experiencia.md`
Mensagem: `style: amplia tags de tecnologia da experiência`
