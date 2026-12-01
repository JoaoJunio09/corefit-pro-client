# Pack de imagens dos exercícios

Este documento define os arquivos necessários para cobrir o catálogo oficial de exercícios do CorefitPro. A fonte canônica da lista é a migração `V19__SEED_EXERCISES.sql` do backend.

## Especificação das imagens

Crie **53 imagens**, uma para cada exercício listado neste documento, seguindo este padrão:

| Propriedade | Padrão recomendado |
| --- | --- |
| Dimensão do arquivo | **1600 × 1200 px** |
| Proporção | **4:3 horizontal** |
| Formato | **JPG/JPEG** |
| Cor | sRGB |
| Qualidade de exportação | 80–88% |
| Peso recomendado | até **1 MB** por imagem |
| Nome do arquivo | número + nome em minúsculas, sem acentos e separado por hífens |

JPG é o formato mais seguro para o fluxo atual. O backend também declara `png` e `webp` entre as extensões permitidas, mas valida o conteúdo com `ImageIO`; por isso, o suporte efetivo a WebP depende dos codecs disponíveis no servidor. Use PNG apenas quando transparência for realmente necessária.

O limite técnico configurado no backend é de 500 MB por requisição/arquivo, mas esse limite não é uma meta de tamanho. Arquivos de até 1 MB deixam o carregamento do catálogo e do portal do aluno muito mais rápido.

## Como a imagem aparece no sistema

| Local | Área exibida | Ajuste |
| --- | --- | --- |
| Card do catálogo do personal | largura fluida × **150 px** | `cover`: pode cortar a parte superior e inferior |
| Prévia do formulário | até **400 × 400 px** | `cover`: pode cortar as laterais |
| Detalhe do exercício do personal | largura e altura do painel | `cover`: corte responsivo |
| Portal do aluno | largura fluida × **270 px** | `contain`: mostra a imagem inteira |

Como a mesma foto é usada em áreas com proporções diferentes, mantenha atleta, aparelho e movimento principal no centro. Use estas regras de composição:

- mantenha tudo que for essencial dentro dos **70% centrais da largura** e dos **65% centrais da altura**;
- deixe uma margem visual de 8–10% ao redor do corpo e do equipamento;
- não coloque textos, números, marcas d'água ou instruções dentro da imagem;
- use fundo simples e contraste suficiente nos temas claro e escuro;
- evite elementos importantes nos cantos superiores, que recebem badges e botões no catálogo;
- mantenha o mesmo enquadramento, iluminação e tratamento de cor em todo o pack.

## Lista oficial — 53 exercícios

### Peito — 7 imagens

| # | Exercício | Arquivo sugerido |
| ---: | --- | --- |
| 001 | Supino Reto com Barra | `001-supino-reto-com-barra.jpg` |
| 002 | Supino Inclinado com Halteres | `002-supino-inclinado-com-halteres.jpg` |
| 003 | Supino Declinado com Barra | `003-supino-declinado-com-barra.jpg` |
| 004 | Crucifixo Reto com Halteres | `004-crucifixo-reto-com-halteres.jpg` |
| 005 | Crossover no Cabo | `005-crossover-no-cabo.jpg` |
| 006 | Peck Deck (Voador) | `006-peck-deck-voador.jpg` |
| 007 | Flexão de Braço | `007-flexao-de-braco.jpg` |

### Costas e lombar — 8 imagens

| # | Exercício | Arquivo sugerido |
| ---: | --- | --- |
| 008 | Puxada Frontal (Pulley) | `008-puxada-frontal-pulley.jpg` |
| 009 | Puxada Atrás da Nuca | `009-puxada-atras-da-nuca.jpg` |
| 010 | Remada Curvada com Barra | `010-remada-curvada-com-barra.jpg` |
| 011 | Remada Baixa no Cabo | `011-remada-baixa-no-cabo.jpg` |
| 012 | Remada Unilateral com Halter | `012-remada-unilateral-com-halter.jpg` |
| 013 | Barra Fixa (Pull-up) | `013-barra-fixa-pull-up.jpg` |
| 014 | Levantamento Terra | `014-levantamento-terra.jpg` |
| 015 | Hiperextensão Lombar (Banco Romano) | `015-hiperextensao-lombar-banco-romano.jpg` |

### Ombros e trapézio — 7 imagens

| # | Exercício | Arquivo sugerido |
| ---: | --- | --- |
| 016 | Encolhimento de Ombros com Halteres | `016-encolhimento-de-ombros-com-halteres.jpg` |
| 017 | Remada Alta | `017-remada-alta.jpg` |
| 018 | Desenvolvimento com Halteres | `018-desenvolvimento-com-halteres.jpg` |
| 019 | Desenvolvimento Militar com Barra | `019-desenvolvimento-militar-com-barra.jpg` |
| 020 | Elevação Lateral | `020-elevacao-lateral.jpg` |
| 021 | Elevação Frontal | `021-elevacao-frontal.jpg` |
| 022 | Crucifixo Invertido (Posterior de Ombro) | `022-crucifixo-invertido-posterior-de-ombro.jpg` |

