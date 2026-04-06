# PolitiCompass — Prompt para Claude Code
> Documento completo de implementação

---

## Visão Geral

Quiz político de posicionamento ideológico com 50 afirmações. O usuário responde cada uma numa escala de 5 opções. Ao final, o sistema calcula sua posição num mapa bidimensional e classifica sua corrente ideológica.

---

## Stack

- **Arquivo único:** `index.html` com HTML + CSS + Vanilla JS embutidos
- **Zero dependências:** sem npm, sem frameworks, sem backend
- **Sem banco de dados:** nenhum dado do usuário é salvo ou transmitido
- **100% client-side:** resultado gerado localmente no browser

---

## Identidade Visual

- **Tema:** escuro
- **Cor primária:** azul profundo `#1E3A5F`
- **Acento:** dourado `#C9A84C`
- **Mapa político:** gradiente por quadrante
  - Superior esquerdo (Autoritário + Coletivista): vermelho `#8B0000`
  - Superior direito (Autoritário + Individualista): marrom `#8B4513`
  - Inferior esquerdo (Libertário + Coletivista): verde escuro `#006400`
  - Inferior direito (Libertário + Individualista): azul escuro `#00008B`
- **Tipografia:** Georgia ou serif para títulos — referencia filosofia e documentos históricos
- **Estilo:** sóbrio, acadêmico, sem gamification excessiva

---

## Sistema de Pontuação

Cada afirmação tem um vetor `{ x, y }` que define seu peso nos dois eixos:

**Eixo X — Econômico:**
- Positivo → empurra para individualista (mercado livre, direita econômica)
- Negativo → empurra para coletivista (Estado forte, esquerda econômica)

**Eixo Y — Social/Autoritário:**
- Positivo → empurra para autoritário (Estado controla comportamento)
- Negativo → empurra para libertário (indivíduo decide tudo)

**Escala de resposta:**
```
Discordo totalmente  → multiplica vetor por -2
Discordo             → multiplica vetor por -1
Neutro               → multiplica vetor por  0
Concordo             → multiplica vetor por +1
Concordo totalmente  → multiplica vetor por +2
```

A soma de todos os vetores ponderados gera a coordenada final `(X, Y)` do usuário.

Normalizar o resultado final para o intervalo `-10` a `+10` em cada eixo para exibição no mapa.

---

## As 50 Afirmações com Vetores

### Bloco A — Economia e Propriedade (9 afirmações)

```javascript
{
  id: 1,
  texto: "A terra e os recursos naturais pertencem a toda a humanidade, não podem ser propriedade permanente de ninguém.",
  vetor: { x: -2, y: 0 }
},
{
  id: 2,
  texto: "Toda riqueza acumulada por um indivíduo foi, em alguma medida, extraída do trabalho de outras pessoas.",
  vetor: { x: -2, y: 0 }
},
{
  id: 3,
  texto: "O Estado não tem legitimidade para cobrar impostos — isso é uma forma de coerção disfarçada de lei.",
  vetor: { x: 2, y: -1 }
},
{
  id: 4,
  texto: "Empresas estratégicas como energia, água e transporte devem ser controladas pelo governo, não pelo mercado.",
  vetor: { x: -2, y: 1 }
},
{
  id: 5,
  texto: "A herança é injusta — ninguém merece riqueza simplesmente por ter nascido na família certa.",
  vetor: { x: -1, y: 0 }
},
{
  id: 6,
  texto: "O mercado livre, sem intervenção, é o mecanismo mais eficiente para distribuir recursos numa sociedade.",
  vetor: { x: 2, y: 0 }
},
{
  id: 7,
  texto: "Bancos centrais e moeda fiduciária são instrumentos de controle do Estado sobre a economia — deveriam ser abolidos.",
  vetor: { x: 2, y: -2 }
},
{
  id: 8,
  texto: "É legítimo que o Estado limite o quanto uma pessoa pode acumular de riqueza.",
  vetor: { x: -2, y: 1 }
},
{
  id: 9,
  texto: "A propriedade privada só existe porque o Estado a protege — sem coerção estatal, ela não existiria.",
  vetor: { x: -1, y: 0 }
},
```

