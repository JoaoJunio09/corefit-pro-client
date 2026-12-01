# Padrão de layout para aplicativos, sistemas e SaaS

> Especificação neutra baseada na estrutura visual real do CorefitPro. O domínio pode mudar, mas composição, hierarquia, dimensões, responsividade e comportamento devem permanecer fiéis à implementação de referência.

## 1. Finalidade

Este documento define um **padrão de produto digital reutilizável**. O vocabulário é genérico, mas o CorefitPro é a referência canônica para decisões visuais: quando houver dúvida, prevalecem o layout, as proporções e os comportamentos observados na aplicação.

Ele pode ser usado como base para:

- sistemas administrativos;
- aplicativos internos;
- SaaS B2B ou B2C;
- CRMs e ERPs;
- portais de clientes, fornecedores ou colaboradores;
- plataformas de saúde, educação, construção, finanças ou serviços;
- sistemas de acompanhamento, operação e gestão.

O padrão separa três camadas:

1. **Estrutura estável:** shells, grids, hierarquia, componentes, espaçamento, responsividade e estados.
2. **Identidade configurável:** nome, logotipo, cores, tipografia de marca e imagens.
3. **Domínio substituível:** entidades, textos, métricas, permissões, dados e integrações.

Em um novo produto, preserve a primeira camada, configure a segunda e substitua a terceira.

---

## 1.1 Contrato de fidelidade ao CorefitPro

“Reutilizável” não significa redesenhar ou simplificar. Uma implementação fiel precisa manter estes contratos:

| Área | Contrato canônico |
|---|---|
| Container administrativo | centralizado, largura máxima de `1400px` |
| Página | fundo neutro, padding externo de `16px–24px` e respiro inferior de `48px–64px` |
| Header | sticky, topo `16px`, altura interna `72px`, raio `20px`, borda e sombra pequena |
| Hero | superfície elevada, raio `24px`, padding `32px`, decoração radial discreta |
| Painéis | superfície, borda fina, raio `20px`, sombra pequena |
| Cards de catálogo | raio `16px`, padding entre `16px` e `24px` |
| Botões textuais | formato pill (`99px`/`9999px`) |
| Controles | raio entre `8px` e `12px`, altura próxima de `44px–46px` |
| Tipografia | Inter no corpo e Manrope nos títulos/editorial |
| Grid do dashboard | uma coluna; `2fr/1fr` a partir de `1024px` |
| Navegação | links desktop a partir de `1024px`; menu abaixo disso |
| Densidade | informação rica, mas agrupada em superfícies com bastante espaço negativo |
| Movimento | `150ms–350ms`, deslocamentos máximos de `1px–3px` |

### Duas linguagens que coexistem na referência

O visual real não usa uma única paleta em todas as telas. A fidelidade exige preservar a relação entre duas linguagens:

1. **Backoffice operacional:** neutros frios, coral/vermelho como primária e laranja como acento.
2. **Experiência editorial e portal:** verdes profundos, verde-limão suave e neutros quentes em login, portal e algumas preferências.

Essas linguagens compartilham tipografia, raios, respiro, bordas e hierarquia. Em outro produto, as duas famílias podem receber novas cores, mas a diferença de papel entre “operação” e “experiência editorial” deve continuar.

### O que pode mudar sem perder fidelidade

- marca, logotipo e favicon;
- famílias de cor, desde que todos os papéis semânticos sejam mapeados;
- textos, entidades, ícones de domínio e imagens;
- dados, permissões, rotas e integrações.

### O que caracteriza perda de fidelidade

- trocar o header superior por sidebar sem decisão explícita de produto;
- remover o hero ou a coluna lateral do dashboard;
- transformar cards arredondados em tabelas densas por padrão;
- reduzir todos os raios ou eliminar o espaço negativo;
- usar uma única cor concreta em vez dos níveis primary/soft/alpha;
- ignorar as variações editoriais do login e do portal;
- consolidar breakpoints alterando o comportamento observado das páginas;
- omitir estados vazios, loading, erro ou confirmação.

---

## 2. Princípios do padrão

### 2.1 Clareza antes de decoração

- Cada tela deve deixar evidente onde o usuário está, o que está vendo e qual é a próxima ação.
- A ação principal deve ser única por bloco.
- Dados importantes recebem contraste; metadados permanecem discretos.
- Cor, texto, ícone e posição trabalham juntos.

### 2.2 Hierarquia previsível

Uma tela administrativa segue, em geral, esta ordem:

```text
Navegação global
→ Contexto da página
→ Ação principal
→ Filtros e busca
→ Conteúdo principal
→ Conteúdo secundário
→ Estados e feedback
```

### 2.3 Densidade equilibrada

- Use espaço negativo para separar assuntos.
- Agrupe dados relacionados em cards ou painéis.
- Evite um card para cada texto pequeno; cards representam unidades funcionais.
- Telas densas podem usar grids, mas devem virar uma coluna em viewports estreitos.

### 2.4 Tema como configuração

Componentes não conhecem cores concretas. Eles consomem tokens como `--ui-primary`, `--ui-surface` e `--ui-text-muted`.

### 2.5 Estados fazem parte do layout

