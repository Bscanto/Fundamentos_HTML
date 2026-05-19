# 📘 HTML — Guia Completo

> 🚀 Guia completo de HTML para iniciantes e desenvolvedores front-end, abordando desde a estrutura básica da web até HTML semântico, formulários, SEO, acessibilidade e boas práticas profissionais. Inclui projetos práticos, exercícios e desafios para transformar anotações do Notion em um material de estudo moderno no estilo Rocketseat, OneBitCode e Fullstack.

---

# 🎓 HTML COMPLETO — TEMPLATE NOTION PROFISSIONAL

> 📚 Um guia EXTREMAMENTE completo de HTML para transformar seu Notion em um curso profissional estilo Rocketseat / OneBitCode.

---

# 📘 ROADMAP HTML

```txt
📘 HTML
 ├── 📍 Módulo 1 — Introdução ao HTML
 ├── 📍 Módulo 2 — Estrutura Base
 ├── 📍 Módulo 3 — Tags de Texto
 ├── 📍 Módulo 4 — Links e Navegação
 ├── 📍 Módulo 5 — Imagens e Multimídia
 ├── 📍 Módulo 6 — Listas
 ├── 📍 Módulo 7 — Tabelas
 ├── 📍 Módulo 8 — Formulários
 ├── 📍 Módulo 9 — HTML Semântico
 ├── 📍 Módulo 10 — SEO e Meta Tags
 ├── 📍 Módulo 11 — Acessibilidade
 ├── 📍 Módulo 12 — Boas Práticas
 ├── 📍 Módulo 13 — Projeto Landing Page
 ├── 📍 Módulo 14 — Projeto Portfólio
 ├── 📍 Módulo 15 — Projeto Loja Virtual
 ├── 📍 Cheatsheet HTML
 ├── 📍 Exercícios
 ├── 📍 Desafios
 ├── 📍 Entrevistas Frontend
 └── ✅ Checklist Final
```

---

# 📍 MÓDULO 1 — INTRODUÇÃO AO HTML

## 📖 O que é HTML?

HTML significa:

```html
HyperText Markup Language
```

É a linguagem responsável pela estrutura das páginas web.

---

## 🧠 O que HTML faz?

HTML:

- cria títulos
- cria textos
- adiciona imagens
- adiciona vídeos
- cria formulários
- organiza o conteúdo

---

## ❌ O que HTML NÃO faz?

HTML NÃO:

- estiliza → CSS
- adiciona lógica → JavaScript

---

## 🌎 Como um site funciona?

```txt
HTML → Estrutura
CSS → Estilo
JavaScript → Interatividade
```

---

## 🧪 Exercício

✅ Criar:

- pasta `projeto-html`
- arquivo `index.html`

---

# 📍 MÓDULO 2 — ESTRUTURA BASE

## 🧱 Estrutura mínima

```html
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <title>Minha Página</title>
  </head>
  <body></body>
</html>
```

---

## 🔍 Explicação COMPLETA

| Tag               | Função           |
| ----------------- | ---------------- |
| `<!DOCTYPE html>` | versão HTML5     |
| `<html>`          | raiz da página   |
| `<head>`          | configurações    |
| `<meta>`          | metadados        |
| `<title>`         | título da aba    |
| `<body>`          | conteúdo visível |

---

## ⚙️ Meta Tags

### Charset

```html
<meta charset="UTF-8" />
```

Permite:

- acentos
- caracteres especiais

---

### Responsividade

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

Fundamental para mobile.

---

# 📍 MÓDULO 3 — TAGS DE TEXTO

## 🔠 Títulos

```html
<h1>Título</h1>
<h2>Subtítulo</h2>
<h3>Menor</h3>
<h4>Menor</h4>
<h5>Menor</h5>
<h6>Menor</h6>
```

---

## 📌 Hierarquia correta

Use:

- apenas 1 `<h1>`
- organize níveis corretamente

---

## 📝 Parágrafo

```html
<p>Texto do parágrafo</p>
```

---

## ✨ Formatações

### Negrito

```html
<strong>Importante</strong> <b>Visual</b>
```

### Itálico

```html
<em>Ênfase</em> <i>Visual</i>
```

### Destaque

```html
<mark>Destaque</mark>
```

### Sublinhado

```html
<u>Sublinhado</u>
```

### Texto pequeno

```html
<small>Texto pequeno</small>
```

### Texto deletado

```html
<del>Texto removido</del>
```

### Texto inserido

```html
<ins>Novo texto</ins>
```

---

# 📍 MÓDULO 4 — LINKS

## 🔗 Link básico

```html
<a href="https://google.com"> Google </a>
```

---

## 🆕 Nova aba

```html
<a href="https://google.com" target="_blank"></a>
```

---

## 📁 Link interno

```html
<a href="sobre.html"></a>
```

---

## 📧 Email

```html
<a href="mailto:email@email.com"></a>
```

---

## 📞 Telefone

```html
<a href="tel:+559999999999"></a>
```

---

# 📍 MÓDULO 5 — IMAGENS E MÍDIA

## 🖼️ Imagem

```html
<img src="imagem.jpg" alt="Descrição" />
```

---

## ⚠️ IMPORTANTE

Sempre usar:

```html
alt=""
```

Por:

- acessibilidade
- SEO

---

## 📏 Tamanho

```html
<img src="img.jpg" width="300" />
```

---

## 🖼️ Figure

```html
<figure>
  <img src="foto.jpg" />
  <figcaption>Legenda</figcaption>
</figure>
```

---

## 🎵 Áudio

```html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg" />
</audio>
```

---