### Bloco B — Estado e Governança (9 afirmações)

```javascript
{
  id: 10,
  texto: "Um governo forte e centralizado é necessário para garantir ordem e progresso numa sociedade.",
  vetor: { x: -1, y: 2 }
},
{
  id: 11,
  texto: "A democracia representativa é uma ilusão — o povo elege, mas quem governa são os interesses do capital.",
  vetor: { x: -2, y: -1 }
},
{
  id: 12,
  texto: "Leis só são legítimas quando surgem do consentimento genuíno de todos os governados.",
  vetor: { x: 0, y: -2 }
},
{
  id: 13,
  texto: "Em situações de crise nacional, o governo tem o direito de suspender liberdades individuais temporariamente.",
  vetor: { x: 0, y: 2 }
},
{
  id: 14,
  texto: "O Estado deveria se limitar exclusivamente a proteger fronteiras, garantir contratos e punir crimes — nada além disso.",
  vetor: { x: 2, y: -1 }
},
{
  id: 15,
  texto: "Partidos políticos são inevitavelmente corrompidos pelo poder — a democracia direta é superior à representativa.",
  vetor: { x: 0, y: -2 }
},
{
  id: 16,
  texto: "Um líder forte que toma decisões difíceis vale mais do que um parlamento lento e indeciso.",
  vetor: { x: 0, y: 2 }
},
{
  id: 17,
  texto: "Toda autoridade política que não pode ser revogada pelo povo é ilegítima por definição.",
  vetor: { x: 0, y: -2 }
},
{
  id: 18,
  texto: "Serviços como segurança pública e justiça poderiam ser providos por empresas privadas com mais eficiência.",
  vetor: { x: 2, y: -2 }
},
```

### Bloco C — Liberdades Individuais e Comportamento (8 afirmações)

```javascript
{
  id: 19,
  texto: "O Estado não tem nenhum direito de legislar sobre o que um adulto faz com seu próprio corpo.",
  vetor: { x: 1, y: -2 }
},
{
  id: 20,
  texto: "O uso de drogas é uma questão de saúde pública, não de moralidade — criminalizar o usuário é um erro.",
  vetor: { x: 0, y: -2 }
},
{
  id: 21,
  texto: "A família tradicional — pai, mãe e filhos — é o núcleo fundamental da sociedade e deve ser protegida por lei.",
  vetor: { x: 0, y: 2 }
},
{
  id: 22,
  texto: "Nenhuma religião deve influenciar as leis de um Estado — a separação entre igreja e Estado é absoluta.",
  vetor: { x: 0, y: -2 }
},
{
  id: 23,
  texto: "O porte de armas é um direito individual inalienável — o Estado não pode proibir um cidadão de se defender.",
  vetor: { x: 1, y: -1 }
},
{
  id: 24,
  texto: "A liberdade de expressão é absoluta — nem discurso de ódio justifica censura pelo Estado.",
  vetor: { x: 1, y: -2 }
},
{
  id: 25,
  texto: "O comportamento sexual entre adultos consensuais não é assunto do governo nem da sociedade.",
  vetor: { x: 0, y: -2 }
},
{
  id: 26,
  texto: "Uma sociedade saudável precisa de valores morais compartilhados — o relativismo cultural a enfraquece.",
  vetor: { x: 0, y: 2 }
},
```

### Bloco D — Sociedade, Identidade e Cultura (8 afirmações)

