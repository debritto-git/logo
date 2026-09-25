# SPEC — Diário de Aprendizagem · Teoria das Organizações (FEA-USP)

> Trabalho individual · Prof. Ronaldo de Oliveira Santos Jhunior · peso 30% da nota
> **Prazo: sexta, 25/09/2026, 23:59 (e-Disciplinas).** Orçamento: **12h de trabalho, no máximo.**
> O arquivo `logo-garden.svg` está fora do escopo e deve ser ignorado.

---

## 0. Resumo em 5 linhas

1. **Formato escolhido:** *Linha do tempo interativa*, em HTML, chamada **"Trocando de lente"**: um tour guiado por 7 estações (uma por aula, com a palestra incluída) mais um fechamento.
2. Cada estação responde **A (o que aprendi)**, **B (aplicação na prática)** e **C (como me senti)**, e tem **uma** micro-interação tirada de uma atividade feita em aula.
3. O fio condutor é a frase de Gareth Morgan que o professor usou: *"Aprender teoria das organizações é aprender a trocar de lente."* A cada estação você "ganha" uma lente nova. No final, usa todas elas para olhar a **mesma organização real** (a sua).
4. **A entrega é um PDF.** O HTML tem uma versão de impressão que gera o PDF completo, legível sem clicar em nada. A capa traz link e QR code para a versão interativa hospedada.
5. Sem framework e sem build: HTML, CSS e JS puros, com todo o texto num único arquivo de conteúdo.

---

## 1. O que o enunciado exige (checklist de conformidade)

| Exigência (Moodle) | Como a spec atende |
|---|---|
| Registro do aprendizado ao longo da disciplina | 7 estações cobrindo todas as aulas até a entrega (04/08 → 15/09) |
| Estrutura A / B / C **para cada tópico** | Toda estação tem os três blocos, com o mesmo layout |
| Considerar as aulas anteriores à entrega | Aulas 1, 2, 3, 4 (palestra), 5 e 6. A aula 7 é a própria entrega |
| Escolher **UM** formato da lista | **"Linha do tempo / Esquemas gráficos"**. O HTML é o meio; o formato declarado é esse, e isso vai escrito na capa |
| Criatividade na forma de comunicação | Metáfora das lentes, tour guiado, interações que retomam as atividades de aula |
| **Arquivo final em PDF** | Versão de impressão gera o PDF completo; o link para a versão interativa é um extra |
| Identificação | Capa com nome, nº USP, disciplina, turma, professor e data |

> ⚠️ Divergências entre o slide da aula 1 e o Moodle: data (22/09 no slide, 25/09 no Moodle) e duração do vídeo (5 min no slide, 3 min no Moodle). **Vale o Moodle.** Como não vamos entregar vídeo, só o prazo importa.

---

## 2. Decisão de formato: por que não gamificar e por que não fazer slides

| Opção | Impacto criativo | Risco em 12h | Sobrevive no PDF? | Veredito |
|---|---|---|---|---|
| **Jogo** (fases, pontos, personagem) | Alto | **Alto**: o game design come o tempo do conteúdo | **Não.** No PDF sobra só um print do jogo | ❌ |
| **Slides animados point-and-click** | Médio | Baixo | Sim, mas vira "mais um deck", igual aos do professor | ⚠️ seguro, porém genérico |
| **Linha do tempo interativa com metáfora das lentes** | Alto | Médio e controlável (lista de cortes na §9) | **Sim.** Cada estação vira uma página, e a linha do tempo inteira vira um esquema gráfico | ✅ **escolhido** |

Por que essa opção vence:

- **O PDF é obrigatório.** O mais provável é que o professor abra o PDF e não o link. Tudo o que depende de clique precisa ter uma versão estática igualmente boa. Um jogo perde quase todo o valor nessa conversão; uma linha do tempo, não.
- **Cabe num formato oficial da lista** ("Linha do tempo/Esquemas gráficos"). Assim a avaliação não fica em dúvida sobre o que foi entregue.
- **Traz um pouco de jogo sem virar jogo:** estações "desbloqueadas", lentes colecionadas, 4 mini-desafios e as próximas aulas (Sistêmica, Contingencial...) aparecendo como estações bloqueadas no mapa. Isso conversa com a aula 6, que foi gamificada, sem o custo de um jogo.
- **A metáfora vem da própria disciplina** (Morgan, aula 1). Isso mostra que o conteúdo foi entendido, não só enfeitado.