Loading, erro, vazio, sem resultado, salvamento, sucesso e confirmação não são exceções. Todos devem ser desenhados junto com o estado carregado.

### 2.6 Uma estrutura para vários setores

Um card de “cliente”, “obra”, “paciente”, “curso” ou “contrato” é a mesma estrutura visual. Mudam dados, rótulos e ícones, não o sistema de layout.

---

## 3. Famílias de layout

O padrão possui quatro shells principais.

### 3.1 Shell de autenticação

Usado em login, cadastro, recuperação e convite.

```text
Desktop
┌──────────────────────────────┬──────────────────────────────┐
│ narrativa/identidade         │ entrada                      │
│ marca                        │ contexto curto               │
│ headline                     │ formulário                   │
│ proposta de valor            │ ajuda e validação            │
│ preview opcional             │ ação principal               │
│ rodapé institucional         │ rodapé legal                 │
└──────────────────────────────┴──────────────────────────────┘
```

- Duas colunas próximas de `1fr 1fr`.
- Lado narrativo com cor ou imagem de marca.
- Lado funcional com formulário estreito, entre `360px` e `420px`.
- No mobile, as colunas viram uma pilha e a narrativa é resumida.

### 3.2 Shell administrativo

Usado no backoffice e nas telas operacionais.

```text
Fundo da aplicação
└── Container central
    ├── Header global sticky
    └── Conteúdo da rota
        ├── Page header/hero
        ├── ações e filtros
        └── módulos da página
```

- Conteúdo com largura máxima de `1400px`.
- Header horizontal flutuante no desktop.
- Navegação recolhida em menu no mobile.
- Espaçamento consistente entre módulos.

### 3.3 Shell de detalhe ou fluxo

Usado em perfil de entidade, cadastro longo, edição, inspeção ou configuração.

```text
Header global
→ voltar/breadcrumb
→ identidade da entidade ou título do fluxo
→ tabs ou etapas opcionais
→ painéis temáticos
→ ações finais
```

O detalhe pode permanecer dentro do shell administrativo, sem abrir outro sistema visual.

### 3.4 Shell de portal

Usado por clientes, alunos, compradores, fornecedores ou colaboradores.

- Menor densidade que o backoffice.
- Navegação reduzida.
- Saudação e contexto atual no topo.
- Uma ação ou tarefa principal em destaque.
- Progresso e próximos passos visíveis.
- Detalhes complexos aparecem sob demanda.

---

## 4. Anatomia global

### 4.1 Container

```css
.ui-app-shell {
  min-height: 100svh;
  padding: 1.5rem 1rem 3rem;
  background: var(--ui-bg);
  color: var(--ui-text-primary);
}

.ui-container {
  width: 100%;
  max-width: var(--ui-content-max);
  margin-inline: auto;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
```

Regras:

- largura máxima padrão: `1400px`;
- padding lateral: `16px` no mobile e `24px` em telas maiores;
- gap vertical entre módulos: `24px`;
- não criar larguras máximas diferentes sem necessidade funcional;
- usar `min-width: 0` em filhos de grid/flex que contêm texto ou mídia.

### 4.2 Header global

```text
Header
├── marca/produto
├── navegação principal
└── ações
    ├── tema
    ├── perfil
    ├── sessão
    └── menu mobile
```

Especificação:

| Propriedade | Valor padrão |
|---|---:|
| Altura interna | `72px` |
| Posição | `sticky` |
| Distância do topo | `16px` |
| Raio | `20px` |
| Padding horizontal | `16px` a `24px` |
| Navegação desktop | a partir de `1024px` |
| Perfil completo | a partir de `768px` |
| Menu compacto | abaixo de `1024px` |

### 4.3 Cabeçalho de página

Use esta anatomia:

```text
Eyebrow opcional
Título H1
Descrição curta
Ações à direita ou em linha separada
```

- Um único `h1` por visão.
- Descrição com até duas linhas.
- Ação primária próxima ao título quando inicia o principal fluxo da página.
- Eyebrow em caixa alta para indicar seção, contexto ou categoria.

### 4.4 Ritmo espacial

| Relação | Espaço recomendado |
|---|---:|
| ícone → texto | `8px` |
| label → campo | `8px` |
| título → descrição | `8px` a `12px` |
| campos relacionados | `16px` |
| grupos do formulário | `24px` |
| módulos de página | `24px` a `32px` |
| padding de card | `16px` a `24px` |
| padding de painel principal | `24px` a `32px` |

---

## 5. Design tokens

O arquivo [`templates/app-theme-template.css`](./templates/app-theme-template.css) contém uma implementação pronta.

### 5.1 Categorias

```text
Tokens globais
├── tipografia
├── geometria
├── espaçamento
├── movimento
├── dimensões estruturais
└── z-index

Tokens por tema
├── superfícies
├── texto
├── bordas
├── marca
├── foco
├── status
├── feedback
└── áreas editoriais
```

### 5.1.1 Baseline cromático canônico

Os valores abaixo reproduzem a implementação atual e são a referência para validar fidelidade.

#### Backoffice — light e dark

