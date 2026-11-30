# Instagram da Novy Tech · publicação

Repositório privado com os posts prontos do @novytech.dev. Uma pasta por post; o **Gomez** (bot
do Instagram, desde 30/11/2026; antes era a Mary) lê daqui e publica no horário. As artes e as
legendas são feitas no projeto Novy Prospeccao, com o Claude (posts da agenda e carrosséis feitos
a partir dos roteiros do Lucas), e aprovadas pelo Lucas antes de ficarem prontas.

## Quem faz o quê

| Quem | O quê |
|---|---|
| Lucas e Claude | Criam a pasta do post (artes, `legenda.txt`, `meta.json`) com `status.txt` = `rascunho`. Depois do ok do Lucas nas artes, `status.txt` vira `pronto` |
| Gomez | Publica as pastas `pronto` no horário, marca `publicado` e grava `publicado.json` |

## Pastas

```
agenda/                     a agenda de cada semana (o que vai ao ar e quando)
posts/AAAA-MM-DD-HHMM/      um post: slide-01 ... slide-N (PNG ou JPEG), legenda.txt, meta.json, status.txt
```

- Nome da pasta: data e horário de Brasília em 24h, com zero à esquerda: `posts/2026-11-19-1230/`.
- `slide-01.png` a `slide-N.png` (posts da agenda) ou `slide-01.jpg` a `slide-N.jpg` (carrosséis
  dos roteiros): 1080×1350 (4:5), nesta ordem, todos na mesma extensão. Imagem única é só `slide-01`.
- `legenda.txt`: só a legenda, pronta para colar, com as 5 hashtags no fim.
- `meta.json`: `data`, `horario`, `timezone`, `formato` (`carrossel` ou `imagem_unica`), `slides`,
  `slug`, `titulo`, `origem` (`agenda`, `reserva`, `pesquisador-x` ou `roteiro`) e `alt` (um texto
  alternativo por slide, na ordem).
- `status.txt`, primeira linha:
  - `rascunho`: em produção ou esperando o ok do Lucas. **Não publicar.**
  - `pronto`: pode publicar no horário da pasta.
  - `publicado`: já foi ao ar. Não publicar de novo.
  - qualquer outro valor, arquivo faltando ou pasta incompleta: não está pronto.

## Rotina do Gomez

1. Antes de publicar: `git pull`.
2. Pastas de hoje com `status.txt` = `pronto`: no horário da pasta, publique
   - as imagens `slide-01` a `slide-N` (`.png` ou `.jpg`), nessa ordem, no formato original 4:5 (sem corte, sem filtro);
   - o texto de `legenda.txt` exatamente como está;
   - o texto alternativo: `alt[0]` no slide 1, `alt[1]` no slide 2, e assim por diante.
3. Depois de publicar: `status.txt` = `publicado` e um `publicado.json` na mesma pasta:

   ```json
   {
     "status": "publicado",
     "publicado_em": "2026-11-19T12:31:00-03:00",
     "permalink": "https://www.instagram.com/p/XXXXXXXXXXX/",
     "ig_media_id": ""
   }
   ```

   Commit com a mensagem `Publicado: posts/AAAA-MM-DD-HHMM` e `git push`. Se o push for recusado,
   `git pull --rebase` e `git push` de novo.
4. Avise o Lucas: publicado (com o link) ou o problema.

## Regras

- Publique só pastas `pronto`. Não reescreva a legenda (nem para tirar ou pôr hashtag ou emoji), não
  acrescente preço nem marcação de perfil, não troque nem gere arte.
- **Pastas de antes de 30/11/2026 eram da Mary: não publique nenhuma**, mesmo com `pronto`.
- Imagem que falta ou não abre, ou pasta incompleta: não publique e avise o Lucas.
- Post de um horário que já passou e não foi publicado: não publique sozinho, pergunte ao Lucas.
- Mexa só em `status.txt` e `publicado.json` das pastas que você publicou. O resto do repositório
  é do Lucas e do Claude.

## Pautas novas

Para sugerir posts fora da agenda, abra uma issue com o modelo **Pauta de post do Instagram**
(rótulo `pauta-instagram`), uma por post. A agenda da semana vai em `agenda/`.
