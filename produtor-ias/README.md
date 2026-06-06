# Produtor(IA)s — Skills para Claude

Time de 19 co-produtoras especialistas em produção de eventos, da comunidade **Mulheres na Produção**.
Cada pasta `pp-...` contém um arquivo `SKILL.md` pronto para usar no Claude.

## Instalar no Claude Code (1 comando)
Cole no chat do Claude Code (troque SEU_USUARIO):

```
for s in briefing viabilidade proposta cronograma checklist fornecedor orcamento contratacao rider artistica palco camarim operacional montagem escala credenciamento financeiro email relatorio; do mkdir -p ~/.claude/skills/pp-$s && curl -fsSL "https://raw.githubusercontent.com/SEU_USUARIO/produtor-ias/main/pp-$s/SKILL.md" -o ~/.claude/skills/pp-$s/SKILL.md; done && echo "✅ 19 co-produtoras instaladas!"
```

Depois feche e reabra o Claude e digite `/`.

— Mulheres na Produção · Claude para Produzir