---

## 3. Conceito e narrativa

**Título:** *Trocando de lente — meu diário de Teoria das Organizações*

**Abertura (tela 0):** retoma a pergunta da aula 1: *"Quantas organizações você já atravessou hoje?"*. O aluno responde com a sua própria manhã (escola/trabalho, transporte, padaria, app...). Em seguida vem a ideia central: não existe uma teoria certa, cada uma é uma lente.

**O tour:** uma linha horizontal com as estações. Cada estação mostra duas datas:
- a **data da aula**, que é o percurso do aluno (04/08 → 15/09);
- o **ano da teoria**, que é o percurso da história (1776 Adam Smith → 1960 McGregor).

**O objeto de estudo fixo:** uma organização real que você conhece bem (sugestão: a empresa onde você trabalha ou que tem). Ela aparece no bloco **B** de todas as estações e é o que garante que a "aplicação na prática" seja concreta e pessoal, não um exemplo de livro.

**Fechamento (tela final):** o "painel de lentes". Um mesmo desenho da sua organização e botões para alternar a lente (Máquina · Regras · Pessoas e grupos · Comportamento). Cada lente destaca coisas diferentes. Depois: reflexão final C geral e as próximas estações da disciplina, bloqueadas.

---

## 4. Mapa de conteúdo por estação

Legenda de autoria:
- 🤖 **rascunho pode ser gerado** a partir dos slides (e depois revisado por você)
- ✍️ **só você escreve**, na sua voz (vale nota e precisa ser autêntico)

### Estação 1 · 04/08 · "Uma sociedade de organizações" (TO-1)
- **Lente ganha:** o próprio conceito de lente (Morgan: máquina, organismo, cultura, sistema político)
- **A 🤖:** organização = propósito + pessoas + estrutura; "arranjo de pessoas que coordenam ações para alcançar algo que sozinhas não alcançariam"; 1º, 2º e 3º setor; administrar tem várias definições (eficiência, pessoas, incerteza, poder e sentido); o que é teoria e por que usar teorias no plural; a linha temporal Clássicas → Humanística → Sistêmica → Contingencial → Contemporâneas.
- **B ✍️:** a sua organização descrita pelos 3 elementos (propósito, pessoas, estrutura) e em qual setor ela está.
- **C ✍️**
- **Interação:** "Quantas organizações você atravessou hoje?" O visitante clica em ícones (escola, ônibus, padaria, banco, app...) e um contador sobe. *Print:* a lista da sua própria manhã.

### Estação 2 · 11/08 · "A organização como máquina" (TO-2) · 1776–1916
- **Lente ganha:** 🔧 Máquina
- **A 🤖:** contexto (do artesão para a fábrica: "como coordenar tanta gente?"); Adam Smith e a riqueza vinda da produção; paradigma funcionalista; **Taylor** (uma única maneira certa, tempos e movimentos, homo economicus, a gerência planeja e o operário executa); **Ford** (produtividade, intensificação, economicidade); **Fayol** (6 grupos de operações, PODC, 14 princípios, a gestão se aprende); contribuições × limitações (sistema fechado, motivação simplista, alienação); a lacuna: *"E as pessoas?"*.
- **B ✍️:** onde há Taylor e Fayol na sua organização (processos padronizados, checklists, metas por produção, PODC no dia a dia).
- **C ✍️**
- **Interação (quiz de aula):** "De quanto foi a redução no tempo de montagem do chassi com a linha móvel?" Opções 98/88/78/68/58%. Resposta: **~88%** (748 → 93 min). *Print:* pergunta com a resposta revelada.

### Estação 3 · 18/08 · "Por que obedecemos?" (TO-3) · Weber
- **Lente ganha:** 📜 Regras e autoridade
- **A 🤖:** Weber como sociólogo, não como gestor; **poder × autoridade** (assaltante × juiz); o sinal vermelho de madrugada; os 3 tipos de dominação (tradicional, carismática, racional-legal); rotinização do carisma; burocracia como forma *mais racional*, não como "papelada"; tipo ideal (7 características); as duas faces (proteção × jaula de ferro, "o sistema não permite"); disfunções de Merton; comparação Taylor (produção) · Fayol (estrutura) · Weber (autoridade e regras).
- **B ✍️:** que tipo de dominação predomina na sua organização? Já houve rotinização do carisma (fundador → processos)? Um exemplo de "jaula de ferro" que você viveu.
- **C ✍️**
- **Interação:** classificador de dominação. 5 cartas (sinal vermelho; empresa familiar "sempre foi assim"; fundador visionário; juiz; Cersei) para arrastar ou clicar em Tradicional / Carismática / Racional-legal. *Print:* tabela preenchida.