| Papel | Light | Dark |
|---|---:|---:|
| fundo | `#F4F5F7` | `#0B0D10` |
| superfície | `#FFFFFF` | `#15181E` |
| superfície hover | `#F8F9FA` | `#1C2027` |
| superfície elevada | `#FFFFFF` | `#1F232B` |
| primária | `#E84833` | `#F0533C` |
| primária hover | `#D63925` | `#FF6A54` |
| primária suave | `#FDECEA` | `rgba(240,83,60,.15)` |
| acento | `#FF8A00` | `#FFA033` |
| texto principal | `#111418` | `#F8F9FA` |
| texto secundário | `#565E68` | `#9AA4B0` |
| texto muted | `#9AA4B0` | `#646E7A` |
| borda | `#E6E9EE` | `#222730` |
| borda forte | `#D1D7E0` | `#333945` |

#### Estados

| Estado | Light | Dark |
|---|---:|---:|
| concluído | `#10B981` / `#D1FAE5` | `#10B981` / verde 15% |
| em andamento | `#F59E0B` / `#FEF3C7` | `#F59E0B` / âmbar 15% |
| pendente | `#94A3B8` / `#F1F5F9` | `#64748B` / slate 15% |
| alerta alto | `#EF4444` / `#FEE2E2` | `#F87171` / vermelho 15% |
| alerta médio | `#F59E0B` / `#FEF3C7` | `#FBBF24` / amarelo 15% |

#### Login editorial

O login atual é uma composição própria e não alterna sua paleta com o tema global.

| Papel | Valor canônico |
|---|---:|
| superfície de entrada | `#F5F4EE` |
| texto escuro | `#1C241E` |
| painel narrativo | `#15392B` |
| texto sobre painel | `#F7F8ED` |
| acento editorial | `#D0ED84` |
| texto editorial secundário | `#BDCDBF` |
| ação principal | `#244D35` |
| ação hover | `#346645` |
| campo | `#FFFEFA` |
| borda do campo | `#D7DBD0` |

#### Portal do usuário

| Papel | Valor canônico |
|---|---:|
| hero | `#224634` |
| texto do hero | `#F5F6EB` |
| texto secundário do hero | `#BDCDB8` |
| CTA do portal | `#C8E98B` |
| texto sobre CTA | `#203724` |
| barra de progresso | `#9BC56C` |
| status concluído | família `#91B866`–`#94B866` |

#### Preferências e foco auxiliar

Configurações usa `#92B770` para tabs e foco, enquanto o foco global legado usa `#84AA62`. Esses verdes fazem parte do caráter atual. Em uma base nova, transforme-os em tokens próprios; não os descarte silenciosamente nem os substitua pela primária sem comparar visualmente.

### 5.2 Superfícies

| Token | Papel |
|---|---|
| `--ui-bg` | fundo geral |
| `--ui-surface` | cards e painéis |
| `--ui-surface-hero` | hero e destaques neutros |
| `--ui-surface-hover` | hover semântico |
| `--ui-surface-elevated` | header, modal e popover |

Não use a cor primária como fundo geral. Ela deve destacar ações e estados selecionados.

### 5.3 Marca

| Token | Papel |
|---|---|
| `--ui-primary` | CTA, seleção e progresso |
| `--ui-primary-hover` | hover do CTA |
| `--ui-primary-soft` | fundo de item selecionado |
| `--ui-primary-alpha` | halo, sombra e decoração |
| `--ui-accent` | destaque secundário |
| `--ui-on-primary` | conteúdo sobre a cor primária |

### 5.4 Texto

| Token | Papel |
|---|---|
| `--ui-text-primary` | títulos e dados principais |
| `--ui-text-secondary` | corpo e metadados relevantes |
| `--ui-text-muted` | legendas e conteúdo terciário |

### 5.5 Geometria

```css
--ui-radius-sm: 8px;
--ui-radius-md: 12px;
--ui-radius-lg: 16px;
--ui-radius-xl: 20px;
--ui-radius-hero: 24px;
--ui-radius-full: 9999px;
```

Use:

- `8px`: input e controle;
- `12px`: busca, filtro e card compacto;
- `16px`: card de catálogo;
- `20px`: painel e modal;
- `24px`: hero;
- `full`: pill, avatar e botão circular.

### 5.6 Espaçamento

```css
--ui-space-xs: 4px;
--ui-space-sm: 8px;
--ui-space-md: 16px;
--ui-space-lg: 24px;
--ui-space-xl: 32px;
--ui-space-2xl: 48px;
```

### 5.7 Sombras

- `--ui-shadow-sm`: card e header;
- `--ui-shadow-md`: modal e superfície elevada;
- `--ui-shadow-floating`: elementos sobrepostos.

Sombras devem reforçar a hierarquia criada por superfícies e bordas, não substituí-la.

### 5.8 Movimento

```css
--ui-transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
--ui-transition-normal: 250ms cubic-bezier(0.4, 0, 0.2, 1);
--ui-transition-slow: 350ms cubic-bezier(0.4, 0, 0.2, 1);
```

- hover: fast;
- abertura/fechamento: normal;
- tema e entrada de página: slow;
- deslocamentos limitados a `1px–3px`.

