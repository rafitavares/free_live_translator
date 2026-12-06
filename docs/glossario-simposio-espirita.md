# Glossário Espírita

Glossário de **vocabulário espírita** e **autores e obras espíritas**, para melhorar a transcrição e a tradução das palestras no Free Live Translator.

Critério: entram apenas termos da doutrina, autores encarnados e espíritos, obras e instituições espíritas. Ficaram de fora palavras comuns do português, nomes de palestrantes e organizadores, cientistas e autores de fora do movimento, lugares, e qualquer termo que não deu para identificar com segurança.

## De onde vieram os dados

- Base: as transcrições do Suisse Meets. São 14 gravações com texto, cerca de 76 mil palavras, quase todas do simpósio da USES e da AME Suíça (Berna, 7 e 8 de novembro de 2026).
- Os números entre parênteses mostram **quantas vezes o termo apareceu** nessas gravações.
- Autores e obras marcados com † **não foram citados** nas gravações. Entraram por serem referências centrais do Espiritismo e nomes que o Whisper costuma errar.

## Onde isto está no aplicativo

| Arquivo | Para quê |
|---|---|
| `app/resources/spiritist_prompt_terms_pt.txt` | Vocabulário que orienta o Whisper. Cabem uns 6 a 7 termos por vez, escolhidos por prioridade |
| `app/resources/spiritist_corrections_pt.csv` | Correções automáticas de grafia (seção 6), sem limite de quantidade |
| `config/glossary.csv` | Correções da sua casa espírita |

## 1. Termos da doutrina

**Fundamentos:**
- espírito / espíritos (99);
- Espiritismo (25), Doutrina Espírita (11), Codificação;
- alma (32), perispírito (3), imortalidade (1);
- reencarnação (16), reencarnar (4), encarnado(s) (4), desencarnação, desencarnado (2);
- livre-arbítrio (4), progresso espiritual (8), lei do progresso (1), leis divinas (4);
- vida futura (4), expiação (5), resgate (1), carma (1), reparação (20);
- plano espiritual (4), mundo espiritual (3), plano maior (3), erraticidade, umbral (2);
- bons espíritos (5), espíritos superiores (1), benfeitores (4).

**Mediunidade e passe:**
- mediunidade (14), médium / médiuns (12), mediúnica (7), reunião mediúnica (2);
- psicografia (1), psicofonia, intuição (1);
- passe (12), passista (1), fluidos / fluido (15), fluido cósmico universal (3), água fluidificada (2), fluidoterapia;
- vibração / vibrações (11), sintonia (4), irradiação (1).

**Obsessão:** obsessão (3), obsessor / obsessores (6), desobsessão (1), fascinação (1), subjugação.

**Prática na casa espírita:**
- centro espírita (25), casa espírita (11), grupo espírita (3);
- prece (40), Evangelho no Lar (1), reforma íntima (4), caridade (3);
- evangelização (2), atendimento fraterno (1).

**Medicina espírita:** médico-espírita, Associação Médico-Espírita (16), anamnese espiritual.

## 2. Autores e espíritos

| Nome | Quem é | Citações |
|---|---|---|
| Allan Kardec | Codificador do Espiritismo | 14 |
| André Luiz | Espírito, autor da série *Nosso Lar* (psicografia de Chico Xavier) | 28 |
| Emmanuel | Espírito, guia de Chico Xavier | 27 |
| Chico Xavier (Francisco Cândido Xavier) | Médium | 5 |
| Joanna de Ângelis | Espírito, autora da série psicológica (psicografia de Divaldo Franco) | 6 |
| Divaldo Pereira Franco | Médium e orador | 2 |
| Humberto de Campos / Irmão X | Espírito, autor pela psicografia de Chico Xavier | 5 |
| Bezerra de Menezes | Médico, "o médico dos pobres" | 3 |
| Marlene Nobre | Médica, fundadora da AME-Brasil | 5 |
| Décio Iandoli Jr. | Médico, AME-Brasil, autor de *Ser Médico e Ser Humano* | citado como "Décio" |
| Rossandro Klinjey | Psicólogo e escritor espírita | 4 (só "Rossandro") |
| Lísias, Narcísia | Personagens de *Nosso Lar* | 7 e 1 |
| Asclépios | Espírito em *Obreiros da Vida Eterna* | 2 |
| Léon Denis, Gabriel Delanne, Camille Flammarion † | Continuadores de Kardec | — |
| Herculano Pires †, Cairbar Schutel †, Eurípedes Barsanulfo † | Escritores e pioneiros brasileiros | — |
| Yvonne do Amaral Pereira † | Médium | — |
| Manoel Philomeno de Miranda †, Meimei † | Espíritos | — |
| Raul Teixeira †, Hermínio C. Miranda †, Richard Simonetti †, Jacob Melo † | Escritores e oradores | — |

