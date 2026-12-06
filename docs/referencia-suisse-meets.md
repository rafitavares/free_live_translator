# Referência: Suisse Meets

Levantamento feito em 6 de dezembro de 2026, navegando no app [Suisse Meets](https://app.suisse-meets.ch) (plano Pro), para guiar as próximas versões do Free Live Translator.

Aqui só estão funções e ideias de funcionamento. O código do Suisse Meets é de terceiros e não foi copiado. Tecnicamente, o app é feito em Next.js e roda na nuvem.

## Resumo

O Suisse Meets é um app suíço de transcrição de reuniões com IA. A função **Live Interpretation** faz o mesmo que este projeto: o palestrante fala e o público, entrando por QR code, lê e ouve na própria língua. A diferença está no custo. Lá, cada minuto é cobrado uma vez por língua ouvida; aqui, tudo roda localmente e de graça.

## Live Interpretation: o que vimos no teste

Sessão de teste de 46 segundos, com dois ouvintes (alemão e português):

- Foram faladas frases em inglês, alemão, espanhol, italiano, polonês e francês. A tela em alemão mostrou cada frase traduzida para o alemão em poucos segundos.
- A língua de quem fala é **detectada automaticamente**, frase a frase, e pode mudar no meio da sessão.
- Ao encerrar, a sessão vira uma gravação comum, com transcrição, tradução e documento gerado.
- Custo do teste: 0,8 minuto ativo, cobrado como 1,6 minuto por causa das 2 línguas.

### Criação da sessão (anfitrião)

- Título da sessão.
- **QR code fixo**, que vale para todas as sessões: imprime-se uma vez.
- **Senha** opcional.
- Exigir conta ou deixar qualquer pessoa entrar.
- **Interpretar também uma reunião online** (Teams, Zoom, Meet), e não só o microfone.

### Sala de espera (anfitrião, antes de começar)

- QR code grande, código curto da sessão (ex.: `TDC-SPX`), botão "Copiar link" e **modo telão** (QR em tela cheia).
- Contador de ouvintes conectados e **lista das línguas escolhidas**, com quantas pessoas em cada.
- "Preparar nomes dos palestrantes" (opcional).
- Botões **Iniciar interpretação** e **Cancelar**. A cobrança só começa ao iniciar.

### Durante a sessão (anfitrião)

- QR e link continuam visíveis no topo, e as línguas ativas aparecem como selos (ex.: `PT 1`, `DE 1`).
- Aviso de consumo: "2 línguas ativas, cada minuto conta 2×; seu saldo dura mais 508 min".
- Transcrição ao vivo com falante, horário e **porcentagem de confiança** de cada frase.
- Botões Pausar e Encerrar. Configuração de "Vozes" e "Quem está falando".

### Tela do público (celular, sem app e sem conta)

1. **Escolher a língua.** Lista com bandeira, nome na própria língua e nome em inglês, mais de 60 línguas e campo de busca. Mostra título da sessão, anfitrião e "começa em breve".
2. **Escolher o modo:**
   - **Voz + texto** (recomendado): ouve a tradução falada e lê junto.
   - **Só voz**: o celular pode ficar no bolso, com a página aberta.
   - **Só texto**: legendas silenciosas.
   - Avisos: usar fone para evitar eco na mesma sala, e manter a página aberta, porque se o celular bloquear o texto e a voz param.
3. **Tela da legenda:**
   - status "AO VIVO" e número de ouvintes;
   - **trocar a língua** a qualquer momento;
   - alternar para **"Original"**;
   - **tamanho da fonte** (A−, Aa, A+);
   - botão **Copiar transcrição**;
   - **velocidade da voz** (1,0×);
   - liga e desliga texto e voz separadamente;
   - aviso: "Voz de IA, pode imitar a voz do palestrante; legenda e voz são traduzidas separadamente e podem diferir. O original falado prevalece."
   - Antes do início aparece "Aguardando o anfitrião"; a tradução começa sozinha.
   - A tela fica acesa (wake lock).

## Outras funções do app

**Formas de gravar**
- Transcrição ao vivo pelo microfone, com opção de captar o som do computador.
- Bot que entra sozinho em reuniões do Google Meet, Zoom e Teams via agenda (Google ou Outlook).
- Upload de áudio ou vídeo.
- App de desktop para Windows e Mac.
- Antes de gravar: contexto em texto livre, até 5 documentos de apoio e escolha do modelo de documento.

**Tela de uma gravação**
- Transcrição por falante. É possível:
  - editar texto e horário, dividir trechos, desfazer e refazer, localizar e substituir, re-segmentar;
  - renomear falantes ou usar "AI Identify Speakers";
  - usar o player sincronizado com velocidade e baixar o áudio.
- Aba **Tradução** da transcrição inteira.
- **Document Studio**: a IA preenche um modelo (ex.: "Síntese de Palestra e Estudo Doutrinário", com tema, expositor, data, resumo, tabela de conceitos e tabela de obras citadas). Exporta em Word ou PDF.
- **Export & Emailing**:
  - e-mail com o documento no corpo ou anexado;
  - link de compartilhamento;
  - webhook.
- Exportação da transcrição em Word, **SRT**, **VTT** e TXT.
- **AI Assistant**: chat sobre aquela gravação.
- **Prep** e **Mind Map**: preparação de reunião e mapa mental gerados por IA.

**Organização**
- Lista de gravações com busca, filtros, ordenação e **coleções**.
- **Insights**: tarefas, decisões e momentos notáveis.
- **Insights Chat**: perguntas sobre todas as gravações, com fontes citadas.
- Estatísticas pessoais de fala.

**Configuração da IA (Content Library)**
- **Custom Spelling**: termos para a transcrição acertar. Dá para colar uma lista, um por linha. Há uma lista da organização e uma pessoal.
- **AI Rules**: instruções fixas para a IA, mais arquivos de contexto que ela resume e usa como pano de fundo. Não afetam a transcrição nem a tradução.
- Modelos de documento escolhidos **automaticamente pela língua** da reunião, com envio automático por e-mail.

**Outros**
- API REST: envio de áudio, consulta do resultado em JSON com segmentos, falantes e resumos.
- 2FA, retenção de dados, tema, e-mail quando a transcrição fica pronta.
- Planos de CHF 29, 79 e 199 por mês, com pacotes avulsos de minutos.

## O que trazer para o Free Live Translator

Prioridade 1 (local, sem custo, pouco trabalho):

- [ ] **QR code fixo** (endereço estável, ex.: nome `.local` fixo ou IP reservado no roteador).
- [ ] **Sala de espera** no painel: línguas escolhidas e contagem por língua antes de iniciar.
- [ ] **Modo telão** do QR code.
- [ ] Opção **"Original"** na tela do público.
- [ ] **Tamanho da fonte** e **copiar transcrição** na tela do público.
- [ ] Manter a **tela acesa** no celular (Wake Lock API) e avisar para não bloquear.
- [ ] **Desligar a tradução de uma língua** 2 minutos depois que o último ouvinte sai, para economizar processador.
- [ ] **Senha opcional** na sessão.
- [ ] **Glossário editável no painel**, colando uma lista com um termo por linha.

Prioridade 2:

- [ ] **Voz traduzida** com TTS local (ex.: Piper). Na tela do público:
  - modos **Voz + texto / Só voz / Só texto**;
  - velocidade da voz;
  - aviso de fone de ouvido.
- [ ] **Contexto da palestra** no painel simples: tema, palestrante e obras citadas, para alimentar o prompt do Whisper.
- [ ] **Salvar a transcrição** ao final e exportar em **SRT/VTT/Word/TXT**.
- [ ] Detecção automática da língua do palestrante (o Whisper já detecta, mas aqui ficou fixada em português de propósito).

Prioridade 3 (precisa de modelo de IA: local com Ollama, mais lento, ou API paga):

- [ ] Documento **"Síntese de Palestra"** gerado a partir da transcrição.
- [ ] Chat sobre as palestras gravadas.

Fora do escopo:

- Bot que entra sozinho no Zoom/Meet (exige servidor e contas de desenvolvedor).
- Insights, estatísticas de fala e funções corporativas.

## Termos do glossário vistos no Suisse Meets

A organização já tinha estes termos cadastrados, úteis para ampliar `app/resources/spiritist_prompt_terms_pt.txt`:

Espiritismo, Doutrina Espírita, Mediunidade, Médium, Reencarnação, Desencarnação, Perispírito, Psicografia, Psicofonia, Desobsessão, Obsessão, Fluidoterapia, Passe espírita, Evangelho no Lar, Lei de Causa e Efeito, Allan Kardec, Chico Xavier, Divaldo Franco, Joanna de Ângelis, André Luiz, Emmanuel, Léon Denis, Yvonne do Amaral Pereira, O Livro dos Espíritos, O Livro dos Médiuns, O Evangelho segundo o Espiritismo, A Gênese, O Céu e o Inferno, Mansão do Caminho, Federação Espírita Brasileira, Centro Espírita.