---

## 6. Tipografia

### 6.1 Famílias padrão

```css
--ui-font-body: 'Inter', sans-serif;
--ui-font-heading: 'Manrope', sans-serif;
--ui-font-mono: 'JetBrains Mono', monospace;
```

Elas podem ser substituídas desde que a nova fonte preserve legibilidade e métricas semelhantes.

### 6.2 Escala

| Papel | Tamanho | Peso |
|---|---:|---:|
| título editorial | `clamp(2.5rem, 4.5vw, 4.5rem)` | 700/800 |
| título da página | `1.75rem–1.875rem` | 700 |
| título do painel | `1.05rem–1.15rem` | 600/700 |
| título do card | `0.95rem–1.05rem` | 600 |
| corpo | `0.9rem–0.95rem` | 400/500 |
| texto pequeno | `0.75rem–0.85rem` | 500/600 |
| eyebrow | `0.5rem–0.625rem` | 600/700 |

### 6.3 Regras

- títulos usam a fonte de heading;
- controles e textos usam a fonte de body;
- dados técnicos e códigos podem usar mono;
- evite mais de três pesos por tela;
- use `letter-spacing` negativo leve apenas em títulos;
- use caixa alta e tracking maior somente em eyebrows, tags e rótulos curtos.

---

## 7. Biblioteca de componentes

### 7.1 Botões

| Variante | Uso |
|---|---|
| primary | principal ação do bloco |
| secondary | alternativa com borda |
| ghost | ação discreta ou navegação local |
| danger | operação destrutiva |
| icon | ação compacta com `aria-label` |

Padrão visual:

- altura mínima próxima de `40px–44px`;
- formato pill para botões textuais;
- botão circular entre `36px` e `40px`;
- CTA com `--ui-primary` e `--ui-on-primary`;
- hover com mudança de cor e, no máximo, `translateY(-1px)`;
- disabled com opacidade reduzida e cursor apropriado.

### 7.2 Painel

```tsx
<section className="ui-panel">
  <header className="ui-panel__header">
    <h2>Título</h2>
    <div>{/* ação opcional */}</div>
  </header>
  <div className="ui-panel__body">Conteúdo</div>
</section>
```

- superfície padrão;
- borda fina;
- raio `20px`;
- sombra pequena;
- divisor entre header e body quando necessário.

### 7.3 Card de catálogo

```text
Card
├── mídia/avatar opcional
├── título e descrição
├── metadados/badges
├── status ou progresso
└── ações
```

- raio `16px`;
- padding `16px–24px`;
- hover discreto;
- ação principal acessível sem depender de hover;
- texto longo truncado de forma previsível.

### 7.4 Métrica

```text
rótulo pequeno
valor forte
comparação ou unidade
```

- não usar cor de marca em todos os valores;
- reservar a cor para tendência, seleção ou significado;
- unidades e comparações usam texto secundário.

### 7.5 Busca

- ícone à esquerda;
- raio `12px`;
- fundo de superfície;
- borda neutra;
- foco com borda primária e halo `3px`;
- largura fluida;
- botão de limpar quando houver texto.

### 7.6 Filtros e tabs

- grupo em cápsula neutra;
- item ativo com fundo primário suave e texto primário;
- scroll horizontal em telas pequenas;
- tabs semânticas usam `tablist`, `tab`, `tabpanel` e navegação por teclado.

### 7.7 Badges e status

| Estado | Tratamento |
|---|---|
| concluído/sucesso | verde semântico |
| em andamento/atenção | âmbar |
| pendente/neutro | cinza ou azul neutro |
| erro/alto risco | vermelho semântico |
| selecionado | cor primária da marca |

Status deve combinar cor com texto, ícone ou forma.

### 7.8 Lista rica

```text
linha
├── avatar/ícone
├── informação principal (flexível)
├── metadados secundários
├── status
└── ação/chevron
```

Abaixo de `640px`, metadados não essenciais podem ser ocultados. Nome, status e ação devem permanecer.

### 7.9 Formulários

- campos agrupados por assunto em painéis;
- label acima do controle;
- ajuda abaixo em texto muted;
- altura mínima de `44px`;
- grid de 2 ou 3 colunas no desktop;
- uma coluna no mobile;
- unidades podem ficar dentro do campo à direita;
- uploads exibem nome, preview, formatos e fallback;
- ações finais colocam cancelar antes de salvar;
- usar `fieldset disabled` durante salvamento.

### 7.10 Modal

```text
Overlay
└── Dialog
    ├── header + fechar
    ├── conteúdo
    └── ações
```

- overlay preto entre 40% e 55%;
- largura de `440px` para confirmação;
- largura de `640px` para formulário ou detalhe;
- raio `20px`;
- body rolável quando necessário;
- nome do item repetido em exclusões;
- foco contido dentro do dialog em implementação de produção.

### 7.11 Feedback e empty state

Todo módulo deve incluir:

1. loading;
2. erro e retry;
3. vazio inicial e CTA;
4. busca sem resultado;
5. conteúdo;
6. salvamento;
7. sucesso ou falha da mutação.

### 7.12 Mídia

