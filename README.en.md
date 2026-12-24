# lead-comenta

[![lead-comenta: comment becomes a guide](guia/assets/banner-en.jpg)](https://inematds.github.io/lead-comenta/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

lead-comenta creates the “free guide” page you promise when you say, “Comment KEYWORD and I’ll send it to you.” It’s for people who post a carousel or reel with this invitation and need the material ready before publishing. You provide the keyword, topic, and a source (a page or text file); it writes a short guide with 4 to 7 steps using only what’s in the source, generates a page in the INEMA format, and prepares texts for replying to the comment, the direct message, and the story. It requires Python 3 and Claude Code; publishing is done through GitHub Pages. Today, the guide page and replies are generated in Portuguese.

## 📖 User guide

Complete guide (landing page + step-by-step): **https://inematds.github.io/lead-comenta/guia/en/**

## Usage

```bash
cd ~/projetos/lead-comenta
python3 lead.py nova AGENTE --tema "6 tarefas chatas que um agente faz" --fonte https://inematds.github.io/empresa-de-ia/guia/
python3 lead.py lista              # words and links
python3 lead.py resposta AGENTE    # ready-to-use reply texts
git add -A && git commit -m "guia AGENTE" && git push   # the page goes live
```

Page: `https://inematds.github.io/lead-comenta/paginas/<palavra>/` · example: [AGENTE](https://inematds.github.io/lead-comenta/paginas/agente/).

## How much it costs

The guide and the kit are free. You need a paid Claude plan (Pro or higher): check the price on the official website. The kit doesn't use an API key and doesn't charge per guide; each one uses a little of your plan's limit. The page is hosted on GitHub Pages, for free.

- **🧠 AI:** Claude Code writes the guide with 4 to 7 steps from your source. It's one request per guide and uses your plan's limit.
- **⚙️ Software, no AI:** Python reads the source, builds the page, prepares the replies, and keeps the list of words. It doesn't use AI.
- **🔌 External service:** No pay-per-use AI API. GitHub Pages publishes the page, for free. Automatic sending in the direct message isn't turned on.

## What’s in the kit

This kit helps you get the free guide you promise to anyone who comments the word ready before you post, along with the reply texts. Here’s what you get:

**The main pieces**

- **[Guide creator](lead.py)**: reads your source (a web page or a text file) and asks Claude for a guide with 4 to 7 steps using only what's in it.
- **[Guide page](paginas/agente/index.html)**: shows the steps, one caution, and copy buttons; if there's a link to the full material, it includes a button for it.
- **[Ready-made replies (in Portuguese)](paginas/agente/respostas.md)**: provides three texts to copy: the reply to the comment, the direct message with the link, and the story text.
- **[Word list](palavras.json)**: keeps every word you've already created, with the link, topic, source, and date.

**What's included**

- **[Instructions for your AI (in Portuguese)](SKILL.md)**: teaches Claude Code to check the source, generate the guide, review the steps, and ask for your OK before publishing.
- **[Ready-made example: AGENTE](paginas/agente)**: shows a real 6-step guide about a company's first AI agent (a program that carries out tasks).
- **[Automatic publishing](.github/workflows/pages.yml)**: publishes the pages on GitHub Pages when you push the folder to GitHub, with Pages enabled in your repository.
- **[Comparison of sending methods (in Portuguese)](DECISAO-DM.md)**: compares replying by hand, using a paid tool, or connecting Instagram's official system; the kit doesn't send messages.

## The process, from start to finish

🧠 session with Nei · ⚙️ script · 🤖 `claude -p` (subscription)

| # | Step | Command / what happens | Who |
|---|---|---|---|
| 1 | Keyword + topic | comes from carrossel-inema, r7ex, or Nei | 🧠 |
| 2 | Source | inema.club/project guide page or a .md file with the content | 🧠 |
| 3 | Guide | `lead.py nova PALAVRA --tema … --fonte …` → text from the source only | 🤖 |
| 4 | Page + replies | `paginas/<palavra>/index.html` and `respostas.md`; entry in `palavras.json` | ⚙️ |
| 5 | Publish | `git push` → GitHub Pages | ⚙️ |
| 6 | Reply to commenters | manually with `respostas.md` (for automatic sending, see `DECISAO-DM.md` (in Portuguese)) | 🧠 |

## Limitations

- Does not send messages: see `DECISAO-DM.md` (in Portuguese).
- The guide uses only what’s in the source; a poor source means a short guide.
- Public replies to comments don’t include a link (Instagram tends to hide comments with links).

License: MIT.