```javascript
{
  id: 27,
  texto: "A nação é uma comunidade real com identidade, história e valores que merecem ser preservados ativamente.",
  vetor: { x: 0, y: 2 }
},
{
  id: 28,
  texto: "Políticas de cotas e ação afirmativa são formas de discriminação disfarçadas de justiça social.",
  vetor: { x: 1, y: 1 }
},
{
  id: 29,
  texto: "A cultura ocidental não é superior nem inferior a nenhuma outra — todo julgamento de valor entre culturas é etnocentrismo.",
  vetor: { x: -1, y: -1 }
},
{
  id: 30,
  texto: "Imigração irrestrita enfraquece a coesão social e ameaça a identidade cultural de um país.",
  vetor: { x: 0, y: 2 }
},
{
  id: 31,
  texto: "A mídia e as universidades são dominadas por uma visão de mundo que suprime perspectivas dissidentes.",
  vetor: { x: 1, y: 1 }
},
{
  id: 32,
  texto: "O progresso histórico exige que tradições obsoletas sejam abandonadas, mesmo que causem desconforto cultural.",
  vetor: { x: -1, y: -1 }
},
{
  id: 33,
  texto: "Uma nação tem o direito soberano de decidir quem entra e quem permanece em seu território.",
  vetor: { x: 0, y: 2 }
},
{
  id: 34,
  texto: "Movimentos sociais organizados são a principal força de transformação histórica — não líderes individuais nem mercados.",
  vetor: { x: -2, y: -1 }
},
```

### Bloco E — Geopolítica, Guerra e Relações Internacionais (9 afirmações)

```javascript
{
  id: 35,
  texto: "Um país tem o direito de intervir militarmente em outro para proteger populações oprimidas por seus próprios governos.",
  vetor: { x: 0, y: 2 }
},
{
  id: 36,
  texto: "Organizações supranacionais como ONU e FMI são instrumentos de dominação das potências sobre os países menores.",
  vetor: { x: 1, y: 1 }
},
{
  id: 37,
  texto: "O patriotismo é uma virtude — amar e priorizar sua nação não é egoísmo, é responsabilidade.",
  vetor: { x: 0, y: 2 }
},
{
  id: 38,
  texto: "Guerras são sempre resultado de interesses econômicos — nunca de valores ou ideologia.",
  vetor: { x: -2, y: 0 }
},
{
  id: 39,
  texto: "Fronteiras nacionais deveriam ser progressivamente abolidas em direção a uma governança global democrática.",
  vetor: { x: -1, y: -1 }
},
{
  id: 40,
  texto: "Um país economicamente forte não precisa de aliados — dependência externa é uma forma de vulnerabilidade estratégica.",
  vetor: { x: 1, y: 2 }
},
{
  id: 41,
  texto: "Sanções econômicas contra países autoritários prejudicam mais a população civil do que os governantes.",
  vetor: { x: 0, y: -1 }
},
{
  id: 42,
  texto: "Países ricos têm obrigação moral de transferir recursos para países pobres como reparação histórica.",
  vetor: { x: -2, y: 0 }
},
{
  id: 43,
  texto: "A paz mundial depende de um equilíbrio de poder entre nações — não de instituições internacionais.",
  vetor: { x: 1, y: 1 }
},
```

### Bloco F — Projetos de Lei (7 afirmações)
> Estas afirmações são apresentadas como votações em projetos de lei reais. O usuário aprova ou rejeita. A escala continua a mesma (-2 a +2).