- `object-fit: cover` em conteúdo editorial;
- `object-fit: contain` em demonstração técnica;
- `aspect-ratio` para evitar layout shift;
- `loading="lazy"` em mídia não crítica;
- placeholder quando o recurso não existir;
- suporte separado para imagem, vídeo direto e embed;
- texto alternativo adequado.

---

## 8. Templates de páginas

Os templates abaixo são abstrações diretas das páginas existentes. A entidade pode mudar, mas a ordem dos blocos e suas relações devem permanecer.

| Template | Estrutura canônica que deve ser preservada |
|---|---|
| Autenticação | split-screen editorial, narrativa à esquerda e formulário estreito à direita |
| Dashboard | hero de métricas, coluna principal `2fr` e lateral `1fr` |
| Catálogo de entidades | CTA, busca, cards auto-fill, progresso/status e detalhe dedicado |
| Biblioteca de modelos | busca, cards em até 3 colunas, detalhe e builder |
| Catálogo visual | tabs, busca, mídia, cards em até 4 colunas e modal |
| Detalhe de entidade | voltar, hero de identidade, tabs, faixa de contexto, dados, mídia e planejamento |
| Formulário longo | header de retorno, painéis temáticos, grids e ações finais |
| Histórico | filtro, cards paginados, métricas e galeria no detalhe |
| Configurações | título editorial, tabs, um painel e logout separado |
| Portal | saudação, destaque do dia, progresso, contexto, semana e detalhe |

### 8.1 Dashboard operacional

```text
Header global
Hero de visão geral
├── título e contexto
├── métricas principais
└── progresso/indicador
Grid 2fr / 1fr
├── coluna principal
│   ├── lista operacional
│   └── gráfico/ritmo/período
└── coluna lateral
    ├── CTA
    ├── alertas
    └── atividade recente
```

No mobile, o grid vira uma coluna. A ordem de leitura deve colocar operação antes de atividade secundária.

### 8.2 Catálogo ou biblioteca

```text
Page header + criar
Busca + filtros/tabs
Grid de cards
Paginação/carregamento
Empty state
Modal ou página de detalhes
```

Aplicações: clientes, projetos, produtos, cursos, documentos, imóveis, contratos ou tarefas.

### 8.3 Detalhe de entidade

```text
Voltar
Hero compacto
├── avatar/imagem
├── nome
├── status
└── tags
Tabs opcionais
Faixa de contexto e progresso
Painéis de dados
Galeria ou documentos
Linha do tempo/planejamento
Ações de edição
```

### 8.4 Formulário longo

```text
Voltar
Eyebrow + título + instrução
Painel 1: informações básicas
Painel 2: acesso/configuração
Painel 3: dados específicos
Painel 4: mídia/anexos
Ações finais
```

Use página dedicada quando houver muitos campos, cálculos, upload ou mais de dois agrupamentos. Use modal para formulários curtos.

### 8.5 Histórico e comparação

```text
Título
Filtro de entidade/período
Resultados em cards ou tabela
Paginação
Detalhe da ocorrência
├── métricas
├── anexos
└── observações
```

### 8.6 Catálogo visual com mídia

- tabs por origem/categoria;
- busca;
- grid responsivo de cards;
- mídia com overlay e badges;
- favorito opcional;
- modal de detalhes;
- formulário com preview;
- fallback quando foto ou vídeo não existe.

### 8.7 Configurações

```text
Título de conta/preferências
Tabs
├── perfil
├── segurança
├── aparência
└── integrações opcionais
Painel único
Mensagens de feedback
Ação de encerrar sessão separada
```

### 8.8 Hub de recursos

Use cards-link para recursos menos frequentes. Cada card contém ícone, título, descrição e affordance de navegação.

### 8.9 Portal do usuário final

```text
Header compacto
Saudação e período
Destaque do dia/próxima ação
Progresso
Resumo do plano/contrato/processo
Próximos itens
Detalhe sob demanda
Rodapé curto
```

---

## 9. Responsividade

### 9.1 Breakpoints canônicos por módulo

A referência usa breakpoints locais, escolhidos conforme a densidade de cada tela. Para máxima fidelidade, preserve-os:

| Módulo | Breakpoints usados | Comportamento principal |
|---|---|---|
| Header | `480`, `768`, `1024px` | logo menor; perfil expandido; navegação desktop |
| Login | `620`, `850px` | resumo mobile; ajuste da proporção das colunas |
| Dashboard | `640`, `768`, `1024px` | metadados; hero lado a lado; grid `2fr/1fr` |
| Catálogo/detalhe principal | `480`, `640`, `700`, `960`, `1024px` | formulários, calendário, contexto e detalhe |
| Biblioteca de modelos | `640`, `768`, `1024px` | toolbar e grid de 1/2/3 colunas |
| Catálogo visual | `520`, `640`, `900`, `1024`, `1280px` | formulários, header, toolbar e grid de 1/2/3/4 colunas |
| Histórico | `600`, `1000px` | cards 1/2/4 colunas e detalhe responsivo |
| Configurações | `600px` | formulário em uma coluna |
| Portal | `650`, `1050px` | overview empilhado e semana 2/4/7 colunas |

