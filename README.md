# Agenda da Clínica

Agenda para psicólogas e psicólogos organizarem pacientes, sessões, confirmações e pagamentos — sem prontuário e sem conteúdo clínico.

Este repositório contém apenas a **especificação e os arquivos de apoio** para criar o espaço no Muse. Ele **não contém a agenda em funcionamento nem dados reais de pacientes**: cada profissional cria a sua própria cópia, vazia, na sua própria conta do Muse, a partir do prompt da especificação.

## O que é

Um espaço de agenda para clínica de psicologia, com:

- Cadastro administrativo de pacientes
- Agendamento de sessões, incluindo sessões recorrentes
- Preparação de mensagens de confirmação para envio manual pelo WhatsApp — nada é enviado automaticamente
- Controle de pagamentos por período
- Indicador e tela **“Sem agendamento”** para pacientes ativos sem sessão futura marcada
- Perfis de confirmação configuráveis:
  - Dividido (padrão): manhã no dia anterior às 19h / tarde no mesmo dia às 9h, corte às 12h
  - Todas as sessões no dia anterior, às 19h
  - Todas no início da semana, segunda-feira às 9h
- Assistente de configuração inicial em 7 passos: nome da clínica, nome do(a) psicólogo(a), logo, dias e horários de atendimento, duração da sessão, pausa, horários de confirmação, cor principal e Google Agenda (opcional)
- Modo claro e modo escuro, com botão dentro do espaço para trocar
- Linguagem neutra quanto ao gênero do profissional: o campo é “Nome do(a) psicólogo(a) (opcional)”

## Arquivos deste repositório

| Arquivo | O que é |
| --- | --- |
| `especificacao-espaco-agenda-clinica-v3.md` | Especificação completa (prompt v3) para criar o espaço no Muse |
| `README.md` | Este arquivo |
| `assets/logo-psi-clinica-simbolo.webp` | Logo-símbolo: símbolo Psi em vinho com um pequeno calendário verde, sem texto |

## Custo de Tokens Aproximado
No meu teste foram gastos 150.000 tokens do Muse.ai, aguardando mais pessoas utilizarem para trazer um valor médio.

## Como criar a sua agenda

1. Crie a sua conta no Muse, com o seu e-mail.
2. Copie o conteúdo de `especificacao-espaco-agenda-clinica-v3.md`.
3. Cole como prompt no Muse e peça para criar o espaço.
4. Responda ao assistente de configuração inicial com os dados da sua clínica: dias e horários, duração da sessão, cor, logo e nome da clínica.
5. Cadastre os seus pacientes e agende as sessões. O espaço começa vazio.

> A cópia de demonstração usada para validar este projeto tinha o nome “Thiago Almeida” salvo como profissional e o nome da clínica “Psi clínica” — isso é apenas um exemplo de demonstração, não um dado real. Ao criar a sua cópia, use os seus próprios dados.

## O que a agenda guarda — e o que ela NÃO guarda

### Guarda (dados administrativos, apenas)

- Nome completo do paciente
- Contato: telefone / WhatsApp e e-mail
- Dia, horário e duração da sessão
- Modalidade (online ou presencial)
- Valor da sessão
- Forma de pagamento e status (pendente / recebido)

### NÃO guarda

- Prontuário
- Anotações de sessão ou conteúdo clínico
- Diagnóstico, histórico, evolução ou qualquer informação sobre o tratamento
- Documentos, exames, laudos ou atestados
- Qualquer outro dado pessoal além do necessário para agendar, confirmar e cobrar a sessão

Não existe campo de notas clínicas no espaço, e nenhum deve ser criado. Se você precisa de prontuário, use um sistema próprio para isso, separado da agenda.

## Dados dos pacientes, telefone, nome completo e as implicações legais

**Leia com atenção antes de usar a agenda com pacientes reais.**

Mesmo sendo “só agenda”, nome completo, telefone, e-mail, dia e horário da consulta são **dados pessoais**. E, no contexto de uma clínica de psicologia, o simples fato de uma pessoa ser paciente já pode revelar informação sobre a sua saúde. Por isso, trate esses dados com o mesmo cuidado que trataria um dado sensível.

### 1. LGPD — Lei nº 13.709/2018

No Brasil, o tratamento de dados pessoais é regulado pela Lei Geral de Proteção de Dados (LGPD).

