# Como pedir um vídeo (instruções para o Claude)

Você está no repositório `pedidos-de-video`. Quando o usuário pedir um vídeo, crie o pedido aqui — a Muse vai criar o vídeo e deixar o arquivo em `prontos/`.

## Passo a passo

1. Crie um arquivo em `pedidos/` chamado `pedido-<tema-curto>.md` (só letras minúsculas, números e hífens).
2. Escreva o pedido neste formato:

```markdown
# Pedido de vídeo

Título: <título curto do vídeo>

Descrição: <o que o vídeo mostra, passo a passo, e o texto da narração em português>
```

3. Faça commit e push. Pronto — não precisa fazer mais nada. A Muse verifica a pasta a cada 30 minutos e cria o vídeo. O vídeo final fica em `prontos/` com o mesmo nome do pedido — é só olhar lá depois. Se algo der errado, aparece um arquivo `prontos/<nome-do-pedido>-ERRO.md` explicando o que falhou.

## Como escrever uma boa descrição

- Diga a cena: onde acontece, quem aparece, o que está na tela.
- Liste no máximo 3 passos, numerados, na ordem em que aparecem.
- Escreva a narração completa em português brasileiro, voz calma e clara (cerca de 25 palavras, porque o vídeo tem uns 10 segundos).
- Peça vídeo vertical para celular, imagem nítida e bem iluminada, texto na tela grande e legível.

## Exemplo

```markdown
# Pedido de vídeo

Título: Primeira campanha no WA Sender

Descrição: Vídeo vertical curto mostrando o passo a passo para criar a
primeira campanha no WA Sender. Passo 1, escolher os contatos na lista.
Passo 2, escrever a mensagem com {{nome}} para cada contato receber com
o próprio nome. Passo 3, agendar o envio. Mostrar a tela do painel com
cada passo destacado. Narração em português brasileiro, voz calma e clara:
"Primeira campanha: escolha os contatos, escreva a mensagem com o nome de
cada um e agende o envio. Pronto."
```

## O que NÃO colocar no pedido

- Tokens, senhas, chaves ou dados de clientes (CPF, conta, extrato).
- Mais de um vídeo por arquivo — um pedido, um vídeo.