Uma biblioteca futura pode nomear faixas como `sm`, `md`, `lg`, `xl` e `2xl`, mas não deve alterar os pontos de quebra sem reproduzir os mesmos resultados visuais.

### 9.2 Comportamentos obrigatórios

- header desktop vira menu abaixo de `1024px`;
- grid principal `2fr/1fr` vira uma coluna;
- catálogos evoluem de 1 para 2, 3 e 4 colunas;
- formulários viram uma coluna abaixo de `640px`;
- tabs podem rolar horizontalmente;
- modal usa `width: min(100%, limite)`;
- textos e mídia nunca ultrapassam o viewport;
- ações essenciais não desaparecem;
- alvos de toque ficam próximos de `44px`.

### 9.3 Viewports mínimos de teste

- `375px`;
- `480px`;
- `640px`;
- `768px`;
- `1024px`;
- `1280px`;
- `1440px`;
- temas claro e escuro em todas as larguras.

Além dos tamanhos fixos, teste imediatamente abaixo e acima de cada breakpoint do módulo. Exemplo: `1023px` e `1024px` no header/dashboard.

---

## 10. Temas e identidade

### 10.1 O layout não depende da marca

Trocar de setor não deve exigir mudanças em:

- grids;
- dimensões;
- hierarquia;
- componentes;
- responsividade;
- raios;
- sombras;
- estados;
- anatomia das páginas.

Isso não significa reduzir toda a aplicação a uma única cor primária. Para manter fidelidade ao CorefitPro, configure separadamente:

- identidade operacional do backoffice;
- identidade editorial da autenticação;
- identidade contextual do portal;
- cores semânticas de status;
- acentos auxiliares de preferência e foco.

### 10.2 O que configura a marca

- `--ui-primary`;
- `--ui-primary-hover`;
- `--ui-primary-soft`;
- `--ui-primary-alpha`;
- `--ui-accent`;
- `--ui-editorial-*` para autenticação;
- `--ui-portal-*` para o portal;
- `--ui-preference-accent` e `--ui-focus-outline` para os acentos auxiliares;
- logotipo light/dark;
- favicon;
- conteúdo e imagens.

Uma troca fiel de identidade substitui a **família completa** desses tokens. Alterar apenas `--ui-primary` deixa o produto visualmente híbrido.

### 10.3 Exemplo de paleta setorial

Uma empresa de construção pode usar azul-petróleo e dourado sem alterar o layout:

```css
html[data-theme='light'] {
  --ui-primary: #1F4E5F;
  --ui-primary-hover: #173D4B;
  --ui-primary-soft: #E8F1F4;
  --ui-primary-alpha: rgba(31, 78, 95, 0.12);
  --ui-accent: #C58A2A;
}

html[data-theme='dark'] {
  --ui-primary: #63A7B8;
  --ui-primary-hover: #7CBAC8;
  --ui-primary-soft: rgba(99, 167, 184, 0.16);
  --ui-primary-alpha: rgba(99, 167, 184, 0.12);
  --ui-accent: #E2B35B;
}
```

### 10.4 Cores de status não são cores de marca

Verde de sucesso, âmbar de atenção e vermelho de erro devem continuar semânticos. Só altere essas famílias quando houver justificativa de contraste ou uma convenção de domínio.

### 10.5 Assets de marca

Prepare:

- logotipo para fundo claro;
- logotipo para fundo escuro;
- versão monocromática;
- símbolo isolado;
- favicon;
- preferencialmente SVG, com PNG como fallback.

---

## 11. Interação, estados e acessibilidade

### 11.1 Interação

- hover e foco entre `150ms` e `250ms`;
- mudança de tema até `350ms`;
- entrada de página por fade discreto;
- progresso com transição suave;
- nenhuma animação infinita em área de trabalho;
- respeitar `prefers-reduced-motion`.

### 11.2 Acessibilidade

- um `h1` por visão;
- landmarks semânticos (`header`, `nav`, `main`, `section`, `footer`);
- `aria-current` na navegação ativa;
- `aria-expanded` no menu;
- `aria-label` em botões só com ícone;
- `role="status"` para loading/sucesso;
- `role="alert"` para falha;
- labels associados aos inputs;
- tabs com semântica e teclado;
- cards clicáveis acessíveis por teclado;
- contraste WCAG AA;
- foco visível em ambos os temas;
- status não depende apenas de cor;
- confirmação para ações destrutivas.

---

## 12. Arquitetura de front-end recomendada

```text
src/
├── app/
│   ├── App.tsx
│   ├── routes.tsx
│   └── providers.tsx
├── ui/
│   ├── assets/
│   ├── components/
│   ├── layouts/
│   └── styles/
│       ├── tokens.css
│       ├── theme-light.css
│       ├── theme-dark.css
│       ├── reset.css
│       ├── primitives.css
│       └── utilities.css
├── features/
│   └── feature-name/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       ├── models/
│       ├── FeaturePage.tsx
│       └── FeaturePage.css
└── main.tsx
```

### 12.1 Responsabilidades

