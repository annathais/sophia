# Convite de 15 anos — como usar

## Arquivos
- `index.html` — o convite em si (vídeo + informações da festa)
- `gerar-links.html` — ferramenta para gerar o link personalizado de cada convidado
- `video.mp4` e `sofia.jpg` — mídias usadas no convite

## Antes de publicar
O número de WhatsApp já está configurado (+55 93 9125-6955). Se precisar trocar, abra
`index.html`, procure o bloco `CONFIG` no final do arquivo (dentro de `<script>`):

```js
const CONFIG = {
  whatsappNumber: "5593912565955",   // +55 93 9125-6955 — troque se precisar
  hostFirstName: "Sophia",
  fallbackGuestName: "Você",
  revealStart: 5.4,   // segundo do vídeo em que o papel começa a sair do envelope
  revealFull: 9.6      // segundo em que o papel ocupa a tela cheia
};
```

O convite (nome do convidado, mensagem, data, horário, endereço e presentes) começa
pequeno e cresce em sincronia com o papel saindo do envelope no vídeo, até ocupar a
tela cheia por volta do segundo 9.6. Se ajustar ou trocar o vídeo, é só mudar
`revealStart`/`revealFull` para os novos tempos.

O número de WhatsApp deve ter só dígitos, com código do país + DDD, exemplo: `5593912345678`.

## Como funciona a personalização
O nome do convidado vem da própria URL, sem precisar de banco de dados:

```
index.html?nome=Maria%20Silva
```

Quem abrir esse link vê "Maria Silva" no convite, e o botão de confirmar
presença já manda uma mensagem de WhatsApp identificando quem confirmou.

## Gerando os links de cada convidado
1. Coloque os 3 arquivos (`index.html`, `gerar-links.html`, `video.mp4`, `sofia.jpg`) na mesma pasta, em qualquer serviço de hospedagem (veja abaixo).
2. Abra `gerar-links.html` no navegador.
3. Cole um nome de convidado por linha.
4. Clique em "Gerar links" e copie o link de cada pessoa.
5. Envie o link individual para cada convidado (por WhatsApp, por exemplo).

## Onde hospedar (gratuito)
Qualquer um destes funciona bem, bastando subir a pasta inteira:
- Netlify Drop (netlify.com/drop) — arrasta a pasta e já sai um link
- GitHub Pages
- Vercel

Depois de hospedado, o link de cada convidado será algo como:
```
https://seu-site.netlify.app/index.html?nome=Maria%20Silva
```

## Personalizações fáceis
- Texto do convite, data e endereço: editar diretamente dentro do `<div class="invite-overlay">` em `index.html`.
- Cores: variáveis no topo do `<style>` (`--plum-deep`, `--lilac`, `--gold`, etc.), já ajustadas ao tom lilás/dourado do vídeo.
- Nome da aniversariante ("Sophia", em destaque logo abaixo da foto) e assinatura no rodapé: ambos dentro de `<div class="invite-overlay">`.
- Lista de opções de presente: dentro de `<ul class="gift-list">`.