## 3. Obras

**Kardec:**
- O Livro dos Espíritos (5);
- O Livro dos Médiuns (1);
- O Evangelho Segundo o Espiritismo (1);
- O Céu e o Inferno (4), com o "Código Penal da Vida Futura" (4);
- A Gênese (1);
- Revista Espírita;
- Obras Póstumas †.

**André Luiz:**
- Nosso Lar (4);
- Missionários da Luz (2);
- Obreiros da Vida Eterna (1);
- No Mundo Maior (1);
- Libertação;
- Entre a Terra e o Céu (1);
- Evolução em Dois Mundos (2).

**Emmanuel:** O Consolador (3), Pão Nosso (2), Fonte Viva (1), Vinha de Luz (1), Roteiro (2).

## 4. Instituições e eventos espíritas

- USES (4): União dos Centros de Estudos Espíritas na Suíça. Na gravação aparecem as duas formas, com e sem "de Estudos".
- AME Suíça (2), AME Brasil (4), Associação Médico-Espírita.
- MEDNESP: congresso da AME-Brasil.
- Federação Espírita Brasileira †.

## 5. Expressões

- "Fora da caridade não há salvação"
- "Bem-aventurados os aflitos" (6)
- "O amor cobre a multidão de pecados" (4)
- Evangelho no Lar
- Consolador prometido

## 6. Correções de grafia

Já ativas em `spiritist_corrections_pt.csv`. O lado esquerdo é como o Whisper ou o Suisse Meets escreveu.

| Transcrito como | Correto |
|---|---|
| Journal de Ângelas, Joana de Ângelis | Joanna de Ângelis |
| Clodivaldo Pereira Franco | Divaldo Pereira Franco |
| Marlene Nopp | Marlene Nobre |
| Décio Uriandoli, Décio Yandu, Dessi Andren | Décio Iandoli Jr. |
| Medinesp | MEDNESP |
| alan kardec, allan cardec, allan kardek | Allan Kardec |
| peri espírito, periespírito | perispírito |
| desobceção, desobcessão | desobsessão |
| chico chavier | Chico Xavier |
| bezerra de meneses | Bezerra de Menezes |
| leon denis, leão denis | Léon Denis |

## 7. Próximo passo: tradução fixa dos termos

Hoje o glossário corrige a transcrição em português. O passo seguinte é fixar também a tradução dos termos espíritas, para o tradutor automático não inventar. Sugestões abaixo; vale revisar com as edições oficiais das obras em cada língua.

| Português | Inglês | Alemão |
|---|---|---|
| perispírito | perispirit | Perispirit |
| reencarnação | reincarnation | Reinkarnation |
| desencarnação | disincarnation | Desinkarnation |
| mediunidade | mediumship | Medialität |
| passe | spiritist pass | spiritistischer Pass |
| obsessão / desobsessão | obsession / disobsession | Obsession / Desobsession |
| Evangelho no Lar | Gospel at Home | Evangelium im Heim |
| O Livro dos Espíritos | The Spirits' Book | Das Buch der Geister |
| O Livro dos Médiuns | The Mediums' Book | Das Buch der Medien |
| O Evangelho Segundo o Espiritismo | The Gospel According to Spiritism | Das Evangelium im Lichte des Spiritismus |
| O Céu e o Inferno | Heaven and Hell | Himmel und Hölle |
| A Gênese | The Genesis | Die Genesis |