| Camada | Responsabilidade |
|---|---|
| página | composição visual e semântica |
| hook controlador | estado, consultas, filtros e eventos |
| serviço | comunicação externa |
| modelos | contratos de dados |
| UI | componentes sem conhecimento do domínio |
| tema | identidade e semântica visual |

### 12.2 Regra de portabilidade

Uma feature deve permitir trocar hook, serviço e modelos sem reescrever a estrutura visual. Componentes de UI não importam serviços diretamente.

### 12.3 Providers usuais

```text
Root
├── ErrorBoundary
├── Query/Data Provider
├── Router
├── Auth Provider
├── Domain/Account Provider
└── Theme Provider
```

### 12.4 Rotas

Separe:

- públicas;
- autenticação;
- área administrativa;
- portal;
- rotas por permissão;
- fallback/404.

---

## 13. Convenções de implementação

### 13.1 CSS

- prefixo genérico `ui-*` para primitivas;
- prefixo da feature para estilos locais;
- modificadores `--primary`, `--danger` etc.;
- estados `is-active`, `is-loading`, `is-completed`;
- tokens com nomes semânticos;
- evitar cores hexadecimais dentro de componentes;
- evitar estilos compartilhados escondidos em CSS de páginas.

### 13.2 Componentes

- componentes genéricos recebem conteúdo por props/children;
- ícones não definem regra de negócio;
- `Button`, `Panel`, `StatusPill`, `Modal` e `Feedback` devem ser compartilhados;
- página pode compor componentes sem criar abstração prematura para cada `div`.

### 13.3 Ícones

- estilo linear;
- `16px–24px`;
- stroke próximo de `2`;
- biblioteca única por projeto quando possível;
- ícones decorativos com `aria-hidden`;
- ícones funcionais com nome acessível.

---

## 14. Processo para iniciar um novo sistema

### Etapa 1 — Fundação

1. instalar fontes;
2. copiar os tokens;
3. configurar temas;
4. criar reset e primitivas;
5. implementar AppShell e Header;
6. criar Button, Panel, Feedback, Modal e Status.

### Etapa 2 — Identidade

1. configurar marca e logotipo;
2. definir primary e accent;
3. validar contraste light/dark;
4. configurar tokens editoriais;
5. criar favicon e versões de logo.

### Etapa 3 — Arquitetura

1. configurar providers;
2. separar rotas públicas e protegidas;
3. definir permissões;
4. criar feature folders;
5. manter serviço e domínio fora da UI.

### Etapa 4 — Templates

Implemente nesta ordem:

1. autenticação;
2. shell administrativo;
3. dashboard;
4. catálogo principal;
5. detalhe da entidade;
6. formulário longo;
7. histórico;
8. configurações;
9. portal.

### Etapa 5 — Estados

Para cada página, implementar loading, erro, vazio, sem resultado, carregado, salvando e confirmação.

### Etapa 6 — QA

Validar responsividade, temas, teclado, contraste, overflow, erros de API, mídia ausente e conteúdo longo.

---

## 15. Receita de página administrativa

```tsx
export default function EntityPage() {
  return (
    <div className="ui-app-shell">
      <div className="ui-container">
        <AppHeader active="entities" />

        <main className="feature-page">
          <header className="feature-page__heading">
            <div>
              <span className="ui-eyebrow">OPERAÇÃO</span>
              <h1 className="ui-h1">Entidades</h1>
              <p className="ui-body">Descrição curta da função da página.</p>
            </div>
            <button className="ui-btn ui-btn--primary">Nova entidade</button>
          </header>

          <div className="feature-page__toolbar">
            {/* busca e filtros */}
          </div>

          <section className="feature-page__grid">
            {/* cards ou estado vazio */}
          </section>
        </main>
      </div>
    </div>
  );
}
```

---

## 16. Checklist de qualidade

### Estrutura

- [ ] O shell correto foi usado.
- [ ] O container respeita `1400px`.
- [ ] Existe apenas um `h1`.
- [ ] A ação primária é clara.
- [ ] Módulos seguem o ritmo de `24px–32px`.

### Tema

- [ ] Não há cor de marca escrita diretamente no componente.
- [ ] Light e dark mantêm a mesma hierarquia.
- [ ] Logo funciona em ambos os temas.
- [ ] Status continuam semânticos.
- [ ] Foco possui contraste.

### Componentes

- [ ] Cards usam borda e sombra discretas.
- [ ] Botões usam a variante correta.
- [ ] Inputs têm estado de foco.
- [ ] Modais possuem header, body e ações.
- [ ] Tabelas/listas possuem alternativa mobile.

### Estados

- [ ] Loading.
- [ ] Erro com retry.
- [ ] Vazio inicial.
- [ ] Busca sem resultado.
- [ ] Salvando/disabled.
- [ ] Sucesso/falha.
- [ ] Confirmação destrutiva.

### Responsividade

- [ ] `375px` sem overflow horizontal.
- [ ] Header mobile funcional.
- [ ] Grids colapsam corretamente.
- [ ] Ações essenciais permanecem visíveis.
- [ ] Modal cabe no viewport.
- [ ] Conteúdo longo não quebra cards.

### Acessibilidade