### Estação 4 · 25/08 · Palestra: "Liderança — teoria e prática" (Leonardo Silveira)
- **Lente ganha:** 🧭 Liderança (ponte entre Weber e as abordagens humanísticas)
- **A ✍️ (não há slides nos anexos):** 3 a 5 ideias centrais da palestra, tiradas das suas anotações.
- **B ✍️:** uma situação real de liderança (sua ou observada) lida com essas ideias.
- **C ✍️**
- **Conexões sugeridas 🤖** (usar só se fizerem sentido com o que foi dito): carisma × autoridade racional-legal (Weber); liderança em emergência humanitária como contexto de alta incerteza; autoridade aceita (Barnard, estação 5).
- **Interação:** nenhuma. A estação usa um destaque visual (citação grande da palestra). Isso economiza tempo.

### Estação 5 · 01/09 · "E as pessoas?" (TO-5) · 1924–1938
- **Lente ganha:** 🤝 Pessoas e grupos
- **A 🤖:** crise de 1929 e o fim da hegemonia clássica; Freud e Durkheim entram na conversa; **Follett** (lei da situação; dominação, compromisso e integração); **Barnard** (autoridade aceita: só existe se a ordem for compreendida e coerente com os objetivos pessoais); homo economicus × **homo socialis**; **Mayo e Hawthorne** (iluminação → fator psicológico, grupos informais, supervisão atenta); críticas ("trabalhador feliz é trabalhador produtivo").
- **B ✍️:** um conflito real resolvido (ou não) por dominação, compromisso ou integração; um grupo informal que manda mais que o organograma.
- **C ✍️**
- **Interação (reflexão de aula):** "Dois times discordam sobre a prioridade de um projeto. O que você faz?" Três botões (impor / cada um cede / construir juntos), cada um revela o método de Follett e a consequência. *Print:* os 3 métodos lado a lado.

### Estação 6 · 15/09 · "O que move as pessoas?" (TO-6) · 1943–1960 · *aula gamificada*
- **Lente ganha:** 🧠 Comportamento e motivação
- **A 🤖:** Escola Comportamental (fim dos anos 1940, origem do Comportamento Organizacional); **McGregor X × Y**; os 4 fundamentos do comportamento individual (atitudes com 3 componentes: cognitivo, afetivo e comportamental; personalidade; percepção, com o exemplo das duas leituras da mesma reunião; aprendizagem); motivação organizacional; **Maslow** (5 níveis, só motiva quando o nível de baixo está satisfeito); **Herzberg** (fatores higiênicos × motivacionais).
- **B ✍️:** você como gestor ou liderado: X ou Y? Um caso seu de "salário bom e ainda assim insatisfeito" lido por Herzberg.
- **C ✍️:** como foi a aula gamificada.
- **Interação (os 4 casos do slide 27):** o visitante classifica cada caso em "falta higiene", "falta motivação", "ambos" ou "nenhum". Gabarito: caso 1 → nenhum; caso 2 → falta higiene; caso 3 → ambos; caso 4 → falta motivação (conferir com o gabarito dado em aula). *Print:* tabela com o gabarito.

### Estação 7 · Fechamento · "Painel de lentes"
- **Interação principal:** o mesmo esquema da sua organização (5 a 7 caixas: fundador/gestão, times, processos, clientes, regras) e 4 botões de lente. Cada lente muda o texto e o destaque das caixas:
  - 🔧 Máquina: onde está a eficiência e o desperdício
  - 📜 Regras: quem tem autoridade e por quê
  - 🤝 Pessoas: grupos informais e conflitos
  - 🧠 Comportamento: o que motiva ou desmotiva cada time
  - *Print:* matriz 4 lentes × organização numa página.
- **C geral ✍️:** o que mudou em você desde 04/08, uma inquietação que ficou, uma descoberta.
- **Próximas estações (bloqueadas 🔒):** Sistêmica (29/09), Contingencial (06/10), Cultura e Poder (13/10), Palestra Juliana Machado (20/10), Negócios Internacionais, Ética. Uma linha: *"Ainda faltam lentes."*

