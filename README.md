# Painel de Alertas CEMOA

Painel de alertas da Defesa Civil do Amazonas, em um único arquivo HTML (`index.html`), com mapa interativo e classificação de alertas.

> A plataforma completa e atual, com todos os módulos, está em [cemoa-centro-operacoes](https://github.com/jacaunaigor-ig/cemoa-centro-operacoes). Este repositório guarda a versão do painel em HTML único.

## Tecnologias

- HTML, CSS e JavaScript, sem etapa de compilação
- [Leaflet](https://leafletjs.com/) 1.9.4 para o mapa
- [Supabase](https://supabase.com/) (supabase-js 2) para persistência e autenticação

## Como abrir

Abra `index.html` no navegador, ou sirva a pasta com qualquer servidor estático:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Observações

- A chave que aparece no código é a chave pública (`anon`) do Supabase, própria para uso no navegador. A proteção dos dados depende das políticas de acesso (RLS) do projeto no Supabase.
- Os alertas exibidos não substituem os avisos oficiais da Defesa Civil, do CEMADEN e do INMET.

## Autor

Igor Jacaúna, geólogo. [LinkedIn](https://www.linkedin.com/in/igor-jacauna)