## 🎬 Vídeo

```html
<video controls width="500">
  <source src="video.mp4" />
</video>
```

---

## 🌎 Iframe

```html
<iframe src="https://youtube.com"></iframe>
```

---

# 📍 MÓDULO 6 — LISTAS

## 🔹 Não ordenada

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>
```

---

## 🔹 Ordenada

```html
<ol>
  <li>Passo 1</li>
  <li>Passo 2</li>
</ol>
```

---

## 🔹 Lista de descrição

```html
<dl>
  <dt>HTML</dt>
  <dd>Linguagem de marcação</dd>
</dl>
```

---

# 📍 MÓDULO 7 — TABELAS

## 📊 Estrutura

```html
<table>
  <tr>
    <th>Nome</th>
    <th>Idade</th>
  </tr>

  <tr>
    <td>João</td>
    <td>20</td>
  </tr>
</table>
```

---

## 🧠 Elementos

| Tag   | Função    |
| ----- | --------- |
| table | tabela    |
| tr    | linha     |
| th    | cabeçalho |
| td    | célula    |

---

# 📍 MÓDULO 8 — FORMULÁRIOS

## 🧾 Form básico

```html
<form>
  <label>Nome</label>
  <input type="text" />

  <label>Email</label>
  <input type="email" />

  <button>Enviar</button>
</form>
```

---

## 🔥 Inputs MAIS IMPORTANTES

```html
<input type="text" />
<input type="email" />
<input type="password" />
<input type="number" />
<input type="date" />
<input type="checkbox" />
<input type="radio" />
<input type="file" />
<input type="color" />
<input type="range" />
```

---

## 🧠 Placeholder

```html
<input placeholder="Digite seu nome" />
```

---

## ✅ Required

```html
<input required />
```

---

## 📦 Select

```html
<select>
  <option>Brasil</option>
  <option>EUA</option>
</select>
```

---

## 📝 Textarea

```html
<textarea></textarea>
```

---

# 📍 MÓDULO 9 — HTML SEMÂNTICO

## 🧠 O que é?

Tags que possuem significado.

---

## ❌ Errado

```html
<div>
  <div>
    <div></div>
  </div>
</div>
```

---

## ✅ Correto

```html
<header>
  <nav>
    <main>
      <section>
        <footer></footer>
      </section>
    </main>
  </nav>
</header>
```

---

## 📌 Principais

| Tag     | Uso                   |
| ------- | --------------------- |
| header  | topo                  |
| nav     | menu                  |
| main    | conteúdo principal    |
| section | seção                 |
| article | conteúdo independente |
| aside   | lateral               |
| footer  | rodapé                |

---

# 📍 MÓDULO 10 — SEO

## 🔍 SEO

Search Engine Optimization

Melhora posicionamento Google.

---

## ✅ Meta Description

```html
<meta name="description" content="Site sobre hamburguer artesanal" />
```

---

## ✅ Título otimizado

```html
<title>Hamburgueria Artesanal</title>
```

---

# 📍 MÓDULO 11 — ACESSIBILIDADE

## ♿ Importância

Ajuda:

- leitores de tela
- acessibilidade
- SEO

---

## ✅ Usar alt

```html
<img alt="Hamburguer artesanal" />
```

---

## ✅ Label em formulários

```html
<label>Email</label> <input type="email" />
```

---

# 📍 MÓDULO 12 — BOAS PRÁTICAS

## ✅ Indentação

```html
<body>
  <header></header>
</body>
```

---

## ✅ Nomes claros

```html
<section class="produtos"></section>
```

---

## ❌ Evitar

- excesso de div
- tags semânticas erradas
- inline CSS

---

# 📍 MÓDULO 13 — PROJETO LANDING PAGE

## 💻 Estrutura

```txt
Header
Hero
Sobre
Produtos
Contato
Footer
```

---

## 🧪 Desafio

Criar:

- botão
- imagem
- menu
- formulário

---

# 📍 MÓDULO 14 — PORTFÓLIO

## 💻 Estrutura

```txt
Sobre mim
Projetos
Skills
Contato
```

---

# 📍 MÓDULO 15 — LOJA VIRTUAL

## 🛒 Estrutura

```txt
Navbar
Banner
Produtos
Carrinho
Footer
```

---

# 📘 CHEATSHEET HTML

| Tag   | Função     |
| ----- | ---------- |
| h1    | título     |
| p     | parágrafo  |
| a     | link       |
| img   | imagem     |
| form  | formulário |
| input | entrada    |
| video | vídeo      |
| audio | áudio      |

---

# 🧪 EXERCÍCIOS

## 🟢 Fácil

- criar título
- adicionar imagem
- criar link

---

## 🟡 Médio

- criar formulário
- criar tabela
- criar menu

---

## 🔴 Difícil

- landing page completa
- portfólio
- página responsiva

---

# ✅ CHECKLIST FINAL

- [ ] Criar estrutura HTML5
- [ ] Usar tags semânticas
- [ ] Adicionar formulários
- [ ] Trabalhar com imagens
- [ ] Criar links internos
- [ ] Fazer tabelas
- [ ] Aplicar acessibilidade
- [ ] Organizar indentação
- [ ] Criar páginas responsivas
- [ ] Publicar projeto

---

# 🚀 Conclusão

Parabéns! 🎉

Agora você possui uma base sólida em HTML e já consegue criar:

- Landing Pages
- Portfólios
- Sites institucionais
- Estruturas para aplicações web
- Layouts profissionais

Próximo passo:

```txt
HTML → CSS → JavaScript → React → Backend
```

🔥 Continue praticando diariamente.