---

## 5. Experiência e interface

**Navegação**
- Tela inicial: a linha do tempo completa, com estações clicáveis. Começa com a Estação 1 destacada e as seguintes "apagadas", mas **tudo continua clicável**. O desbloqueio é visual, não um bloqueio de fato: o professor não pode ficar preso.
- Dentro da estação: `←` / `→` no teclado, botões Anterior/Próxima e a trilha de lentes coletadas no topo.
- Transição entre estações: um deslize horizontal curto (≤ 300 ms). Respeitar `prefers-reduced-motion`.

**Layout da estação** (desktop, landscape)
```
┌───────────────────────────────────────────────────────────┐
│ ●─●─●─○─○─○─○   lentes: 🔧 📜                 Estação 3/7   │
├───────────────────────────────────────────────────────────┤
│ 18/08 · 1864–1920                                         │
│ POR QUE OBEDECEMOS?            [ Interação ]               │
│ Max Weber e a burocracia                                  │
├──────────────────┬──────────────────┬─────────────────────┤
│ A · O que aprendi│ B · Na prática   │ C · Como me senti    │
│ (bullets+esquema)│ (sua organização)│ (texto pessoal)      │
└──────────────────┴──────────────────┴─────────────────────┘
```
No celular, as colunas A/B/C viram abas empilhadas.

**Direção visual**
- Estética de **caderno de campo / diário**: fundo papel claro, tinta escura, uma cor de destaque por lente (4 cores). Títulos em serifa com personalidade, texto em sans legível.
- Ilustrações: ícones SVG simples e esquemas desenhados em CSS/SVG (a pirâmide de Maslow, a balança de Herzberg, o triângulo das dominações). **Nada de fotos de banco.**
- Evitar a identidade visual dos slides do professor; o diário deve parecer seu.

---

## 6. Arquitetura técnica

```
/
├── index.html      # estrutura: capa, linha do tempo, container de estação, fechamento
├── styles.css      # tela + @media print
├── app.js          # navegação, render das estações, componentes de interação
├── content.js      # TODO o texto (A/B/C, quizzes, gabaritos) num objeto único
├── assets/         # SVGs de ícones e esquemas; qr.svg
└── SPEC.md
```

- **Stack:** HTML, CSS e JS puros. Sem npm, sem build, sem framework. Abre com duplo clique no `index.html`.
- **Conteúdo separado do código:** `content.js` exporta `window.DIARIO = { aluno, estacoes: [...] }`. Editar texto nunca exige mexer em layout.
- **Esquema de uma estação:**
  ```js
  {
    id: "weber", aula: 3, data: "18/08", anos: "1864–1920",
    titulo: "Por que obedecemos?", subtitulo: "Max Weber e a burocracia",
    lente: { nome: "Regras e autoridade", icone: "📜", cor: "--lente-regras" },
    A: ["...", "..."],               // bullets
    B: "texto (markdown simples)",
    C: "texto (markdown simples)",
    interacao: { tipo: "classificar", ... } // ou null
  }
  ```
- **4 componentes de interação**, todos genéricos e dirigidos por dados:
  1. `contador` (estação 1)
  2. `quiz` de múltipla escolha com revelação (estações 2 e 5)
  3. `classificar` (itens → categorias, com gabarito; estações 3 e 6)
  4. `lentes` (alternar estados de um esquema; estação 7)
- Nenhum estado precisa persistir. `localStorage` opcional só para lembrar a última estação.
- **Acessibilidade mínima:** botões reais (`<button>`), foco visível, contraste AA, `alt`/`aria-label` nos ícones.

---

## 7. Versão PDF (a entrega oficial)

- `@media print` renderiza **tudo em sequência**, uma estação por página, em **A4 paisagem**:
  1. Capa: título, identificação completa, formato declarado ("Linha do tempo / Esquemas gráficos"), **link e QR code** da versão interativa, com a frase "a versão interativa tem os desafios clicáveis".
  2. Página-mapa: a linha do tempo completa (aulas × anos das teorias). É o esquema gráfico principal.
  3. Estações 1–6: uma página cada, com A/B/C visíveis e a interação **no estado resolvido** (resposta revelada, tabela preenchida).
  4. Painel de lentes como matriz, C geral e próximas estações.