- **Base legal:** você precisa de uma base legal para guardar os dados dos pacientes — em geral, a execução do contrato / prestação do serviço e, quando aplicável, o consentimento do paciente. Informe o paciente, de forma clara, quais dados você guarda e para quê: agendar, confirmar e cobrar as sessões.
- **Dados sensíveis:** dados sobre saúde são dados pessoais sensíveis pela LGPD e têm proteção reforçada. O fato de alguém ser seu paciente já se relaciona à saúde mental. Por isso, **não trate a agenda como uma lista comum de contatos**.
- **Finalidade e minimização:** use os dados só para a finalidade informada (agenda, confirmação e pagamento). Não colete dados que você não precisa — é por isso que este projeto não tem campo de prontuário, diagnóstico ou anotações clínicas.
- **Acesso:** só o profissional responsável deve ter acesso à agenda. Não compartilhe a sua conta, não publique a agenda e não envie a lista de pacientes para terceiros.
- **Retenção e eliminação:** apague os dados quando não forem mais necessários (por exemplo, paciente desligado, após o prazo legal/ético aplicável) e atenda a pedidos de acesso, correção e eliminação, nos termos da LGPD.
- **Segurança:** proteja o acesso à sua conta (senha forte, verificação em duas etapas quando disponível) e ao aparelho onde você abre a agenda.

### 2. Sigilo profissional e Código de Ética do Psicólogo

O sigilo é um dever ético do psicólogo (Resolução CFP nº 06/2019 — Código de Ética Profissional do Psicólogo). O conteúdo das sessões é sigiloso, e a agenda não deve ser usada para contornar isso.

Na prática:

- Nunca coloque conteúdo de sessão, diagnóstico ou evolução na agenda, nas mensagens de confirmação ou em qualquer campo de observação.
- As mensagens de confirmação devem conter apenas o necessário: data, horário e, se for o caso, o link da sessão online.
- Não compartilhe capturas de tela da agenda que mostrem nomes, telefones ou horários de pacientes reais — nem para demonstração, nem em redes sociais.

### 3. WhatsApp

As confirmações são apenas **preparadas** no espaço e enviadas manualmente por você, pelo WhatsApp. Isso significa que:

- Você revisa a mensagem antes de enviar.
- Você é responsável pelo que envia e para quem envia — confira o contato antes de tocar em enviar.
- Não envie confirmações em grupos nem para um número que não seja o do paciente.
- Se o paciente pedir para não ser confirmado, ou para não receber mensagens, respeite — na demonstração, por exemplo, uma paciente pediu para não confirmar a próxima consulta, e isso foi registrado como preferência administrativa, sem alterar o agendamento.

### 4. Google Agenda (opcional)

A sincronização com o Google Agenda é opcional na configuração. Se você ativá-la, os compromissos passam a existir também na sua conta Google — verifique as configurações de compartilhamento daquela agenda para que os compromissos não fiquem visíveis para outras pessoas.

Na cópia de demonstração deste projeto, a sincronização em tempo real com o Google Agenda **não estava ativa**, porque não havia uma conexão Google dentro do espaço.

### 5. Dados de demonstração

Os 10 pacientes usados na demonstração e no vídeo são **totalmente fictícios**, com nomes, e-mails e telefones de exemplo. Eles existem apenas para mostrar como a agenda funciona. **Nunca suba dados reais de pacientes para o GitHub, para um repositório público, para uma demonstração ou para uma rede social.**

Antes de usar a sua cópia com pacientes reais, exclua qualquer paciente de teste.

### 6. Responsabilidade

Este projeto é uma ferramenta de organização administrativa. Ele **não substitui** o prontuário, o julgamento clínico, as obrigações éticas do profissional nem a assessoria jurídica.

Cada profissional é responsável por:

- Informar os pacientes sobre os dados coletados e a finalidade.
- Manter a agenda apenas na sua conta, sem compartilhar.
- Não registrar conteúdo clínico na agenda.
- Cumprir a LGPD, o Código de Ética do Psicólogo e as normas do Conselho Federal de Psicologia.

> **Aviso:** este README traz informações gerais, em linguagem simples, e **não é aconselhamento jurídico**. Em caso de dúvida sobre LGPD, consentimento, guarda de prontuário ou qualquer obrigação legal, consulte um advogado ou o seu conselho profissional.

## Privacidade do espaço

- O espaço é privado por padrão: ele existe apenas na conta de quem o criou.
- Ele **não** tem link público e **não** deve ser compartilhado como página pública — ele tem um banco de dados por trás e muda com o uso.
- Outras pessoas que quiserem uma agenda igual devem criar a **sua própria cópia vazia**, a partir da especificação deste repositório, na conta delas.
- Nunca compartilhe a agenda real, com pacientes reais, com outra pessoa.

## Licença e uso

Você pode usar esta especificação para criar a sua própria agenda. Não use os dados fictícios de demonstração como se fossem reais e não redistribua dados de pacientes reais em nenhuma hipótese.
