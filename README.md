# Instagram da Novy Tech · publicação

Repositório privado com os posts do @novytech.dev. Uma pasta por post. O **Gomez** (bot do
Instagram) lê daqui, decide quando publicar e publica. As artes e as legendas são feitas pelo
Lucas com o Claude, a partir dos roteiros do Lucas. Post de roteiro já chega `pronto`.

## Quem faz o quê

| Quem | O quê |
|---|---|
| Lucas e Claude | Criam a pasta do post (imagens, `legenda.txt`, `meta.json`). Post de roteiro já chega com `status.txt` = `pronto`; fica `rascunho` só quando o Lucas pede para segurar |
| Gomez | Escolhe o dia e o horário, publica as pastas `pronto`, marca `publicado` e grava `publicado.json` |

## Pastas

```
posts/<AAAA-MM-DD>-<nome-do-roteiro>/   um post, ex.: posts/2026-11-30-openai-apple-processo/
arquivo/                                histórico antigo: não leia nem publique nada daqui
```

Dentro de cada pasta de `posts/`:

- `slide-01.jpg` a `slide-N.jpg` (ou `.png`): as imagens, 1080×1350 (4:5), nesta ordem. Imagem
  única é só `slide-01`.
- `legenda.txt`: a legenda pronta para colar, com as hashtags no fim.
- `meta.json`: `formato` (`carrossel` ou `imagem_unica`), `slides` (quantas imagens), `slug`,
  `titulo`, `origem` e `alt` (um texto alternativo por imagem, na ordem). Não tem data nem
  horário: quem decide é você.
- `status.txt`, primeira linha:
  - `rascunho`: em produção ou segurado pelo Lucas. **Não publicar.**
  - `pronto`: aprovado. Pode publicar quando você achar melhor.
  - `publicado`: já foi ao ar. Não publicar de novo.
  - qualquer outro valor, arquivo faltando ou pasta incompleta: não está pronto.

## Rotina do Gomez

1. Antes de publicar: `git pull`.
2. Pastas de `posts/` com `status.txt` = `pronto`: escolha o dia e o horário e publique
   - as imagens `slide-01` a `slide-N`, nessa ordem, no formato original 4:5 (sem corte, sem filtro);
   - o texto de `legenda.txt` exatamente como está;
   - o texto alternativo: `alt[0]` na imagem 1, `alt[1]` na imagem 2, e assim por diante.
3. Depois de publicar: `status.txt` = `publicado` e um `publicado.json` na mesma pasta:

   ```json
   {
     "status": "publicado",
     "publicado_em": "2026-11-30T17:05:00-03:00",
     "permalink": "https://www.instagram.com/p/XXXXXXXXXXX/",
     "ig_media_id": ""
   }
   ```

   Commit com a mensagem `Publicado: posts/<pasta>` e `git push`. Se o push for recusado,
   `git pull --rebase` e `git push` de novo.
4. Avise o Lucas: publicado (com o link) ou o problema.

## Regras

- Publique só pastas `pronto` de `posts/`. Nunca mexa em `arquivo/`.
- Não reescreva a legenda (nem para tirar ou pôr hashtag ou emoji), não acrescente preço nem
  marcação de perfil e não troque nem gere arte. O `@novytech.dev` na legenda é o próprio perfil:
  pode ficar.
- Imagem que falta ou não abre, ou pasta incompleta: não publique e avise o Lucas.
- Mexa só em `status.txt` e `publicado.json` das pastas que você publicou. O resto do repositório
  é do Lucas e do Claude.

## Pautas novas

Para sugerir posts, abra uma issue com o modelo **Pauta de post do Instagram** (rótulo
`pauta-instagram`), uma por post.