- Esconder no print: botões de navegação e animações. Mostrar: todos os estados que na tela ficam ocultos.
- **Geração:** Chrome → Imprimir → Salvar como PDF (paisagem, margens mínimas, "gráficos de fundo" ligado). Alternativa reprodutível: um script de 10 linhas com Playwright (`page.pdf({ format: 'A4', landscape: true, printBackground: true })`).
- **Meta:** cerca de 10 páginas e menos de 10 MB.

**Hospedagem da versão interativa** (escolher uma; 15 min): Vercel ou Netlify Drop (arrastar a pasta) ou GitHub Pages (exige repositório público ou plano pago). Testar o link numa janela anônima antes de gerar o QR.

---

## 8. Plano de execução (12h)

| # | Bloco | Tempo | Quem | Saída |
|---|---|---|---|---|
| 1 | Esqueleto: `index.html`, `styles.css` base, `content.js` com as 7 estações vazias, navegação funcionando | 1h | Claude | tour navegável sem conteúdo |
| 2 | Rascunho de **A** das estações 1, 2, 3, 5 e 6 a partir dos slides | 1h | Claude | A preenchido |
| 3 | **Suas entradas:** notas da palestra (estação 4), escolha da organização-caso, fatos para os blocos B | 1h | **Você** | lista de insumos |
| 4 | Redação de **B** com os seus insumos | 1h | Claude + revisão sua | B preenchido |
| 5 | **C de todas as estações + C geral**, na sua voz (pode ditar em áudio/texto corrido e depois só limpar) | 1,5h | **Você** | C preenchido |
| 6 | Direção visual: tipografia, cores das lentes, linha do tempo, layout A/B/C, responsivo | 2h | Claude | versão bonita |
| 7 | 4 componentes de interação + dados dos quizzes | 1,5h | Claude | desafios funcionando |
| 8 | Versão de impressão + capa + QR + geração do PDF | 1h | Claude | `diario.pdf` |
| 9 | Hospedagem, revisão final (texto, datas, nomes, gabaritos), envio no e-Disciplinas | 1h | **Você** + Claude | **entregue** |
| | **Total** | **11h** + 1h de folga | | |

**Blocos que podem correr em paralelo:** 3 e 5 (você) em paralelo com 1, 2, 6 e 7 (Claude). Na prática, o seu tempo real é de cerca de 4h.

**Marcos de segurança**
- **Hora 4:** tem que existir um PDF feio porém completo, com A/B de todas as estações. Se o resto der errado, esse PDF já é entregável.
- **Hora 9:** congelar funcionalidades. Daqui em diante, só texto e revisão.
- **Enviar até 22:00** de 25/09, com uma hora de margem sobre o fechamento das 23:59.

---

## 9. Lista de cortes (em ordem, se o tempo apertar)

1. Contador da estação 1 → vira texto simples.
2. Transições e animações.
3. Classificador com arrastar → vira clique em botões.
4. Versão mobile refinada (o professor provavelmente abre no desktop ou no PDF).
5. Hospedagem e QR → entregar só o PDF.
6. **Nunca cortar:** A/B/C de todas as estações, identificação na capa, PDF.

---

## 10. Critérios de pronto

- [ ] PDF abre, tem capa com identificação e formato declarado, e cobre as 6 aulas + palestra com A, B e C.
- [ ] Todo bloco C está na primeira pessoa e na sua voz, sem cara de texto gerado.
- [ ] Nenhuma informação conceitual contradiz os slides (conferir nomes, anos, gabaritos: 88%, Herzberg).
- [ ] Versão interativa abre no Chrome e no Safari, navega por teclado, e o link do QR funciona em janela anônima.
- [ ] Nada depende de internet para renderizar o PDF (fontes embutidas ou do sistema).
- [ ] Enviado no e-Disciplinas antes das 23:59 de 25/09/2026, e o envio aparece como "enviado para avaliação".

---

## 11. O que preciso de você para começar

1. **Nome completo, nº USP e turma** para a capa.
2. **A palestra do Leonardo Silveira (aula 4):** suas anotações, fotos de slides ou 5 frases do que lembra. Nos anexos só vieram TO-1, 2, 3, 5 e 6; se existir um TO-4, mande.
3. **A organização-caso** dos blocos B: qual é, e 5 a 10 fatos sobre ela (tamanho, quem manda, processos, um conflito, o que motiva o time).
4. **Material para os blocos C:** um desabafo por aula (áudio transcrito ou texto corrido serve). O que surpreendeu, o que incomodou, o que mudou na sua cabeça.
