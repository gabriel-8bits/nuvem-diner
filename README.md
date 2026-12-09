# ☁️ Nuvem Diner

Jogo de atendimento estilo *Penguin Diner* para fixação de serviços da AWS no nível **CLF-C02 (AWS Certified Cloud Practitioner)**. Feito para mentorias da **Escola da Nuvem**.

Cada cliente é uma carga de trabalho com um pedido em linguagem de negócio. Você atende escolhendo o serviço AWS certo no cardápio.

---

## 🚀 Jogar

- **Online:** `https://SEU-USUARIO.github.io/nuvem-diner/` *(preencha depois do deploy)*
- **Offline:** abra o `index.html` no navegador (funciona sem internet e sem instalação).

---

## 🕹️ Como jogar

| Ação | Mouse | Toque | Teclado |
|---|---|---|---|
| Servir o cliente selecionado | clique no serviço | toque no serviço | `1`–`9`, `0`, `Q W E R T` |
| Servir um cliente específico | arraste o serviço até a mesa | arraste | — |
| Selecionar cliente | clique no cartão do cliente | toque | o mais apressado é selecionado sozinho |
| Pedir dica | botão 💡 Dica | 💡 | `H` |

**Regras**

- Cada cliente tem uma **barra de paciência** que diminui com o tempo.
- Acerto rápido vale mais pontos e aumenta o **combo 🔥**.
- Erro: **−5 pontos**, a paciência cai e o combo zera.
- Paciência zerada: o cliente vai embora e você perde **1 ❤️** (começa com 3).
- A dica mostra a palavra-chave do pedido e custa **5 pontos**.
- São **3 fases** com dificuldade crescente. Ao final, placar, acertos, fugas e recorde.

---

## 🧠 Camadas de fixação (multissensorial)

- **Visual** — cores por categoria de serviço, palavras-chave destacadas, barras de paciência, animações, combo.
- **Auditiva** — efeitos sonoros sintetizados (Web Audio API) e voz opcional em pt-BR lendo o pedido.
- **Tátil/cinestésica** — clique, arrastar-e-soltar e vibração em dispositivos compatíveis.
- **Cognitiva** — associação pedido → serviço com explicação imediata do porquê.
- **Afetiva/social** — pontuação, combo, vidas e recorde para dinâmica em duplas ou turma.

---

## ☁️ Serviços no cardápio

| Categoria | Serviços |
|---|---|
| Computação | EC2, Lambda |
| Armazenamento | S3, EBS |
| Banco de dados | RDS, DynamoDB |
| Rede | CloudFront, Route 53, VPC, ELB |
| Segurança | IAM |
| Gerenciamento | CloudWatch, Auto Scaling |
| Integração | SQS, SNS |

São **30 pedidos** cadastrados, distribuídos aleatoriamente entre as partidas.

---

## 🛠️ Tecnologias

- HTML5, CSS3 e JavaScript puro (**sem build, sem dependências, sem backend**).
- Web Audio API (sons), Pointer Events (arrastar), SpeechSynthesis (voz), Vibration API (vibração) e localStorage (recorde).
- Um único arquivo: `index.html`.

---

## 📁 Estrutura

```
nuvem-diner/
├── index.html   ← o jogo (único arquivo necessário)
└── README.md    ← esta documentação
```

---

## 💻 Rodar localmente

1. Baixe a pasta.
2. Dê duplo clique em `index.html`.

Não precisa de servidor. Se quiser servir via HTTP (para testar em outro dispositivo da rede):

```bash
# com Node.js
npx serve .

# ou com Python
python -m http.server 8000
```

---

## 🌐 Publicar no GitHub Pages

### 1. Criar o repositório

No GitHub: **New repository** → nome `nuvem-diner` → **Public** → *Create repository* (sem inicializar com README, se for subir esta pasta).

### 2. Enviar os arquivos (via Git)

Na pasta `nuvem-diner`:

```bash
git init
git add .
git commit -m "Nuvem Diner: jogo de fixação CLF-C02"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/nuvem-diner.git
git push -u origin main
```

> Alternativa sem Git: no GitHub, use **Add file → Upload files** e envie `index.html` e `README.md`.

### 3. Ativar o Pages

1. No repositório: **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Em **Branch**, selecione `main` e a pasta `/ (root)` → **Save**.
4. Aguarde 1–2 minutos. O endereço será:
   `https://SEU-USUARIO.github.io/nuvem-diner/`

> O arquivo precisa se chamar `index.html` para abrir direto na raiz da URL.

### 4. Divulgar

- Gere um **QR code** da URL para a turma acessar pelo celular.
- Cole o link no slide inicial da mentoria.

---

## 🔄 Atualizar a versão publicada

```bash
git add .
git commit -m "Descrição do ajuste"
git push
```

O GitHub Pages republica sozinho em cerca de 1 minuto.

---

## 🎨 Personalizar o jogo

Tudo está em `index.html`:

| O que mudar | Onde procurar |
|---|---|
| Serviços do cardápio | constante `SERVICES` |
| Pedidos, dicas, explicações e palavras-chave | constante `ORDERS` (`text`, `hint`, `why`, `keys`) |
| Quantidade de clientes, paciência e intervalo por fase | constante `WAVES` |
| Personagens | constante `CHARS` |
| Cores e layout | variáveis CSS em `:root` e regras `.svc`, `.cust`, `.bubble` |
| Placar, vidas e combo | objeto `state` e função `updateHud()` |

Depois de editar, teste no navegador antes de publicar.

---

## ✅ Checklist antes de publicar

- [ ] O arquivo se chama `index.html`.
- [ ] Abre no Chrome/Edge sem erro no console.
- [ ] Arrastar-e-soltar funciona com mouse e toque.
- [ ] Som e voz funcionam onde você vai apresentar.
- [ ] O layout cabe na tela que será projetada (ideal: 1280×720).

---

## 📌 Observações

- O jogo não envia nenhum dado: tudo roda no navegador. O recorde fica no `localStorage` do dispositivo.
- A voz em pt-BR depende das vozes instaladas no sistema operacional.
- Vibração não funciona no iPhone (limitação do Safari).
- Para apresentar: Chrome ou Edge no desktop, tela cheia (`F11`) e som ativado.

---

## 📄 Licença

Sugestão: **MIT** (livre para usar, copiar e adaptar na mentoria). Se optar por ela, adicione um arquivo `LICENSE` no repositório.

---

## 🙌 Créditos

- Conteúdo: mentoria **CLF-C02** · Escola da Nuvem
- Autor: Gabriel Felipe