### Braços e antebraços — 10 imagens

| # | Exercício | Arquivo sugerido |
| ---: | --- | --- |
| 023 | Rosca Direta com Barra | `023-rosca-direta-com-barra.jpg` |
| 024 | Rosca Alternada com Halteres | `024-rosca-alternada-com-halteres.jpg` |
| 025 | Rosca Martelo | `025-rosca-martelo.jpg` |
| 026 | Rosca Scott | `026-rosca-scott.jpg` |
| 027 | Tríceps Corda (Pulley) | `027-triceps-corda-pulley.jpg` |
| 028 | Tríceps Testa | `028-triceps-testa.jpg` |
| 029 | Tríceps Francês | `029-triceps-frances.jpg` |
| 030 | Supino Fechado | `030-supino-fechado.jpg` |
| 031 | Mergulho em Paralelas (Dips) | `031-mergulho-em-paralelas-dips.jpg` |
| 032 | Rosca de Punho | `032-rosca-de-punho.jpg` |

### Abdômen e core — 5 imagens

| # | Exercício | Arquivo sugerido |
| ---: | --- | --- |
| 033 | Abdominal Supra | `033-abdominal-supra.jpg` |
| 034 | Abdominal Infra | `034-abdominal-infra.jpg` |
| 035 | Abdominal Oblíquo | `035-abdominal-obliquo.jpg` |
| 036 | Prancha Isométrica | `036-prancha-isometrica.jpg` |
| 037 | Elevação de Pernas na Barra | `037-elevacao-de-pernas-na-barra.jpg` |

### Pernas e glúteos — 13 imagens

| # | Exercício | Arquivo sugerido |
| ---: | --- | --- |
| 038 | Agachamento Livre | `038-agachamento-livre.jpg` |
| 039 | Leg Press 45° | `039-leg-press-45-graus.jpg` |
| 040 | Cadeira Extensora | `040-cadeira-extensora.jpg` |
| 041 | Agachamento Búlgaro | `041-agachamento-bulgaro.jpg` |
| 042 | Afundo (Passada) | `042-afundo-passada.jpg` |
| 043 | Mesa Flexora | `043-mesa-flexora.jpg` |
| 044 | Cadeira Flexora | `044-cadeira-flexora.jpg` |
| 045 | Stiff (Levantamento Terra Romeno) | `045-stiff-levantamento-terra-romeno.jpg` |
| 046 | Elevação Pélvica (Hip Thrust) | `046-elevacao-pelvica-hip-thrust.jpg` |
| 047 | Agachamento Sumô | `047-agachamento-sumo.jpg` |
| 048 | Cadeira Adutora | `048-cadeira-adutora.jpg` |
| 049 | Cadeira Abdutora | `049-cadeira-abdutora.jpg` |
| 050 | Coice na Polia (Glute Kickback) | `050-coice-na-polia-glute-kickback.jpg` |

### Panturrilhas — 3 imagens

| # | Exercício | Arquivo sugerido |
| ---: | --- | --- |
| 051 | Elevação de Panturrilha em Pé | `051-elevacao-de-panturrilha-em-pe.jpg` |
| 052 | Elevação de Panturrilha Sentado | `052-elevacao-de-panturrilha-sentado.jpg` |
| 053 | Panturrilha no Leg Press | `053-panturrilha-no-leg-press.jpg` |

## Exercícios personalizados do ambiente de demonstração

Estes cinco registros aparecem no seed de demonstração como exercícios personalizados (`system = false`). Eles não pertencem ao catálogo oficial e não são obrigatórios no pack principal:

- Burpee com Salto;
- Prancha com Toque no Ombro;
- Remada Invertida na TRX;
- Agachamento Pistol;
- Flexão Diamante.

Se também forem produzidos, use a mesma especificação de 1600 × 1200 px e numere-os a partir de `054` em uma pasta separada.

## Checklist antes do envio

- [ ] 53 arquivos no total.
- [ ] Todos em 1600 × 1200 px e orientação horizontal.
- [ ] Nomes correspondem à tabela, sem duplicidades.
- [ ] Movimento e equipamento ficam legíveis mesmo após cortes responsivos.
- [ ] Nenhum arquivo ultrapassa 1 MB sem necessidade.
- [ ] Não há texto, marca d'água ou logotipo de terceiros.
- [ ] Os arquivos abrem normalmente no navegador e estão em sRGB.
