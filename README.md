# lead-comenta

[![lead-comenta: comentário vira guia](guia/assets/banner.jpg)](https://inematds.github.io/lead-comenta/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O lead-comenta cria a página do "guia grátis" que você promete quando diz "comenta PALAVRA que eu te mando". Serve para quem posta carrossel ou reel com esse convite e precisa ter o material pronto antes de publicar. Você dá a palavra, o tema e uma fonte (uma página ou um arquivo de texto); ele escreve um guia curto de 4 a 7 passos só com o que está na fonte, gera uma página no padrão INEMA e os textos prontos para responder o comentário, a mensagem direta e o story. Precisa de Python 3 e do Claude Code; a publicação é pelo GitHub Pages.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/lead-comenta/guia/**

## Usar

```bash
cd ~/projetos/lead-comenta
python3 lead.py nova AGENTE --tema "6 tarefas chatas que um agente faz" --fonte https://inematds.github.io/empresa-de-ia/guia/
python3 lead.py lista              # palavras e links
python3 lead.py resposta AGENTE    # textos prontos para responder
git add -A && git commit -m "guia AGENTE" && git push   # a página vai ao ar
```

Página: `https://inematds.github.io/lead-comenta/paginas/<palavra>/` · exemplo: [AGENTE](https://inematds.github.io/lead-comenta/paginas/agente/).

## Quanto custa

O guia e o kit são gratuitos. Você precisa ter um plano pago do Claude (Pro ou acima): confira o preço no site oficial. O kit não usa chave de API e não cobra por guia; cada um gasta um pouco do limite do seu plano. A página fica no ar pelo GitHub Pages, grátis.

- **🧠 IA:** O Claude Code escreve o guia de 4 a 7 passos a partir da sua fonte. É um pedido por guia e gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** O Python lê a fonte, monta a página, prepara as respostas e guarda a lista de palavras. Não gasta IA.
- **🔌 Serviço externo:** Nenhuma API de IA paga por uso. O GitHub Pages publica a página, grátis. O envio automático no direct não está ligado.

## O que vem no kit

Este kit serve para deixar pronto, antes do post, o guia grátis que você promete a quem comenta a palavra, junto com os textos para responder. Para isso, você recebe:

**As peças principais**

- **[Criador do guia](lead.py)**: lê a sua fonte (página na internet ou arquivo de texto) e pede ao Claude um guia de 4 a 7 passos só com o que está nela.
- **[Página do guia](paginas/agente/index.html)**: mostra os passos, um cuidado e botões de copiar; se houver link do material completo, inclui um botão para ele.
- **[Respostas prontas](paginas/agente/respostas.md)**: traz três textos para copiar: a resposta ao comentário, a mensagem direta com o link e o texto do story.
- **[Lista de palavras](palavras.json)**: guarda cada palavra já criada, com o link, o tema, a fonte e a data.

**O que vem junto**

- **[Instruções para a sua IA](SKILL.md)**: ensina o Claude Code a conferir a fonte, gerar o guia, revisar os passos e pedir o seu OK antes de publicar.
- **[Exemplo pronto: AGENTE](paginas/agente)**: mostra um guia real de 6 passos sobre o primeiro agente de IA (programa que faz tarefas) na empresa.
- **[Publicação automática](.github/workflows/pages.yml)**: põe as páginas no ar pelo GitHub Pages quando você envia a pasta ao GitHub, com o Pages ativado no seu repositório.
- **[Comparação de formas de envio](DECISAO-DM.md)**: compara responder à mão, usar ferramenta paga ou ligar o sistema oficial do Instagram; o kit não envia mensagens.

## O processo, do início ao fim

🧠 sessão com o Nei · ⚙️ script · 🤖 `claude -p` (assinatura)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Palavra + tema | vem do carrossel-inema, do r7ex ou do Nei | 🧠 |
| 2 | Fonte | página do inema.club/guia do projeto ou arquivo .md com o conteúdo | 🧠 |
| 3 | Guia | `lead.py nova PALAVRA --tema … --fonte …` → texto só da fonte | 🤖 |
| 4 | Página + respostas | `paginas/<palavra>/index.html` e `respostas.md`; registro em `palavras.json` | ⚙️ |
| 5 | Publicar | `git push` → GitHub Pages | ⚙️ |
| 6 | Responder quem comentou | à mão com `respostas.md` (envio automático: ver `DECISAO-DM.md`) | 🧠 |

## Limites

- Não envia mensagens: ver `DECISAO-DM.md`.
- O guia sai só do que está na fonte; fonte pobre = guia curto.
- Resposta pública no comentário vai sem link (o Instagram tende a esconder comentário com link).

Licença: MIT.