- [ ] Navegação completa por teclado.
- [ ] Foco visível.
- [ ] Labels e ARIA adequados.
- [ ] Contraste AA.
- [ ] Imagens com texto alternativo.
- [ ] Status não dependem apenas de cor.

---

## 17. Implementação de referência neste repositório

Esta seção apenas relaciona o padrão neutro ao código existente. A especificação acima não depende dos nomes ou do domínio atual.

### Fundação

| Conceito do padrão | Implementação atual |
|---|---|
| tokens light | `src/styles/light.css` |
| tokens dark | `src/styles/dark.css` |
| reset e tipografia | `src/styles/globals.css` |
| header | `src/layouts/Header.tsx` e `Header.css` |
| roteamento e providers | `src/App.tsx` e `src/main.tsx` |
| tema persistido | `src/context/ThemeContext.tsx` |
| autorização | `src/components/ProtectedRoute.tsx` |
| feedback | `src/components/LoadFeedback.tsx` |
| mídia | `src/components/ExerciseMedia.tsx` |

### Templates implementados

| Template neutro | Implementação atual |
|---|---|
| autenticação dividida | `src/pages/Login` |
| dashboard operacional | `src/pages/Dashboard` |
| catálogo + detalhe | `src/pages/Alunos` |
| biblioteca/builder | `src/pages/Treinamentos` |
| catálogo visual | `src/pages/Exercicios` |
| histórico e comparação | `src/pages/AvaliacoesFisicas` |
| configurações | `src/pages/Configuracoes` |
| hub de recursos | `src/pages/Mais` |
| portal | `src/pages/AlunoPortal` |

### Mapeamento de classes legado → padrão neutro

| Atual | Padrão recomendado |
|---|---|
| `cf-app-wrapper` | `ui-app-shell` |
| `cf-container` | `ui-container` |
| `cf-btn` | `ui-btn` |
| `cf-panel` | `ui-panel` |
| `cf-h1`, `cf-h2` | `ui-h1`, `ui-h2` |
| `cf-text-body` | `ui-body` |
| `cf-status-pill` | `ui-status` |
| `--cf-*` | `--ui-*` |

Não é obrigatório renomear o projeto atual. O prefixo neutro deve ser adotado ao criar uma biblioteca ou aplicação nova.

### Ajustes recomendados para portabilidade

1. Extrair primitivas hoje presentes em `Dashboard.css` para `ui/styles/primitives.css`.
2. Mover raios, espaços e transições para `tokens.css` global.
3. Tokenizar cores fixas das telas editoriais e do portal.
4. Criar versões light/dark da marca.
5. Manter hooks e serviços fora dos componentes genéricos.
6. Centralizar os breakpoints sem alterar os valores e comportamentos canônicos da tabela deste documento.

Os ajustes são organizacionais. Eles não autorizam mudanças visuais. Ao extrair ou renomear CSS, compare antes/depois nas mesmas dimensões e preserve exatamente valores computados, ordem dos blocos e comportamento responsivo.

### Matriz de conformidade visual

Use esta matriz ao implementar o padrão em outro repositório:

| Verificação | Fonte canônica | Critério de aprovação |
|---|---|---|
| shell e container | `Dashboard.css` | largura, padding e gap equivalentes |
| header | `Header.tsx` / `Header.css` | mesma altura, raio, sticky e mudança mobile |
| hero e dashboard | `Dashboard.tsx` / `Dashboard.css` | mesma hierarquia e grid `2fr/1fr` |
| catálogo de pessoas/entidades | `AlunosPage.*` | cards, busca, progresso e detalhe equivalentes |
| formulário longo | cadastro/avaliação em `AlunosPage.tsx` | painéis, grids, mídia e ações na mesma ordem |
| biblioteca | `Treinamentos.*` | cards 1/2/3 colunas, detalhe e builder |
| catálogo de mídia | `Exercicios.*` | tabs, cards 1/2/3/4, overlay e modal |
| histórico | `HistoricoAvaliacoesPage.*` | filtro, cards, paginação e detalhe |
| autenticação | `Login.*` | split-screen, proporção, tipografia e paleta editorial |
| portal | `AlunoPortal.*` | overview, hero, progresso, semana e detalhe |
| configurações | `Configuracoes.*` | tabs, painel único, swatches e logout externo |

### Regra de comparação

Uma migração ou adaptação é fiel quando:

1. o screenshot da estrutura, sem considerar textos e marca, mantém a mesma composição;
2. os elementos mudam de coluna nos mesmos pontos de quebra;
3. cards, painéis e controles possuem dimensões e raios equivalentes;
4. a hierarquia de contraste permanece igual em light e dark;
5. paletas operacionais e editoriais continuam distintas;
6. nenhum estado funcional desaparece.

---

## 18. Critério de sucesso

O padrão está corretamente aplicado quando produtos de setores diferentes podem usar a mesma biblioteca e apresentam:

- shells e grids consistentes;
- mesma hierarquia e ritmo espacial;
- componentes e estados previsíveis;
- responsividade equivalente;
- temas claros e escuros completos;
- identidade própria configurada apenas por tokens, assets e conteúdo;
- domínio e dados substituíveis sem reescrever a camada visual.

