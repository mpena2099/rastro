# Changelog

Formato baseado no [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).
Versões no [versionamento semântico](https://semver.org/lang/pt-BR/): release com recurso novo sobe o número do meio (`v0.2.0`), release só com correções sobe o último (`v0.1.1`). A tag e `version` no `pyproject.toml` mudam juntas.

## [Não lançado]

## [0.1.0] - 2026-12-11

Primeira versão da ferramenta: o pipeline, o app de revisão e o site.

### Adicionado

- Pipeline das fases 1 a 5: teste de sanidade, query ao CatWISE2020, filtro de qualidade, cross-match contra SIMBAD e listas de anãs, e triagem assistida por LLM.
- App Streamlit de revisão visual (fase 6), com fila, imagens, animação por época, checklist, treino e busca no VizieR.
- Relatório dos confirmados (fase 7), pela linha de comando ou pelo app.
- Conferência "Pode enviar", resumo em inglês e acompanhamento do envio a um astrônomo.
- Treino com casos escolhidos parecidos com a fila em brilho e movimento sobre o erro.
- Demo online só com o treino.
- Site de documentação, iniciadores de clique duplo para Windows, macOS e Linux, e CI dos testes.
