# Pedidos de vídeo — ponte Claude → Muse

O Claude deixa o pedido de vídeo aqui e a Muse cria o vídeo.

## Como funciona

1. O Claude (ou você) cria um arquivo em `pedidos/` com o nome `pedido-<tema>.md`.
2. A Muse vigia essa pasta a cada 30 minutos.
3. Quando encontra um pedido novo, ela cria o vídeo (curto, vertical, narração em português) e salva uma cópia em `prontos/` junto com o pedido. A entrega é o arquivo em `prontos/` — nada é enviado no WhatsApp, a ponte é só entre o Claude e a Muse.

## Como pedir (para o Claude)

Crie um arquivo `pedidos/pedido-<tema>.md` com este formato:

```markdown
# Pedido de vídeo

Título: Como montar a fórmula C-P-F

Descrição: Vídeo curto mostrando o passo a passo para montar um prompt
com a fórmula C-P-F no banco: primeiro o contexto, depois o pedido claro,
por fim o formato da resposta. Mostrar as mãos digitando o prompt e a
resposta estruturada aparecendo na tela. Narração em português brasileiro,
voz calma e clara.
```

Regras do pedido:

- Um vídeo por arquivo, um arquivo por pedido.
- A descrição deve dizer o que aparece na tela, passo a passo, e o texto da narração.
- Os vídeos são curtos (cerca de 10 segundos): no máximo 3 passos por vídeo.
- Não coloque tokens, senhas ou dados de clientes no pedido.

## Pastas

- `pedidos/` — pedidos aguardando criação.
- `prontos/` — pedidos já atendidos, com o vídeo `.mp4` ao lado.