```javascript
{
  id: 44,
  texto: "PL da Renda Básica Universal — Todo cidadão brasileiro, independente de renda ou emprego, recebe R$600 mensais do governo.",
  vetor: { x: -2, y: 1 }
},
{
  id: 45,
  texto: "PL do Porte de Armas — Cidadãos sem ficha criminal têm direito ao porte de arma de fogo em espaço público.",
  vetor: { x: 1, y: -1 }
},
{
  id: 46,
  texto: "PL da Semana de 4 Dias — A jornada de trabalho máxima semanal passa de 44 para 32 horas, sem redução de salário.",
  vetor: { x: -1, y: 0 }
},
{
  id: 47,
  texto: "PL do Imposto sobre Grandes Fortunas — Patrimônios acima de R$50 milhões pagam alíquota anual de 1,5% sobre o excedente.",
  vetor: { x: -2, y: 1 }
},
{
  id: 48,
  texto: "PL da Maioridade Penal — A maioridade penal é reduzida de 18 para 16 anos para crimes violentos.",
  vetor: { x: 0, y: 2 }
},
{
  id: 49,
  texto: "PL do Ensino Domiciliar — Famílias têm direito legal de educar os filhos em casa, sem obrigação de matrícula escolar.",
  vetor: { x: 1, y: -1 }
},
{
  id: 50,
  texto: "PL das Cotas no Setor Privado — Empresas com mais de 100 funcionários são obrigadas a manter mínimo de 30% de negros no quadro.",
  vetor: { x: -1, y: 1 }
},
```

---

## Fluxo do App

```
1. Tela de introdução
   → Explica os dois eixos brevemente
   → Botão "Iniciar"

2. Perguntas (1 a 43)
   → Uma afirmação por tela
   → Barra de progresso no topo
   → 5 opções clicáveis:
      [ Discordo totalmente ] [ Discordo ] [ Neutro ] [ Concordo ] [ Concordo totalmente ]
   → Botão voltar para corrigir resposta anterior

3. Bloco de PLs (44 a 50)
   → Interface levemente diferente — apresentar como "Você está no plenário"
   → Mesmas 5 opções mas com rótulos adaptados:
      [ Rejeito totalmente ] [ Rejeito ] [ Abstenho ] [ Aprovo ] [ Aprovo totalmente ]

4. Tela de resultado
   → Mapa cartesiano com ponto do usuário
   → Título da corrente ideológica
   → Descrição da corrente (5 linhas)
   → Pensador de referência com nome e frase icônica
   → Comparação com figuras históricas próximas no mapa
   → Botão compartilhar
```

---

## Mapa de Correntes Ideológicas

Usar a coordenada final normalizada `(X, Y)` para determinar o perfil:

```javascript
const perfis = [
  // Autoritário + Coletivista (X < 0, Y > 0)
  { nome: "Marxista-Leninista", xMin: -10, xMax: -5, yMin: 5, yMax: 10, pensador: "Lenin", frase: "O Estado é um instrumento de opressão de uma classe sobre outra." },
  { nome: "Socialista Autoritário", xMin: -5, xMax: -2, yMin: 4, yMax: 10, pensador: "Fidel Castro", frase: "A história me absolverá." },
  { nome: "Fascista", xMin: -3, xMax: 2, yMin: 7, yMax: 10, pensador: "Mussolini", frase: "Tudo no Estado, nada fora do Estado, nada contra o Estado." },

  // Autoritário + Individualista (X > 0, Y > 0)
  { nome: "Conservador Tradicional", xMin: 2, xMax: 7, yMin: 2, yMax: 7, pensador: "Edmund Burke", frase: "A sociedade é uma parceria entre os mortos, os vivos e os ainda por nascer." },
  { nome: "Nacionalista", xMin: -2, xMax: 4, yMin: 4, yMax: 8, pensador: "Bismarck", frase: "As grandes questões do tempo não se resolvem com discursos, mas com ferro e sangue." },
  { nome: "Neoconservador", xMin: 3, xMax: 8, yMin: 3, yMax: 7, pensador: "Irving Kristol", frase: "Um neoconservador é um liberal que foi assaltado pela realidade." },

  // Libertário + Coletivista (X < 0, Y < 0)
  { nome: "Anarcocomunista", xMin: -10, xMax: -5, yMin: -10, yMax: -5, pensador: "Kropotkin", frase: "O apoio mútuo é tão importante para a evolução quanto a competição." },
  { nome: "Socialista Libertário", xMin: -5, xMax: -2, yMin: -5, yMax: -2, pensador: "Rosa Luxemburgo", frase: "Quem não se move não percebe suas correntes." },

  // Libertário + Individualista (X > 0, Y < 0)
  { nome: "Anarcocapitalista", xMin: 7, xMax: 10, yMin: -10, yMax: -7, pensador: "Murray Rothbard", frase: "O Estado é uma gangue de ladrões em grande escala." },
  { nome: "Minarquista", xMin: 5, xMax: 9, yMin: -7, yMax: -3, pensador: "Ayn Rand", frase: "O único propósito do governo é proteger os direitos individuais." },
  { nome: "Libertário Clássico", xMin: 3, xMax: 7, yMin: -5, yMax: -2, pensador: "Friedrich Hayek", frase: "A liberdade não é simplesmente um bem que queremos — é a condição de todos os outros bens." },
  { nome: "Liberal Clássico", xMin: 2, xMax: 6, yMin: -3, yMax: 2, pensador: "John Locke", frase: "Os homens nascem livres e iguais — o poder político vem do consentimento dos governados." },

  // Centro
  { nome: "Social-Democrata", xMin: -4, xMax: 0, yMin: -2, yMax: 3, pensador: "John Rawls", frase: "Injustiças sociais e econômicas só são aceitáveis se beneficiam os mais desfavorecidos." },
  { nome: "Progressista Liberal", xMin: -2, xMax: 2, yMin: -3, yMax: 1, pensador: "John Stuart Mill", frase: "O único propósito do poder sobre qualquer membro de uma comunidade civilizada é impedir dano a outros." },
  { nome: "Centrista", xMin: -2, xMax: 2, yMin: -2, yMax: 2, pensador: "—", frase: "A virtude está no meio." },
]
```

> Usar o perfil cuja faixa `xMin/xMax/yMin/yMax` contenha a coordenada final do usuário. Em caso de empate ou borda, priorizar o perfil com centro geométrico mais próximo.

---

## Tela de Resultado — Elementos Obrigatórios

1. **Mapa cartesiano** (SVG ou Canvas)
   - Quatro quadrantes com gradiente de cor
   - Ponto azul brilhante na posição do usuário
   - Pontos cinza menores mostrando posição de pensadores históricos (Lenin, Hayek, Mussolini, Kropotkin, Burke, Rothbard, Rawls, Mill)
   - Labels nos eixos: "Coletivista ←→ Individualista" e "Autoritário ↕ Libertário"

2. **Título do perfil** — grande, em destaque
   - "Você é um **[Nome da Corrente]**"

3. **Descrição** — 5 linhas explicando a corrente sem julgamento de valor

4. **Pensador de referência**
   - Nome em destaque
   - Frase icônica em itálico

5. **Comparação histórica**
   - "Sua posição é próxima de: [Pensador A] (mais autoritário) · [Pensador B] (mais à esquerda)"

6. **Botão compartilhar**
   - Gera imagem via Canvas API com mapa + título + coordenadas
   - Texto padrão: "Fiz o PolitiCompass e sou [perfil]. Qual é o seu? [link]"

---

## Observações Técnicas

- Embaralhar a ordem das perguntas a cada sessão — evitar que o usuário memorize a sequência
- Não mostrar rótulos ideológicos durante o quiz — apenas no resultado
- Salvar respostas em `sessionStorage` para o botão "voltar" funcionar
- Não usar `localStorage` — nenhum dado persiste após fechar o browser
- O mapa deve ser responsivo — funcionar bem em mobile
- Barra de progresso deve mostrar número da pergunta atual e total: "Pergunta 23 de 50"

---

## O que NÃO construir

- Login ou conta
- Comparação entre amigos em tempo real
- Ranking público de correntes mais comuns
- Versão com menos perguntas
- Comentários ou fórum

---

*Documento gerado em 03/04/2026*
