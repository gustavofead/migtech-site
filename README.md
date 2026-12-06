# MigTech · site institucional

Site estático (HTML, CSS e JavaScript puros), sem etapa de build.

- `index.html`: estrutura e textos
- `estilo.css`: visual (paleta, tipografia, responsivo)
- `app.js`: vídeo do hero tocado pela rolagem, menu, animações de entrada e links do WhatsApp
- `config.js`: número/mensagem do WhatsApp e configuração dos quadros do vídeo
- `assets/frames/`: 160 quadros do vídeo de abertura (desktop e mobile)

## Rodar localmente

```
python -m http.server 8080
```

Abra http://localhost:8080.

## Publicar na Vercel

Importe este repositório na Vercel com o preset **Other**, sem comando de build e com a pasta de saída na raiz (`./`). Cada push na branch `main` gera um novo deploy.
