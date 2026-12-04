# Facilities MC · Ordens de Serviço

Sistema de ordens de serviço (OS) de Facilities do Grupo Monte Carlo, com duas áreas. **Logística:** pedidos dos setores, OS com equipe e veículo, entrega com foto e assinatura, agenda, painel e relatório mensal. **Manutenção:** chamados dos setores, triagem, execução com fotos de antes e depois, custos, preventivas e equipamentos com QR Code.

**Como funciona por dentro**
- **Supabase** guarda os dados (banco PostgreSQL), as fotos e cuida do login.
- **GitHub** guarda o código.
- **Vercel** publica o site num endereço próprio. A cada mudança no GitHub, a Vercel atualiza o site sozinha.

Não há instalação nem programação. São três contas gratuitas e cerca de 40 minutos.

---

## Arquivos do projeto

| Arquivo | Para que serve |
|---|---|
| `index.html`, `app.js`, `styles.css` | O sistema |
| `config.js` | Endereço e chave do Supabase (você preenche) |
| `manifest.webmanifest`, `assets/` | Ícone e nome do app no celular |
| `supabase/01_estrutura.sql` | Cria tabelas, regras de segurança e o armazenamento de fotos |
| `supabase/02_cadastros.sql` | Carrega locais, setores, equipe e veículos atuais |
| `supabase/03_novidades.sql` | Várias paradas, checklist do veículo e rotas fixas |
| `supabase/04_km_whatsapp.sql` | WhatsApp de quem pediu, aviso de conclusão e visão de km rodados |
| `supabase/05_solicitantes_whatsapp_auto.sql` | Cadastro de solicitantes e envio automático do aviso |
| `supabase/06_locais_permissoes.sql` | Cadastro de local direto na OS e permissão por usuário para cadastrar fornecedor |
| `supabase/07_setores_por_local.sql` | Os 72 setores de cada unidade (M.C., M.G., Doryo, Prédio Cardoso e CD 1) |
| `supabase/08_manutencao.sql` | Manutenção: chamados, OS, equipamentos, prestadores, preventivas e custos |
| `supabase/09_acesso_por_area.sql` | Acesso da equipe por área (só logística, só manutenção ou as duas) |
| `supabase/10_custos_gestao.sql` | Custos (km, hora da equipe, extras), orçamento por unidade e painel de Gestão |
| `supabase/11_reposicao_pendencias.sql` | Valor de reposição e vida útil dos equipamentos (consertar ou trocar) |
| `supabase/12_equipe_campo.sql` | Acesso da equipe de campo (usuário e senha, só as próprias missões) |
| `supabase/13_setores_sem_andar.sql` | Junta os setores que só mudavam de andar (Jogo 2, 3, 4… → Jogo) e cria o "Juntar com…" |
| `supabase/14_locais_setores_oficiais.sql` | Deixa locais e setores exatamente como a lista oficial (pode ser rodado sem o 13) |
| `assets/qrcode.js` | Gerador das etiquetas com QR Code dos equipamentos |
| `supabase/functions/enviar-whatsapp/index.ts` | Função do servidor que envia o WhatsApp automático |
| `WHATSAPP-AUTOMATICO.md` | Passo a passo da Meta e do Supabase para o envio automático (opcional) |

---

## Etapa 1 · Criar as três contas

1. **GitHub:** acesse github.com e clique em *Sign up*. Use o e-mail da empresa.
2. **Supabase:** acesse supabase.com, clique em *Start your project* e entre com a conta do GitHub.
3. **Vercel:** acesse vercel.com, clique em *Sign Up*, escolha o plano *Hobby* e entre com a conta do GitHub.

Entrar no Supabase e na Vercel com o GitHub deixa tudo ligado com um único login.

## Etapa 2 · Criar o banco no Supabase

1. No Supabase, clique em **New project**.
   - *Name:* `logistica-mc`
   - *Database password:* clique em *Generate a password* e **guarde essa senha** num local seguro.
   - *Region:* **South America (São Paulo)**.
2. Aguarde o projeto ficar pronto (1 a 2 minutos).
3. No menu da esquerda, abra **SQL Editor** e clique em **New query**.
4. Abra o arquivo `supabase/01_estrutura.sql` no Bloco de Notas, copie tudo, cole no editor e clique em **Run**. Deve aparecer *Success. No rows returned*.
5. Abra outra *New query*, faça o mesmo com `supabase/02_cadastros.sql` e clique em **Run**.
6. Repita com `supabase/03_novidades.sql`, depois `supabase/04_km_whatsapp.sql` `supabase/05_solicitantes_whatsapp_auto.sql` `supabase/06_locais_permissoes.sql`, `supabase/07_setores_por_local.sql`, `supabase/08_manutencao.sql`, `supabase/09_acesso_por_area.sql`, `supabase/10_custos_gestao.sql`, `supabase/11_reposicao_pendencias.sql`, `supabase/12_equipe_campo.sql` e por fim `supabase/14_locais_setores_oficiais.sql` (o 13 é opcional: o 14 já faz o trabalho dele).
7. Confira em **Table Editor**: devem aparecer as tabelas `os`, `pedidos`, `locais` e as outras, com os seus locais e setores já preenchidos.

## Etapa 3 · Ajustar o login no Supabase

1. Menu **Authentication** → **Sign In / Providers** → **Email**.
   - Deixe **Enable Email provider** ligado.
   - **Desligue "Confirm email"** e salve. Assim, quem se cadastra entra direto na tela "aguardando liberação", sem depender de e-mail. A segurança continua, porque ninguém vê nada até a logística liberar o acesso.
2. O envio de e-mail do Supabase gratuito tem limite baixo por hora, e ele é usado no "Esqueci minha senha". Se a equipe precisar disso com frequência, dá para ligar o e-mail da empresa depois, em **Authentication → Emails → SMTP Settings**.

## Etapa 4 · Colocar o endereço e a chave no `config.js`

1. No Supabase, clique no botão **Connect**, no topo do projeto (ou vá em **Settings → API Keys**).
2. Copie dois valores:
   - **Project URL**, algo como `https://abcdxyz.supabase.co`;
   - **Publishable key**, que começa com `sb_publishable_`. Em projetos mais antigos, ela aparece como **anon public**.
3. Abra o `config.js` no Bloco de Notas e cole cada valor entre as aspas:

```js
window.MC_CONFIG = {
  supabaseUrl: "https://abcdxyz.supabase.co",
  supabaseAnonKey: "sb_publishable_xxxxxxxxxxxxxxxx"
};
```

4. Salve o arquivo.

> Nunca use a **secret key** nem a **service_role** no `config.js`. Elas dão acesso total ao banco.

## Etapa 5 · Subir o código no GitHub

1. No GitHub, clique em **+** (canto superior direito) → **New repository**.
   - *Repository name:* `logistica-mc`
   - Marque **Private**.
   - Clique em **Create repository**.
2. Na página do repositório vazio, clique no link **uploading an existing file**.
3. Arraste **todo o conteúdo** da pasta do projeto: os arquivos e as pastas `assets` e `supabase`. Não arraste a pasta de fora, só o que está dentro dela.
4. Embaixo, clique em **Commit changes**.

## Etapa 6 · Publicar na Vercel

1. Na Vercel, clique em **Add New… → Project**.
2. Em *Import Git Repository*, autorize o GitHub se for pedido e clique em **Import** ao lado de `logistica-mc`.
3. Em *Framework Preset*, deixe **Other**. Não precisa mudar mais nada.
4. Clique em **Deploy**. Em menos de um minuto aparece o endereço, algo como `https://logistica-mc.vercel.app`.

## Etapa 7 · Informar o endereço do site ao Supabase

1. No Supabase: **Authentication → URL Configuration**.
2. Em **Site URL**, cole o endereço da Vercel (ex.: `https://logistica-mc.vercel.app`) e salve.
3. Em **Redirect URLs**, clique em *Add URL*, cole o mesmo endereço e salve.

Sem isso, o link de "Esqueci minha senha" não volta para o sistema.

## Etapa 8 · Primeiro acesso

1. Abra o endereço da Vercel e clique em **Criar conta**.
2. **A primeira pessoa a se cadastrar vira a administradora (Logística).** Faça esse cadastro você, antes de divulgar o link.
3. Entre e confira **Cadastros**: troque a equipe e os veículos de exemplo pelos reais.

## Etapa 9 · Liberar a equipe

1. Envie o endereço para a equipe. Cada pessoa clica em **Criar conta** e cai na tela "aguardando liberação".
2. Em **Cadastros → Usuários**, defina o acesso de cada um e clique em **Salvar**:
   - **Logística:** coordenação, motoristas e ajudantes. Registram e movimentam OS e atendem pedidos.
   - **Setor:** quem faz pedidos à logística. Escolha também o setor da pessoa.
   - **Somente leitura:** diretoria e gestores que só acompanham.
   - **Bloqueado:** quem saiu da empresa.
3. No celular, abra o endereço e use **Adicionar à tela de início**. O app aparece com o ícone MC.

---

## Mudanças futuras

Qualquer arquivo alterado e enviado de novo ao GitHub (**Add file → Upload files**, com o mesmo nome) é publicado pela Vercel automaticamente em cerca de um minuto.

## Backup e relatórios externos

- **Planilha:** o botão *Exportar CSV* no Painel e no Relatório gera uma planilha que abre no Excel.
- **Banco:** o plano gratuito não inclui backup automático para baixar. Exporte o CSV todo mês; quando o uso crescer, avalie o plano pago. No plano gratuito, projetos parados por alguns dias são pausados; com uso diário, isso não acontece.
- **Power BI:** pode se conectar direto ao PostgreSQL do Supabase, com os dados de conexão em *Connect → Connection string*.

---

## Funções da atualização 03

- **Várias paradas:** no formulário, use *Adicionar parada* para montar rotas com várias retiradas e entregas, por exemplo CD 1 → CD 2 → Doryo. Em rota, cada parada é registrada com foto e assinatura. A última parada fecha a OS.
- **Rotas fixas:** marque *Repetir toda semana* e escolha os dias. O sistema cria as OS sozinho com 7 dias de antecedência, sem duplicar. Gerencie em **Cadastros → Rotas fixas**: editar, pausar ou excluir.
- **Checklist do veículo:** antes de *Iniciar rota*, a equipe responde OK ou Problema em cada item. Problemas ficam registrados na OS e aparecem no Painel, na tabela de veículos. Os itens são editados em **Cadastros → Regras**.
- **Duplicar e excluir:** no detalhe da OS. Excluir apaga de vez; para manter o registro, use *Cancelar*.

## Funções da atualização 04

- **Quilometragem:** com veículo definido, o km de saída e o km de chegada são obrigatórios. O sistema sugere o último km registrado do veículo, alerta se o número for menor que o último registro ou se a missão passar de 1.500 km, e mostra quanto rodou em cada OS. O Painel ganhou o indicador *Km rodados*, e o cadastro de veículos mostra o odômetro atual.
- **Aviso no WhatsApp:** informe o WhatsApp de quem pediu na OS. Ao concluir, o sistema abre o aviso com a mensagem de conclusão pronta; um toque abre a conversa direto com a pessoa. O botão *Avisar no WhatsApp* também fica no detalhe da OS concluída.
- **Relatórios externos:** a visão `os_km` no Supabase traz os km rodados de cada OS, pronta para Power BI ou planilhas.

## Funções da atualização 05

- **Solicitantes:** nome e WhatsApp de quem pediu passam a ser obrigatórios em toda OS. Ao digitar o nome, os contatos cadastrados aparecem na lista e o WhatsApp é preenchido sozinho. Quem é novo é salvo automaticamente ao registrar a OS. A lista fica em **Cadastros → Solicitantes**. Nos pedidos feitos pelos setores, o WhatsApp de quem pede também é obrigatório e fica lembrado para os próximos pedidos.
- **WhatsApp automático:** com a configuração do guia `WHATSAPP-AUTOMATICO.md`, o aviso de conclusão sai sozinho pelo número oficial da empresa assim que a OS é encerrada. Sem a configuração, o sistema continua abrindo a conversa no WhatsApp de quem está usando.

## Funções da atualização 06

- **Busca de local:** nas paradas da OS e no pedido do setor, digite parte do nome ou do endereço e escolha na lista.
- **Cadastrar local sem sair da tela:** se o local não existir, toque em *+ Cadastrar novo local*, informe nome, endereço e contato e salve. Ele já fica escolhido na parada. O sistema avisa quando já existe um local com nome parecido.
- **Maps e Waze:** no detalhe da OS, cada parada com endereço tem os botões para abrir a rota.
- **Permissões por usuário (Cadastros → Usuários):** *Solicitante* faz pedidos; *Somente leitura* acompanha sem fazer pedidos. Para solicitantes, marque *Cadastra fornecedor* para permitir incluir fornecedores novos no pedido (só do tipo Fornecedor; clubes, CDs e demais locais continuam com a logística).

## Funções da atualização 07

- **Setores por local:** cada setor pertence a uma unidade e aparece sempre com a sigla, por exemplo *Valet · M.G.* ou *Cozinha 2º Andar · M.C.*. Nas listas, os setores vêm agrupados por unidade.
- **Sugestão de setor na parada:** ao escolher o local de uma parada, o campo de detalhe sugere os setores daquela unidade.
- **Cadastros:** em *Setores*, cada um tem o campo *Local*; em *Locais*, cada um tem uma *Sigla*.

## Funções da atualização 09

- **Iniciar rota = saída do veículo:** ao sair (por exemplo, do Monte Carlo rumo ao fornecedor), basta o checklist e o km. Não pede mais foto na saída.
- **Foto em cada parada:** em rota, o botão principal mostra sempre o próximo passo: *Registrar retirada em Fornecedor A*, depois *Registrar retirada em Fornecedor B*, e por fim *Concluir entrega em Destino*.
  - **Retirada:** foto da mercadoria obrigatória; nome de quem liberou é opcional.
  - **Entrega:** foto do material entregue, assinatura e nome de quem recebeu.
- **Ordem garantida:** a OS só é concluída depois que todas as retiradas foram registradas com foto. Vale para qualquer OS, com 2 ou mais paradas.
- **OS antigas** que já saíram com foto na saída continuam valendo: aquela foto conta como a primeira retirada.

## Funções da atualização 10 · Manutenção

O sistema passa a se chamar **Facilities MC**. No topo, o seletor **Logística | Manutenção** troca de área. Cadastros, usuários e locais são os mesmos para as duas.

**Como instalar esta atualização**
1. No Supabase, abra **SQL Editor → New query**, cole o conteúdo de `supabase/08_manutencao.sql` e clique em **Run**.
2. No GitHub, envie os arquivos `app.js`, `styles.css`, `index.html`, `manifest.webmanifest`, `README.md`, a pasta `supabase` (com o `08_manutencao.sql`) e o arquivo `assets/qrcode.js` (dentro da pasta `assets`).
3. Em **Cadastros → Equipe**, marque a área de cada pessoa: técnicos em *Manutenção*; quem faz as duas coisas em *Logística e manutenção*.
4. Em **Cadastros → Prestadores**, cadastre as empresas terceirizadas.

**Fluxo da manutenção**
- **Chamado:** o solicitante toca em *Abrir chamado*, descreve o problema, escolhe o local, a urgência e manda foto. Acompanha tudo em *Meus chamados* e pode cancelar enquanto ninguém atendeu.
- **Triagem:** em *Chamados e OS → Chamados novos*, Facilities define categoria, prioridade, técnico ou prestador, data e prazo.
- **Execução:** *Iniciar serviço* (foto do antes e diagnóstico, opcionais) → se faltar algo, *Aguardando peça ou orçamento* (com valor do orçamento) → *Retomar* → *Concluir serviço*, com o que foi feito, foto do serviço pronto (obrigatória), custos, nome e assinatura de quem recebeu. Se houver WhatsApp de quem pediu, o aviso de conclusão fica pronto para enviar.
- **Prazos:** sem prazo definido na triagem, vale o prazo da prioridade (urgente 4 h, alta 24 h, normal 72 h, baixa 7 dias). Ajuste em **Cadastros → Regras**.
- **Preventivas:** em *Preventivas → Novo plano*, escolha o equipamento ou o local, a frequência (semanal a anual), a primeira data, o executor e o checklist. As OS são criadas sozinhas 14 dias antes, e o checklist precisa ser respondido para concluir.
- **Equipamentos e QR Code:** em *Equipamentos*, cadastre com patrimônio, local, setor, marca e garantia. *Imprimir etiquetas* gera uma folha A4 com QR Codes para colar nos equipamentos. Quem aponta a câmera para o QR abre a página do equipamento (histórico, custo acumulado) e o chamado já preenchido.
- **Painel da manutenção:** chamados por dia, aguardando triagem, atrasadas, % no prazo, tempo até o atendimento, tempo de solução, custo, categorias, locais, equipamentos com mais chamados, prestadores e equipe. *Exportar CSV* gera a planilha. A visão `manutencoes_custos` do Supabase traz o custo de cada OS para o Power BI.

**Logística mais rápida:** a Nova OS mostra só o essencial: de onde e para onde, o que vai, quem pediu, quando, equipe e veículo. Tipo, prioridade, canal, previsão, observações e rota fixa ficam em *Mais detalhes*. Se o tipo não for escolhido, o sistema define pelo trajeto (fornecedor → *Coleta em fornecedor*; CD → unidade → *Abastecimento de estoque*; para residência → *Entrega*).

## Funções da atualização 11 · Acesso por área

Em **Cadastros → Usuários**, quem tem acesso *Facilities · equipe* ganhou a coluna **Área**:
- **Só logística** (motoristas e ajudantes): veem e operam apenas OS de logística, pedidos, agenda, rotas fixas e veículos.
- **Só manutenção** (técnicos): veem e operam apenas chamados, OS de manutenção, preventivas, equipamentos e prestadores.
- **As duas áreas** (coordenação): veem tudo, trocam de área no topo e são os únicos que liberam usuários e definem acessos.

Locais, setores, solicitantes e equipe são compartilhados e podem ser editados pelas duas áreas. Cada área vê só as suas regras em *Cadastros → Regras*. A separação vale também no banco de dados: mesmo que alguém tente acessar a outra área por fora do app, o Supabase bloqueia. Solicitantes e somente leitura não mudam.

**Como instalar:** no Supabase, rode `supabase/09_acesso_por_area.sql` no SQL Editor. No GitHub, envie `app.js`, `styles.css`, `README.md` e o `09_acesso_por_area.sql` dentro da pasta `supabase`. Quem já é da equipe continua com as duas áreas até você mudar.

## Funções da atualização 12 · Custos e Gestão

Nova tela **Gestão**, para a coordenação (acesso às duas áreas) e para quem tem *Somente leitura* (diretoria, que já abre nela).

**O que mostra, mês a mês**
- Custo total de Facilities, logística e manutenção, com a comparação com o mês anterior.
- Orçamento usado, % concluídas no prazo e custo médio por OS.
- **Pontos de atenção** automáticos: unidade acima de 80% ou de 100% do orçamento, custo que subiu mais de 20%, queda no prazo, equipamento que concentra o custo, chamados abertos há mais de 7 dias e cadastros incompletos que deixam o custo subestimado.
- Gráfico dos últimos 12 meses (logística e manutenção), também em tabela.
- Custo por unidade, com orçamento e barra de uso; setores com maior custo; composição do custo (veículos, equipe, extras, peças, terceiros, mão de obra).
- **Resumo para a gerência** pronto para copiar ou enviar no WhatsApp, **Imprimir / PDF** e **Exportar CSV** com o custo de cada OS.

**Como o custo é calculado (OS concluídas no mês)**
- Logística: km rodado × custo por km do veículo + horas em rota × custo por hora de cada pessoa + custos extras (pedágio, estacionamento…) lançados no botão *Custos extras* da OS.
- Manutenção: custos lançados (peças, material, terceiros) + horas de trabalho × custo por hora dos técnicos. Ao concluir uma OS interna, informe as *Horas de trabalho*, sem as esperas.
- Unidade: a do setor que pediu; se não houver, o destino ou a origem (fornecedores não contam como unidade).

**Como instalar e configurar**
1. No Supabase, rode `supabase/10_custos_gestao.sql` no SQL Editor.
2. No GitHub, envie `app.js`, `styles.css`, `README.md` e o `10_custos_gestao.sql` dentro da pasta `supabase`.
3. Em **Cadastros → Regras → Custos padrão**, defina um custo por km e um custo por hora para todos. Depois, se quiser, valores próprios em **Veículos** (custo por km: combustível, manutenção, seguro e depreciação) e em **Equipe** (custo por hora: salário com encargos ÷ horas do mês).
4. Em **Cadastros → Locais**, preencha o **Orçamento mensal** de cada unidade.
5. A visão `os_custos` do Supabase traz o custo de cada OS de logística para o Power BI; junto com `manutencoes_custos`, cobre as duas áreas.

## Funções da atualização 13 · Consertar ou trocar e fila de pendências

**Consertar ou trocar**
- No cadastro de cada equipamento há dois campos novos: **Valor de um novo (R$)** e **Vida útil (anos)**. Se a vida útil ficar em branco, vale a típica da categoria (ar-condicionado e refrigeração 10 anos, gerador 20, elevador 25…).
- O sistema avalia cada equipamento:
  - **Trocar:** reparos dos últimos 12 meses ≥ 70% do valor de um novo, ou passou da vida útil com reparos frequentes ou caros.
  - **Avaliar troca:** reparos ≥ 40% do valor de um novo, 3 ou mais corretivas em 90 dias, passou da vida útil, ou está perto do fim dela com 2 ou mais corretivas no ano.
- O selo aparece na lista de equipamentos (com o filtro *Só com alerta de troca*). A página do equipamento explica os motivos e dá a recomendação. Há também uma lista no Painel da manutenção e na Gestão, e os casos de *Trocar* entram nos Pontos de atenção.
- A visão `equipamentos_reposicao` do Supabase traz esses números para o Power BI.

**Fila de pendências por idade**
- Mostra tudo o que está em aberto, separado por idade (0 a 2 dias, 3 a 7, 8 a 30, mais de 30), por área e por responsável (técnico, prestador, equipe da logística ou *Aguardando triagem*), com a mais antiga de cada um.
- Lista as pendências mais antigas, que abrem com um toque.
- Aparece no Painel da logística, no Painel da manutenção e, com as duas áreas juntas, na Gestão. Pendências com mais de 30 dias entram nos Pontos de atenção.
- Não entram as OS programadas para o futuro.

**Como instalar:** no Supabase, rode `supabase/11_reposicao_pendencias.sql`. No GitHub, envie `app.js`, `styles.css`, `README.md` e o `.sql` dentro da pasta `supabase`. Depois, preencha o valor de um novo e a data de instalação dos equipamentos principais.

## Atualização 14 · Fundo da tela de login

Ilustração no estilo Monte Carlo (marsala e dourado) com a rota entre as unidades, a van da logística, os prédios e as ferramentas da manutenção. É um arquivo vetorial leve (`assets/fundo-login.svg`), nítido em qualquer tela.

**Como instalar:** no GitHub, envie `styles.css` e o `fundo-login.svg` dentro da pasta `assets`. Não há SQL nesta atualização.

## Atualização 15 · Equipe de campo e lançamento passo a passo

**Acesso da equipe de campo (motoristas, ajudantes e técnicos da casa)**
1. A pessoa abre o site, toca em **Criar conta** e escolhe um **nome de usuário** (ex.: `joao.silva`) e uma senha. Não precisa de e-mail.
2. Em **Cadastros → Usuários**, escolha **Equipe de campo** e a **pessoa do cadastro da equipe** que usa aquele login. Clique em **Salvar**.
3. Pronto: no celular, ela entra com usuário e senha e vê **Minhas missões**, só com as OS em que foi escalada. Toque em *Adicionar à tela de início* para ficar como um app.
4. **Esqueceu a senha?** Em Cadastros → Usuários, clique em **Nova senha**. O sistema mostra uma senha provisória de 6 números para você passar à pessoa. No próximo acesso, ela cria a própria senha.

**O que a equipe vê no celular**
- **Minhas missões:** em andamento, para hoje e próximos dias, com o horário e o que fazer em cada uma, além das feitas no dia.
- **Logística:** *Antes de sair* (checklist do veículo e km) → em cada parada, o endereço com botões do Maps e do Waze, o que levar, a foto obrigatória e o nome de quem entregou ou recebeu → na entrega final, foto, nome, assinatura e km de chegada.
- **Manutenção:** *Começar serviço* (foto do antes, opcional) → **Terminei o serviço** (o que fez, foto do pronto, peças usadas, horas e assinatura) ou **Preciso parar** (falta peça, orçamento, prestador…) → *Retomar* quando puder.
- No banco de dados, a equipe de campo só vê e altera as próprias missões. Não consegue mudar equipe, horário, prioridade nem cancelar.

**Nova OS passo a passo (coordenação)**
- *Nova OS*, nas duas áreas, agora faz uma pergunta por tela, com botões grandes e um resumo no fim para conferir.
  - Logística: o que vai ser feito → de onde sai → para onde vai → o que vai → quem pediu → quando → quem vai.
  - Manutenção: o que precisa ser feito → tipo → onde → urgência → quem faz → quando.
- Quem gosta do formulário completo toca em *Prefere o formulário completo?* no fim da tela. Editar, duplicar, criar a partir de pedido e rota fixa continuam no formulário completo.

**Como instalar:** no Supabase, rode `supabase/12_equipe_campo.sql`. No GitHub, envie `app.js`, `styles.css`, `README.md` e o `.sql` dentro da pasta `supabase`. Confira em **Authentication → Sign In / Providers → Email** que *Confirm email* continua desligado (Etapa 3); sem isso, o cadastro por usuário não funciona.

> Os logins por usuário usam internamente o endereço `usuario@campo.facilities-mc.com`, que não recebe e-mail. Para trocar esse final, inclua `dominioUsuarios: "seu.dominio.com"` no `config.js` antes de criar as primeiras contas.

## Atualização 15.1 · Nomes dos acessos

Em **Cadastros → Usuários**, os acessos ficaram com nomes que dizem o que cada um faz, com um quadro explicativo no topo:
- **Equipe de campo · só executa:** motoristas, ajudantes e técnicos. Veem no celular só as missões em que foram escalados. Não criam nem alteram OS.
- **Gestão · cria e distribui OS:** o antigo "Facilities · equipe". Recebe os pedidos, cria as OS e escala equipe, veículo e horário.
- **Solicitante**, **Somente leitura** e **Bloqueado** continuam iguais.

Quem já estava como "Facilities · equipe" continua com o mesmo acesso, agora chamado Gestão. Mude para *Equipe de campo* quem deve só executar.

## Atualização 15.2 · Tela de usuários reorganizada

Em **Cadastros → Usuários**, cada pessoa agora tem um cartão, e os cartões ficam agrupados por tipo de acesso: *Aguardando liberação* (em destaque no topo), *Equipe de campo*, *Gestão*, *Solicitantes*, *Somente leitura* e *Bloqueados*. Cada cartão mostra só os campos daquele acesso:
- **Equipe de campo:** quem é a pessoa no cadastro da equipe.
- **Gestão:** a área (logística, manutenção ou as duas).
- **Solicitante:** o setor e a permissão de cadastrar fornecedor.

A explicação dos tipos de acesso fica em *Entenda os tipos de acesso*, e com mais de 6 contas aparece uma busca por nome.

## Atualização 16 · Cadastrar na hora, dentro da OS

Ao criar uma OS, no passo a passo ou no formulário completo, dá para cadastrar o que faltar sem sair da tela. O item cadastrado já fica escolhido na OS:
- **Local:** no campo de busca do local, o primeiro botão da lista é *+ Cadastrar novo local* (nome, tipo, endereço e contato).
- **Setor:** *+ Cadastrar setor*, com o nome e a unidade. Na manutenção, a unidade já vem marcada pelo local escolhido.
- **Pessoa da equipe** (motorista, ajudante, técnico): *+ Cadastrar pessoa na equipe*, com nome, função e telefone. Aparece no passo *Quem vai?* da logística, em *Quem vai fazer?* da manutenção e na triagem.
- **Veículo:** *+ Cadastrar veículo*, com nome, placa e tipo.
- **Prestador terceirizado:** *+ Cadastrar prestador terceirizado*, com empresa, especialidade, telefone e contato.
- **Solicitante:** basta digitar o nome e o WhatsApp de alguém novo. O sistema avisa *Solicitante novo* e cadastra ao criar a OS. A manutenção ganhou o passo *Quem pediu?* (opcional).

Se o nome já existir, o sistema usa o cadastro que já existe em vez de duplicar. Os dados completos (custo por hora, custo por km, CNPJ…) continuam em Cadastros.

**Como instalar:** no GitHub, envie `app.js`, `styles.css` e `README.md`. Não há nada para rodar no Supabase.

## Atualização 17 · Setores sem andar

**Um setor por local, sem andar:** *Jogo · M.C.*, *Bar · M.G.*, *Cozinha · M.C.*… O andar, a sala ou a mesa vão no campo **Observação** da OS (por exemplo: "3º andar, mesa de Omaha 5"), que sugere Térreo, 1º a 4º andar, Arena, Área VIP, Doca…

**O script 13 faz a conversão sozinho**, local por local:
- **M.C.:** Jogo (2, 3, 4 e Arena) → *Jogo*; Bar 2, 3, 4 e Arena → *Bar*; Caixa 2, 3, 4 e Arena → *Caixa*; Cozinha 1º a 4º → *Cozinha*; Decoração e Eventos (todos os andares) → *Decoração e Eventos*; Estacionamento (2) e (3) → *Estacionamento*; Estacionamento (Frota) → *Frota*; Sala de Segurança e Alojamento Segurança → *Segurança*; Estoque Central M.C. → *Estoque*; Recepção Arena → *Recepção*.
- **M.G.:** Jogo (1 Andar) e (Vip) → *Jogo*; Bar, Caixa e Cozinha (1 Andar e Vip) → *Bar*, *Caixa* e *Cozinha*; Cozinha (Funcionários) e Refeitório (Funcionários) → *Refeitório*.
- **Prédio Cardoso:** 2 Andar, 3 Andar e Térreo → *Administrativo*; Cozinha (2, 3 e Térreo) → *Cozinha*.
- Resultado: de 72 para 43 setores. As OS, pedidos, chamados, equipamentos, usuários, solicitantes e rotas fixas antigos passam para o setor novo, sem perder histórico.

**Juntar com…:** em **Cadastros → Setores** e **Cadastros → Locais**, a coordenação pode juntar um cadastro repetido com o certo. Tudo o que estava ligado ao repetido passa para o certo, e o repetido é apagado. Setores só se juntam com setores do mesmo local. A lista de locais aparece separada em Unidades e escritórios, Centros de distribuição, Residências e Fornecedores.

**Cadastro rápido de setor:** recusa nomes com andar ("Jogo 3º andar") e lembra que o andar vai na observação.

**Como instalar:** no Supabase, rode `supabase/13_setores_sem_andar.sql`. No GitHub, envie `app.js`, `styles.css`, `README.md` e o `.sql` dentro da pasta `supabase`.

## Atualização 18 · Locais e setores oficiais

O script `14_locais_setores_oficiais.sql` deixa o cadastro exatamente assim:

| Local | Setores |
|---|---|
| Monte Carlo Poker Club (M.C.) | Jogo, A&B, Recepção, T.I., Administrativo, Financeiro, Manutenção, Segurança, Bombeiros, RH, Operações e Logística, Compras, Uniforme, Portaria, Estoque, Limpeza, Estacionamento, Eventos e Decoração, Controle de Acesso |
| Mirage (M.G.) | Os mesmos 19 e mais Marketing |
| Restaurante Doryo | Os mesmos 19 |
| Escritório Central | Os mesmos 19 |
| Escritório Guararapes, Casas do Chefe, Casas de Funcionários, Flats do Chefe | Sem setores |
| Depósitos: CD 1, CD 2, Prédio da Cardoso, Depósito Descarte, Depósito Manutenção | Sem setores |

O andar, a sala ou a mesa vão no campo **Observação** da OS.

**O que acontece com o que já existe**
- Locais com nome antigo são renomeados: *Residência da chefia* vira **Casas do Chefe**, *Residência de funcionário* vira **Casas de Funcionários** e *Prédio Cardoso de Melo* vira **Prédio da Cardoso**. Os que faltam são criados, sem endereço: preencha em Cadastros → Locais. Fornecedores não mudam.
- Os setores antigos passam para os oficiais do mesmo local, levando as OS, pedidos, chamados, equipamentos, usuários e rotas fixas:
  - Bar, Cozinha, Confeitaria e Refeitório → **A&B**;
  - Caixa → **Jogo**;
  - Valet e Garagem → **Estacionamento**;
  - Brigada → **Bombeiros**;
  - Frota → **Operações e Logística**;
  - Mídia e Som → **T.I.**;
  - Recursos Humanos → **RH**;
  - Sala de Uniformes → **Uniforme**;
  - Decoração e Eventos → **Eventos e Decoração**;
  - os andares (Jogo 2, 3, 4, Arena…) viram um só.
- *Disponível* e os setores do Prédio da Cardoso e do CD 1 deixam de existir. As OS ligadas a eles ficam sem setor, mas mantêm o local.
- Setores criados por vocês que não estão na lista oficial são desativados: somem das listas e ficam no histórico.

**Como instalar**
1. No Supabase, no projeto do Facilities e com o tradutor desligado, rode `supabase/14_locais_setores_oficiais.sql`. Não dá para desfazer a junção dos setores.
2. No GitHub, envie o pacote completo, **menos o `config.js`**.
3. Em **Cadastros**, o selo deve mostrar **Versão 18**.

## Atualização 19 · Só os locais oficiais
- Rode `supabase/15_locais_somente_oficiais.sql` **depois do 14**. Ele junta "Residência 1/2/3… da chefia" em **Casas do Chefe**, as de funcionário em **Casas de Funcionários**, "Estoque Central M.C." no **Monte Carlo** (setor Estoque) e desativa qualquer outro local que não seja oficial nem fornecedor.
- Os endereços das casas ficam todos juntos no endereço do local.
- Em Cadastros → Setores, a lista agora vem separada por local.

## Atualização 20 · Celular
- Campos com letra de 16px no celular: o iPhone não dá mais zoom sozinho ao tocar num campo.
- Telas mais compactas no celular (títulos, cartões, indicadores e listas).
- O número da versão aparece também na tela de login.
- `vercel.json` faz o navegador sempre buscar a versão nova; os arquivos são carregados com `?v=20`.
- No site publicado, se a configuração não carregar, aparece "Não foi possível conectar" em vez do modo demonstração.

## Atualização 21 · Frota
- Rode `supabase/17_frota.sql` (depois do 16).
- Novo menu **Frota** na logística: situação de cada veículo, alertas de conferência, troca de óleo e revisão.
- Cadastro completo do veículo: marca, modelo, cor, ano, combustível, RENAVAM, chassi, uso (logística, traslado, escolta, particular do chefe), km inicial, intervalos de óleo e revisão (km e, se quiser, meses) e documento em PDF ou foto (arquivo privado).
- Conferência semanal (prazo ajustável na tela Frota): óleo, água, vidros, travas, fechaduras, estepe, pneus e km. Item ruim abre na hora uma OS de manutenção (categoria Veículos, prioridade alta).
- O km do veículo se atualiza pela conferência, pelos serviços lançados e pelo km final das rotas.
- A equipe de campo vê no topo de "Minhas missões" os veículos que precisam de conferência.
- O Painel da logística mostra o quadro "Frota · atenção" com o que está vencido ou perto de vencer.

## Atualização 22 · Lavagem e higienização
- Rode `supabase/18_lavagem.sql` (depois do 17).
- Cada veículo tem o prazo de lavagem (padrão 7 dias) e de higienização interna (padrão 30 dias), em Frota → Editar cadastro.
- Lançamento em Frota → "Registrar lavagem" (ou pelo botão "Lavagem" de cada veículo): lavagem externa, lavagem completa (vale como lavagem e higienização), higienização interna ou com ozônio/ar; data, valor, local, km e foto opcionais.
- A equipe de campo vê no celular os veículos com lavagem pendente e pode registrar.
- O painel e a frota mostram a limpeza atrasada, vencendo ou sem registro; o valor entra no total de serviços do veículo.

## Atualização 23 · Frota como área própria
- Rode `supabase/19_area_frota.sql` (depois do 18).
- No topo, o seletor tem três áreas: **Logística · Manutenção · Frota**.
- Menu da Frota: Painel (pendências, OS abertas dos veículos, custo por veículo e por tipo, km nas rotas, últimos registros), Veículos, Conferências, Lavagens, Serviços e custos (com exportação CSV) e Cadastros.
- Novo acesso "Só frota" em Cadastros → Usuários. "Logística e frota" (antigo "Só logística") continua vendo a frota. "Todas as áreas" vê tudo.
- O quadro da frota saiu do Painel da logística. O número no botão Frota mostra os itens vencidos ou atrasados.

## Atualização 24 · Tipos de veículo
- Tipos: Carro, Utilitário, Van, Caminhão 3/4, Caminhão toco, Moto, SUV, Caminhonete e Outro.

## Atualização 25 · Ícone do app
- Novo ícone para a tela do celular: emblema MC, FACILITIES e Logística · Frota · Manutenção (arquivos assets/icone-app-*.png).

## Atualização 26 · Abertura mais confiável no celular
- Se o celular abrir o app antes de a internet conectar, aparece "Sem conexão" e o sistema entra sozinho quando a conexão volta (antes caía no login).
- Se o login voltar sozinho em segundo plano, a tela de login sai sozinha.
- Carregamento com limite de tempo: se travar, aparece o aviso de conexão lenta ou a tela "Não foi possível abrir" com o detalhe do erro e o botão Recarregar.
- Ao voltar de outro app, o iPhone não mostra mais uma tela antiga congelada.

## Atualização 27 · Diagnóstico
- Abra o endereço com ?diag=1 no fim (ou toque em "diagnóstico" na tela de login) para ver a versão, a sessão salva, o que carregou e os últimos erros. Tem o botão "Apagar login salvo e recarregar".

## Atualização 28 · Diagnóstico passo a passo
- Depois de abrir uma vez com ?diag=1, aparece o botão "Diagnóstico" em todas as telas, com cada passo da abertura e da abertura anterior. "Desligar diagnóstico" remove o botão.

## Atualização 29 · Correção da tela misturada no celular
- Causa: ao mudar o tamanho da tela (o iPhone faz isso ao recarregar, rolar e abrir o teclado), o sistema redesenhava o painel mesmo sem ninguém conectado, por cima da tela de login.
- Agora só redesenha quando a largura muda (girar o celular) e nunca sem login.

## Atualização 30 · OS de veículo só na Frota
- Rode `supabase/20_os_da_frota.sql` (depois do 19).
- Nova página "OS da frota" na área Frota: lista, nova OS, triagem, agendamento, equipe/terceiro, custos e conclusão (a mesma gaveta da manutenção).
- A área Manutenção (infraestrutura) não mostra mais OS de veículo; a equipe "Só manutenção" não vê nem altera essas OS.
- Conferência com item ruim e alertas de óleo/revisão abrem OS da frota.

## Atualização 31 · Equipe = funcionários com login · "Estou ciente"
- Rode `supabase/21_equipe_ciencia.sql` (depois do 20).
- Ao liberar alguém como Equipe de campo, não precisa escolher a pessoa: o sistema usa a ficha dele, uma ficha sem login com o mesmo nome, ou cria a ficha sozinho (com a função escolhida).
- Na OS, a equipe é escolhida entre todos os funcionários; quem ainda não tem login aparece marcado "sem acesso ao app".
- No celular, a OS nova aparece como "Nova · confirme". A pessoa toca em "Estou ciente da missão" e só então aparece o botão para iniciar (o banco também exige).
- Na OS, a coordenação vê quem já está ciente e quem falta. Quem sai da escala perde a ciência.

## Atualização 32 · Demandas emergenciais
- Rode `supabase/22_emergencias.sql` (depois do 21).
- Celular da equipe: a tela inicial mostra só as missões, com um menu "Demanda emergencial" e "Veículos" (disponíveis e em uso; sem o carro particular do chefe).
- Quem executa registra a emergência (logística, manutenção ou frota, conforme o acesso): quem pediu, por que é emergência, "vou fazer agora" ou "já fiz". A OS nasce no nome dela, ciente.
- Painéis da logística, manutenção e frota: quadro de emergências (quantidade, % das OS, fora do horário, quem pediu, quem registrou) e avaliação: emergência de verdade / dava para programar / não era emergência.

## Atualização 33 · Falar em vez de escrever
- Na demanda emergencial, cada campo de texto tem o botão "Falar": a pessoa fala e o texto aparece escrito (soma ao que já estava). Onde o navegador não tem esse recurso, aparece a dica de usar o microfone do teclado do celular.

## Atualização 34 · Microfone em todo o sistema
- Todo campo de texto (Logística, Manutenção e Frota) tem o microfone: nos formulários, um ícone dentro do campo; nas telas do celular da equipe, o botão "Falar". Ficam sem microfone: placa, chassi, RENAVAM, telefone, e-mail, senha, números, valores e buscas.

## Atualização 35 · Correção dos erros do console
- Ícones do app agora ficam na raiz do site (icone-*.png), junto do app.js.
- Rode `supabase/23_completar_banco.sql`: cria o que faltava (solicitantes, telefone dos usuários, aviso por WhatsApp) e mostra a conferência de tudo o que o sistema usa.

## Atualização 36 · Lançamento mais simples
OS de logística em 4 telas e de manutenção em 3. O microfone escuta uma frase e para sozinho (no máximo 20 segundos).

## Atualização 37 · Controle de Eficiência
**Rodar no Supabase:** `supabase/24_eficiencia.sql` (uma vez). No fim aparece uma conferência com 6 itens "OK".
- **Veículo:** km por litro vazio/leve e com carga pesada, custo da troca de óleo e filtro, custo e duração dos pneus (Frota → Veículos → Editar cadastro).
- **Combustível** (menu da Frota): lançar por quinzena os litros, o valor pago e o km do painel. O sistema mostra km/l real, % do esperado e R$ por km.
- **OS de logística:** carga leve ou pesada.
- **OS da frota feita por prestador:** ao programar, nasce sozinha a OS de logística "Levar veículo à oficina"; ao concluir, a OS "Buscar veículo na oficina". Na conclusão há o campo "Valor pago pelo serviço".
- **Controle de Eficiência** (menu de todas as áreas): ranking de consumo dos veículos e ranking dos funcionários (missões, tempo médio, missão mais longa). A coordenação geral vê também o custo de cada missão (equipe + combustível + óleo + pneus + extras) e cadastra os salários. Os salários ficam protegidos no banco: só quem tem acesso a todas as áreas vê.

## Atualização 38 · Lista da Manutenção
Os números das abas de Chamados e OS passam a contar só o que aparece na lista; OS de veículo ficam em Frota › OS da frota.

## Atualização 39 · TV e celular da manutenção
**Rodar no Supabase:** `supabase/25_painel_manutencao.sql` (uma vez). No fim aparecem 5 itens "OK".
- **Dois logins novos** (Cadastros › Usuários › Acesso):
  - **TV da manutenção · só mostra:** abre direto o painel da TV com as OS a fazer (por prioridade), em execução (com quem está fazendo) e finalizadas nas últimas 24 h. Passou do prazo, pisca em vermelho. Não altera nada.
  - **Celular da manutenção · equipe:** o celular do setor. A equipe toca na OS, escolhe quem vai fazer (especialistas aparecem primeiro), inicia, pausa e finaliza dizendo o que foi feito (foto opcional).
- **Prazos pela prioridade**, contados da abertura: urgente 2 h · alta até 23h59 do mesmo dia · média até 23h59 do 2º dia seguinte · baixa até 23h59 do 3º dia seguinte.
- **Especialidades** de cada pessoa (Cadastros › Equipe › Editar), podendo marcar várias.
- Ao criar a OS, o gestor define a prioridade; a equipe não precisa ser escolhida (fica "Equipe da manutenção").
- O gestor vê a mesma tela da TV no menu **Painel TV**.

## Atualização 40 · Atualização automática
As telas se atualizam sozinhas: na hora pelo tempo real do Supabase e, como reserva, a cada 30 segundos. Ao desbloquear o celular ou voltar para a aba, a tela também se atualiza. Quando entra OS ou pedido novo, aparece um aviso. O que está sendo digitado num formulário não é apagado.

## Atualização 41 · Novo visual da TV da manutenção
Cabeçalho em degradê marsala com a assinatura dourada, indicador "Ao vivo", indicadores no topo (a fazer, em execução, atrasadas, finalizadas e % no prazo), cartões com barra de prazo, iniciais de quem está fazendo e alerta piscando em vermelho no que passou do prazo.

## Atualização 42 · Rotas da logística
**Rodar no Supabase:** `supabase/26_rotas.sql` (uma vez). No fim aparecem 5 itens "OK".
- **No celular do motorista**, a rota tem 4 passos: **Saí com o veículo** (checklist rápido de 6 itens + km), **Começar a rota** (marca as OS que vão juntas + km), **Terminei a rota** (km) e **Devolvi o veículo** (km; a hora é registrada sozinha). Dá para incluir outra OS no meio do caminho. Item ruim no checklist abre OS da frota sozinho.
- Cada OS continua com as suas paradas, fotos e assinatura, sem pedir km.
- **Custo:** o percurso da rota (km e horas da saída à devolução, combustível, óleo, pneus e equipe) é um só e é dividido entre as OS pela distância de cada uma. Assim o custo do dia não soma o mesmo percurso duas vezes.
- **Cadastros › Distâncias:** km entre as unidades, usado na divisão. Sem a distância, divide pelo número de paradas.
- **Menu Rotas** (Logística): as rotas de cada dia, com os horários, os km, as OS de cada rota, a parte de cada uma e o custo do dia.

## Atualização 43 · Fotos mais leves
**Rodar no Supabase:** `supabase/27_fotos_leves.sql` (uma vez). No fim aparecem 3 itens "OK".
- Fotos novas guardadas em 1024 px e qualidade reduzida: cerca de 100 KB cada (antes passavam de 400 KB). No máximo 3 por etapa.
- Foto só é obrigatória quando há problema: avaria ou falta relatada na entrega, item ruim no checklist de saída da rota ou no checklist da manutenção. Nos demais casos é opcional.
- Comprovante da entrega final: nome e assinatura de quem recebeu (ou uma foto, se não der para assinar).
- Cadastros › Regras › **Fotos antigas** (coordenação geral): apaga as fotos das OS encerradas há mais de 6 meses, mantendo histórico, textos e assinaturas.

## Atualização 44 · Horário informado, OS no caminho e TV estilo aeroporto
**Rodar no Supabase:** `supabase/28_campo_autonomo.sql` (uma vez). No fim aparecem 4 itens "OK".
- **Horário informado à mão:** se o celular descarregou ou ficou sem internet, a equipe toca em **"Aconteceu em outro horário?"** e informa dia e hora. Vale na saída do veículo, no início e no fim da rota, na devolução, em cada retirada e entrega, no início e no fim da manutenção (app de campo e celular da manutenção). O sistema não aceita horário no futuro, com mais de 7 dias ou antes da etapa anterior. O histórico marca "horário informado".
- **Nova OS no caminho:** o motorista cria a OS sozinho quando pedem outro serviço no trajeto: de onde e para onde (unidade cadastrada ou endereço escrito), o que levar, carga, quem pediu e telefone. Em rota, a OS já entra na rota e no mesmo veículo; sem rota, fica nas missões dele.
- **Coordenação:** essas OS aparecem com o selo **"Criada no campo"**. Na OS, confira e toque em **Marcar como revisada**.
- **TV da manutenção estilo painel de aeroporto:** quadro escuro com as colunas Prioridade, OS, Serviço, Local, Responsável, Prazo e Situação. As atrasadas ficam no topo e piscam; a lista vira de página sozinha a cada 12 segundos. Ao lado, as finalizadas das últimas 24 h; embaixo, um letreiro com o que está acontecendo agora.

## Atualização 45 · Ordens do dia
Não precisa rodar nada no Supabase.
- **Painel da logística e Painel da manutenção:** novo quadro **Ordens do dia** no topo, em três colunas: **A fazer** (programadas ou pedidas no dia e, hoje, também as pendentes que ficaram de dias anteriores), **Em execução** e **Feitas**. Use ‹ e › para ir de um dia para outro, escolha a data no calendário ou toque em **Hoje**. Toque numa OS para abrir; **Ver na lista** abre a lista já filtrada naquele dia.
- **Ordens (logística), Chamados e OS (manutenção) e OS da frota:** nova linha **Dia** com Todos os dias · Hoje · Ontem · calendário. Com um dia escolhido, as abas viram Tudo do dia · A fazer · Em execução · Feitas · Canceladas, com a contagem de cada uma.

## Atualização 46 · TV mais sóbria
Não precisa rodar nada no Supabase. A TV da manutenção ficou só com as cores do Monte Carlo (preto, marsala, dourado e bege), sem selos coloridos. O vermelho aparece apenas no que está atrasado, com um aviso discreto. Dentro do sistema (menu Painel TV), o quadro fica mais compacto para caber na tela do computador.

## App Android (APK, sem loja)
O app abre o sistema da Vercel em tela cheia, com o ícone do Facilities MC. Câmera, microfone, assinatura e login funcionam como no Chrome, e as atualizações do sistema chegam sozinhas, sem instalar o APK de novo.
- `android/`: projeto do app (pacote `br.com.grupomontecarlo.facilities`).
- `.github/workflows/apk.yml`: o GitHub monta e assina o APK sozinho.
- `.well-known/assetlinks.json`: prova que o app é do site, para abrir sem barra de endereço.
- `.vercelignore`: a Vercel não publica as pastas do app.
- **A chave de assinatura (arquivo .keystore) e a senha NÃO vão para o GitHub.** Elas ficam nos segredos do repositório e numa cópia guardada com a coordenação. Sem a mesma chave, um APK novo não instala por cima do antigo.

## Atualização 47 · Tela cheia no computador
Não precisa rodar nada no Supabase. No computador o sistema passa a ocupar a largura toda da tela (antes parava em 1280 px), com margens laterais que crescem conforme o monitor. No celular nada muda.

## Atualização 48 · Gestão por área e traslado de funcionários
Não precisa rodar nada no Supabase.
- **Gestão separada:** em Logística, a Gestão mostra só a logística; em Manutenção, só a manutenção; e a Frota ganhou a sua Gestão (OS da frota, serviços lançados e combustível por veículo, custo por km). Resumo para a gerência, PDF e CSV também saem só da área aberta.
- **Traslado de funcionários:** na Nova OS da logística, escolha **Traslado de funcionários** no primeiro passo. As paradas viram **Embarque** e **Desembarque**, e em vez de itens você informa quantas pessoas vão (e, se quiser, o nome de cada uma). No celular o motorista só confirma o embarque e o desembarque: sem foto e sem assinatura.
- Menu da Frota mais compacto para caber na tela.

## Atualização 49 · Crédito no rodapé
Não precisa rodar nada no Supabase. Rodapé em todas as telas (e numa linha discreta no fim da TV da manutenção): "Idealizado e desenvolvido por Anderson TB · Facilities Grupo Monte Carlo · Coordenação de Logística e Frota · Tel. (11) 92588-6004", com o número da versão.

## Atualização 50 · Registrar etapas depois (sem bateria ou sem internet)
Não precisa rodar nada no Supabase.
- **Celular da equipe:** quando a etapa anterior (ou o horário marcado) já passou há mais de 2 horas, o campo **"Quando aconteceu?"** já abre sozinho em cada etapa (saída, início da rota, retirada/embarque, entrega/desembarque, fim da rota, devolução, início e fim da manutenção), com o aviso "Está registrando depois?". Missões de dias anteriores aparecem em **De dias anteriores**. Vale até 7 dias para trás.
- **Coordenação (computador):** ao registrar a saída, uma parada, a conclusão da OS de logística, ou iniciar e concluir uma OS de manutenção pela própria OS, há o campo **Quando** (até 60 dias para trás). Assim a coordenação lança tudo depois, no horário certo, quando a equipe não conseguiu.
- Nunca aceita horário no futuro nem antes da etapa anterior. O histórico marca "horário informado".

## Atualização 51 · Corrigir km, excluir cadastros e importar abastecimentos
**Rodar no Supabase:** `supabase/29_corrigir_excluir_importar.sql` (uma vez). No fim aparecem 4 itens "OK".
- **Corrigir km:** na página do veículo (Frota › Veículos › abrir o veículo), botão **Corrigir km** no quadro Quilometragem. Informe o km certo e o motivo. O km informado vale a partir de agora; os registros antigos ficam no histórico, mas não contam mais.
- **Excluir cadastro feito por engano:** em Cadastros (Equipe, Veículos, Locais, Setores, Solicitantes e Prestadores), botão **Excluir** (só a coordenação geral). Se o cadastro já estiver em uso em alguma OS, rota ou abastecimento, o sistema não apaga e mostra onde está em uso: aí desative (ou junte com o certo, em Locais e Setores).
- **Importar abastecimentos:** em Frota › Combustível, botão **Importar planilha** (Excel ou CSV). A planilha precisa das colunas **Placa** e **Valor**; **Litros**, **Data** e **Km** são opcionais. O sistema confere cada placa (formato antigo e Mercosul), mostra o que vai lançar, avisa placas não cadastradas e linhas que parecem já lançadas, e lança cada valor no veículo certo.

## Atualização 52 · Excluir veículo junto com o histórico dele
**Rodar no Supabase:** `supabase/30_excluir_com_historico.sql` (uma vez). No fim aparecem 2 itens "OK".
- Em Cadastros › Veículos › **Excluir**: se o veículo só tem histórico próprio (serviços, conferências ou abastecimentos) e não aparece em nenhuma OS nem rota, aparece o botão **Excluir veículo e esse histórico** (pede confirmação). Se aparecer em OS ou rota, continua bloqueado: desative.

## Atualização 53 · Custo de combustível pelo km real do odômetro
Não precisa rodar nada no Supabase.
- **Problema resolvido:** um veículo usado também em serviços que não entram no sistema (ex.: Renegade no traslado de clientes) tinha o combustível da quinzena inteira dividido só pelos poucos km das OS, e cada OS ficava cara demais.
- **Conferência semanal:** o campo **Km atual do veículo** é obrigatório (não salva sem ele e avisa se for menor que o último).
- **Custo real por km** = valor abastecido na quinzena ÷ km que o veículo rodou na quinzena pelo odômetro (conferências, rotas, OS, serviços ou km do painel do lançamento). Quando as leituras não cobrem a quinzena inteira, o km aparece com "≈" (estimado).
- **Cada OS (e cada rota)** paga só os km da missão × esse custo real por km. A gaveta da OS mostra a conta. Sem leitura de odômetro, continua usando o consumo esperado do cadastro.
- Em Combustível, lançamentos sem km de odômetro aparecem com "falta km" (os km das OS não entram mais na conta do R$/km).

## Atualização 54 · O que cada funcionário fez
Não precisa rodar nada no Supabase.
- Novo item no menu: **Funcionários** (Por funcionário), nas três áreas. Sem escolher ninguém, mostra a equipe toda no período (OS concluídas, em andamento, rotas, conferências e lavagens, horas e km). Clicando no nome, aparece tudo o que a pessoa fez, dia a dia: OS da logística, rotas, OS da manutenção, OS da frota, conferências e lavagens registradas por ela.
- Filtros: período (hoje, 7 dias, quinzena, mês, 30/90 dias, ano ou datas escolhidas), situação (só o concluído ou tudo, inclusive em andamento) e tipo de serviço. Clique numa OS para abri-la. Botões **Exportar CSV** e **Imprimir / PDF**.
- Em Ordens (logística) e em Chamados e OS (manutenção), novo filtro **Funcionário** dentro de Filtros.
- No Controle de Eficiência › Funcionários, o nome de cada pessoa abre a página dela.
- Conferências e lavagens aparecem para quem tem acesso ao app (ficha da equipe ligada ao usuário).

## Atualização 55 · Escolher motorista, ajudantes e veículo em caixas de seleção
Não precisa rodar nada no Supabase.
- Na Nova OS (passo a passo e formulário completo), o quadro **Equipe e veículo** tem caixas de seleção: **Motorista** (motoristas primeiro), **Veículo** (agrupado por tipo, com placa) e **Ajudantes** (cada ajudante escolhido vira uma etiqueta com × para tirar).
- Abaixo do veículo aparece o km atual e avisos úteis: conferência atrasada ou veículo em rota agora.
- O motorista é a primeira pessoa da OS; nas OS antigas, quem tem a função Motorista é mostrado como motorista.

## Atualização 56 · OS da logística registrada depois sem cair como atrasada
Não precisa rodar nada no Supabase.
- O atraso da OS sempre foi calculado pelo horário de conclusão informado (não pela hora em que se registra). O risco era esquecer de trocar o horário, que vem preenchido com "agora".
- Na última etapa (entrega final ou desembarque), se o prazo da OS já passou, o campo **"Quando terminou?"** abre sozinho com o aviso **"O prazo desta OS já passou"**, no celular da equipe e no painel da coordenação.
- Enquanto a pessoa escolhe o dia e a hora, aparece na hora: **"Com este horário a OS fica no prazo"** (verde) ou **"fica atrasada 1 h 09 min"** (vermelho), com o prazo ao lado.

## Atualização 57 · A OS da logística termina na volta à base
**Rodar o script `supabase/31_volta_base.sql` no SQL Editor do Supabase** (uma vez; o resultado mostra 4 linhas OK).
- **Base de cada pessoa:** em Cadastros › Equipe, cada motorista ganha o campo **Base (onde pega e devolve o veículo)**. Quem é do Monte Carlo sai e volta ao Monte Carlo; quem é do Mirage sai e volta ao Mirage.
- **Celular do motorista, mais simples:** "Sair com o veículo" agora faz tudo numa tela só: veículo, OS que vai fazer, base, checklist e km. Acabou a tela separada "Começar a rota".
- **Na última entrega a OS não encerra:** ela fica **Voltando à base**. A OS só termina quando o motorista toca **Cheguei na base** e informa o km. Acabaram as telas "Terminei a rota" e "Devolvi o veículo": a chegada na base faz as duas coisas.
- **Painel da coordenação:** na última parada o botão é "Registrar entrega" (sem km). Depois aparece **Registrar volta à base**, com o km e a hora. O aviso no WhatsApp já pode ser enviado na entrega.
- **Atraso só na saída:** a OS fica "Atrasada" quando ainda não saiu e passou do horário marcado. Depois que saiu, não conta mais atraso. Indicadores: "Saíram no horário".
- **Tempo médio por serviço:** o sistema compara cada missão com a média dos serviços iguais (mesma base, mesmas paradas, mesmo tipo) e avisa **Acima do tempo médio** (15% acima da média, no mínimo 10 minutos). A média aparece depois de 3 serviços iguais. Nova aba em Controle de Eficiência › **Tempo por serviço**, e um indicador no Painel.

## Atualização 58 · Setor de cada pessoa e técnicos em caixa suspensa
**Rodar o script `supabase/32_setores_equipe.sql` no SQL Editor do Supabase** (uma vez; mostra 1 linha OK).
- **Setor onde trabalha:** em Cadastros › Equipe, cada pessoa tem um setor: Logística, Manutenção, Frota, Estacionamento, Logística e manutenção ou Outro setor. A pessoa não precisa ter login: é só cadastrar o nome.
- **Filtro por setor** em Cadastros › Equipe, com a quantidade de pessoas em cada um. Quem é cadastrado pela área da Manutenção já vem com o setor Manutenção.
- **Execução da manutenção:** só aparecem as pessoas do setor **Manutenção** (ou Logística e manutenção). Nas OS de veículo, aparece também quem é da Frota. Na logística, só Logística, Frota e Logística e manutenção.
- **Celular da manutenção (login único):** quem estiver na casa abre a OS, escolhe o próprio nome em **"Quem está fazendo?"** (caixa suspensa) e toca em Iniciar. Dá para juntar mais pessoas em "Mais alguém".
- **Nova OS da manutenção:** "Quem vai fazer" e "Mais alguém" também em caixa suspensa, com os especialistas da categoria no topo.

## Atualização 59 · OS com equipe e veículo não fica presa em "Registrada"
Não precisa rodar nada no Supabase.
- Antes, a OS só passava para **Agendada** com data, equipe e veículo. Quem salvava só a equipe e o veículo (sem data) via a OS continuar em "Registrada", com o botão "Agendar equipe e veículo".
- Agora, com equipe e veículo e sem data, a OS fica **agendada para agora**: aparece no celular do motorista e o botão **Saída do veículo** já aparece no painel. Vale no formulário completo e no passo a passo.

## Atualização 60 · Som e notificação de nova missão
Não precisa rodar nada no Supabase.
- **Celular da equipe de campo:** quando a coordenação escala a pessoa numa OS (logística, traslado ou manutenção), toca um som, o celular vibra, aparece uma faixa no topo com **Ver** e, se o app estiver em segundo plano, uma notificação do Android. Se ninguém abrir, o som repete até 3 vezes (a cada 1 min e meio).
- **Celular da manutenção:** o mesmo aviso quando entra uma OS nova na fila (urgente aparece como URGENTE).
- **Ativar:** na primeira vez, o celular mostra o cartão **Ative o aviso de nova missão**. Toque em **Ativar avisos** e permita as notificações. **Testar som** toca o aviso.
- Arquivo novo `sw.js` (mostra as notificações). O app Android passa a entregar as notificações (pasta `android`): gere e instale o APK novo.
- Com o app **fechado** de vez, o Android pode não avisar (isso precisa de notificação por servidor, o "push"; fica para uma próxima etapa).

## Atualização 61 · Corrigir o km de um dia (sem excluir nada)
**Rodar o script `supabase/33_recalcular_km.sql` no SQL Editor do Supabase** (uma vez; mostra 1 linha OK).
- Na página do veículo, botão **Corrigir km de um dia**: escolhe o dia e aparecem todos os km registrados naquele dia (saída e volta das rotas, OS, conferências e serviços). Corrija só o que está errado, escreva o motivo e salve.
- Nada é excluído: as OS, as rotas e os horários continuam iguais. No histórico de cada OS (e na observação da rota) fica o valor antigo, o novo, quem corrigiu e o motivo.
- Depois de salvar, o km atual do veículo é recalculado com os km certos.
- Atalho: na OS com veículo, botão **Corrigir km**, que abre a correção já no dia da OS. Quando o km da chegada fica menor que o da saída, a mensagem leva direto para essa correção.

## Atualização 62 · Veículo da OS diferente do veículo da rota
Não precisa rodar nada no Supabase (mas o script 33 da atualização 61 precisa estar rodado).
- **Causa do km errado:** em "Sair com o veículo", o celular vinha marcado com o último veículo usado no aparelho (ex.: Renault Master), e não com o veículo da OS (ex.: Fiorino). A rota saía com o km da Master, e a OS da Fiorino não fechava com o km certo.
- **Agora** o veículo marcado na OS vem escolhido na saída. Se o motorista escolher outro, aparece o aviso "OS-0075 está marcada para Fiorino. Você escolheu Renault Master…" e ele precisa confirmar. Confirmando, a OS passa para o veículo que realmente saiu.
- **Rotas que já saíram assim:** na OS aparece o quadro **Veículo diferente**, com dois botões: **Foi a Fiorino: corrigir a rota** (a rota passa para a Fiorino e abre o Corrigir km de um dia para acertar o km da saída) ou **Foi a Master: corrigir a OS** (a OS passa para a Master).

## Atualização 63 · Rota esquecida aberta (OS de vários dias juntas)
Não precisa rodar nada no Supabase (o script 33 da atualização 61 precisa estar rodado).
- **Causa:** uma rota que não foi encerrada (sem "Cheguei na base") continuava aberta nos dias seguintes. Toda OS nova do motorista entrava nela, com o veículo e o km do dia em que ela saiu. Por isso uma OS de hoje aparecia "junto com" OS de outros dias e não fechava com o km certo.
- **Rotas › Rota aberta de outro dia:** quadro vermelho no topo da página Rotas e na OS, com o botão **Arrumar a rota**. Nele você marca quais OS foram naquela saída, corrige o veículo e o km da saída, encerra a rota (hora e km da chegada, ou "Não sei os km desta saída") e as OS de hoje vão para uma **rota nova** com o veículo e o km certos. Nada é excluído e fica registrado quem arrumou.
- **No celular:** rota aberta de outro dia aparece em vermelho ("Aberta desde 23/11"). OS nova não entra mais nela: o motorista é avisado para encerrar a rota antiga primeiro (ou avisar a coordenação). Ao incluir uma OS de outro veículo numa rota, aparece aviso e é preciso confirmar.
- O botão **Arrumar rota** também fica em cada rota da página Rotas.

## Atualização 64 · Cadastros por área, salário no cadastro e vários ajudantes
Rode no Supabase o script **34_areas_cadastros.sql** (pode rodar mais de uma vez; a conferência no final deve dizer OK nas duas linhas).
- **Equipe e Prestadores separados por área:** em Cadastros, a Logística vê só a equipe e os prestadores da Logística; a Manutenção, os seus; a Frota, os seus. Locais, Setores, Veículos e Distâncias continuam os mesmos para todos.
- **Pessoa em mais de uma área:** no cadastro da equipe, marque as áreas em que ela trabalha (ex.: Logística e Manutenção). Ela aparece nas listas de cada área marcada.
- **Prestadores:** cada um atende as áreas marcadas. Os que já existiam ficaram na Manutenção (os de veículos, também na Frota).
- **Salário no cadastro do funcionário:** a coordenação geral cadastra o salário, as horas trabalhadas no mês e os encargos, e já vê o custo por hora. É o mesmo valor da aba Salários da Eficiência, usado no custo das OS. As outras pessoas não veem o salário.
- **Ajudantes:** na criação da OS, os ajudantes agora são botões. Toque em quantos quiser.
- Corrigido: as especialidades (e as áreas) do cadastro da equipe não marcavam ao tocar.

## Atualização 65 · Ajudantes em caixa suspensa
Não precisa rodar nada novo no Supabase (o script 34 da atualização 64 precisa estar rodado).
- Na criação da OS, os ajudantes voltam a ficar numa **caixa suspensa**, igual à do motorista. Ao abrir, marque quantos quiser e toque em **Pronto**. A caixa mostra os nomes escolhidos.
- O mesmo vale para "Mais alguém" na manutenção e para a tela do celular da oficina.

## Atualização 66 · Uso do veículo: ciência reserva, OS com começo e fim, km fora das OS
Rode no Supabase o script **35_uso_veiculo.sql** (pode rodar mais de uma vez; a conferência no final deve dizer OK nas três linhas).
- **Ciência = reserva:** ao tocar em "Estou ciente", o veículo da OS fica reservado para o motorista até ele devolver. Na Frota aparece "Reservado para Fulano (OS-0075)" ou "Em uso por Fulano desde 11:19".
- **Retirar o veículo:** checklist rápido e km. Se o motorista já está no ponto de retirada, a OS começa junto (mesmo km). Se o veículo está reservado para outra pessoa, aparece aviso e ele precisa confirmar; a coordenação vê "retirado com reserva de outra pessoa" na página Rotas.
- **Cada OS só tem começo e fim:** começo no ponto de retirada (o km já vem preenchido com o último registrado) e fim na entrega, com o km. A OS fica Concluída na entrega. Sem etapas de cada parada e sem "voltar à base" por OS.
- **Devolver o veículo:** km final. O celular mostra quanto rodou, quanto foi nas OS e quanto ficou fora das OS.
- **Km fora das OS:** rodado (devolução − retirada) menos a soma das OS (OS feitas ao mesmo tempo contam o trecho em comum uma vez). Aparece na página Rotas (com alerta), no Painel (últimos 7 dias) e em Eficiência › Km fora das OS. A coordenação pode **Justificar** (ex.: abastecimento).
- O custo de cada OS agora usa o km dela (do começo ao fim).
- Corrigir o km de um dia: quando a OS começou junto com a retirada, o km aparece numa linha só e é corrigido nos dois.
- Corrigido: o motorista não conseguia passar a OS para o veículo que ele retirou (o banco recusava). O script 35 libera só para o veículo que está com ele.

## Atualização 67 · Varredura de km digitado errado
Não precisa rodar nada novo no Supabase (os scripts 34 e 35 precisam estar rodados).
- **Causa:** "Corrigir km atual" muda só o km de hoje do veículo. As rotas e OS antigas com km digitado errado continuavam com o valor errado e entravam no custo, na eficiência, no painel da frota e na página de cada funcionário (ex.: 27.003 km numa rota de 1 hora).
- **Viagem impossível não entra mais em soma nenhuma:** rota ou OS com mais de 600 km, km final menor que o inicial ou média acima de 130 km/h aparece como **km a conferir** e fica fora do custo e da eficiência até ser corrigida.
- **Varredura por veículo:** na página do veículo aparece o quadro **Km a conferir**, com cada registro suspeito (viagens impossíveis e km que não combinam com os registros de antes e de depois) e o botão **Corrigir este dia**. No "Corrigir o km de um dia", as linhas suspeitas ficam marcadas, com o km esperado.
- **Avisos:** Veículos, Painel da frota, Rotas e Eficiência mostram quantos registros de km estão a conferir e em qual veículo. A OS e a rota com km impossível também avisam.
- Corrigido: o Painel da frota somava o km das OS sem conferir se era possível.

## Atualização 68 · Áreas de Traslado e Segurança
Rode no Supabase o script **36_traslado_seguranca.sql** (pode rodar mais de uma vez; a conferência deve dizer OK nas quatro linhas). Os scripts 34 e 35 precisam estar rodados antes.
- **Novas áreas no topo:** Traslado (para quem tem acesso à logística) e Segurança (só a coordenação geral).
- **Traslado:** tem Painel, Ordens, Rotas, Agenda, Relatório e Eficiência próprios. As OS do traslado não aparecem na Logística e as da Logística não aparecem no Traslado. Na Nova OS do Traslado há **Traslado de cliente** (nome do cliente, endereço digitado ou unidade, telefone opcional), Traslado de funcionários e Pequeno objeto. O traslado de cliente não tem foto nem assinatura: só começo e fim, com o km.
- **Motorista do traslado (celular):** mesmo fluxo da logística (ciência, retirar o veículo, começo e fim de cada OS, devolver). Em "Nova OS no caminho" ele escolhe Traslado de cliente (nome e endereço) ou Objeto.
- **Segurança (celular):** botão "Registrar saída" com veículo, equipe, tipo (Segurança, Traslado de funcionários, Cliente VIP), km e hora. Depois "Registrar retorno" com km e hora. Nenhum local é gravado.
- **Sigilo:** os registros da segurança só aparecem para a coordenação geral e para a própria equipe da segurança. A logística e a frota veem apenas que o veículo está "Em uso por Segurança", sem nome nem horário. O banco garante isso.
- **Página Segurança (coordenação geral):** saídas, retornos, tempo, km, por pessoa e exportação em CSV.
- **Cadastros › Equipe:** marque a área **Segurança** ou **Traslado** de cada pessoa. É assim que o celular dela mostra as telas certas.

## Atualização 69 · Registrar saída da segurança pelo computador
Não precisa rodar nada novo no Supabase (o script 36 precisa estar rodado).
- Na área **Segurança**, o botão **Registrar saída** abre o formulário: veículo, tipo, equipe, hora e km da saída. Se já voltou, marque "Já voltou" e informe hora e km do retorno no mesmo formulário.
- Saídas em aberto têm o botão **Registrar retorno** na própria linha.
- O sistema aceita registros de até 7 dias atrás.

## Atualização 70 · Funções da segurança
- Novas funções no cadastro da equipe: Líder de Seg. Externa, Segurança Externa, Líder de Seg. Interna, Seg. Interna, Líder de Bravo e Bravo.

## Atualização 71 · Lançar ordens de meses anteriores
- A coordenação pode informar horários de até 1 ano atrás (antes eram 7 dias). A equipe de campo continua com o limite de 7 dias.
- Nova OS (Logística e Traslado), passo "Quando e quem vai?": nova opção **Já foi feita · lançar depois**. Informe saída, fim, km (opcional), motorista e veículo. A OS entra direto como concluída, com o histórico marcado como "Lançada depois pela coordenação", e entra na eficiência do dia em que aconteceu.
- Segurança: o formulário de saída e retorno da coordenação também aceita datas antigas.
- Banco: rode `supabase/37_registros_antigos.sql` (a conferência deve dizer OK).

## Atualização 72 · Segurança na eficiência
- Cada saída e retorno da segurança conta como um serviço no Controle de Eficiência: missões, horas (da saída ao retorno), km e custo (equipe, combustível, óleo e pneus).
- Funcionários: nova coluna "Segurança". Custo por missão e o CSV trazem os serviços da segurança (sem endereços). Veículos: missões e km incluem a segurança.
- Por funcionário: os serviços da segurança aparecem na lista de cada pessoa.
- A área Segurança ganhou o atalho para o Controle de Eficiência. Os dados continuam visíveis só para a coordenação geral e a própria segurança.
- Não precisa rodar script novo.

## Atualização 73 · Custos da segurança
- Nova Gestão da Segurança (coordenação geral): custo no mês, saídas, mão de obra, uso do veículo (combustível, óleo e pneus), custo de cada saída, custo por veículo, mão de obra por pessoa, gráfico dos 12 meses, CSV, PDF e resumo para a gerência. Mesmo cálculo da logística.
- Página da Segurança: para a coordenação geral, mostra o custo no período, a mão de obra e o uso do veículo, com colunas de custo em cada saída e por pessoa (também no CSV).
- Não precisa rodar script novo.

## Atualização 74 · Opções em caixa suspensa
- As listas de opções que eram botões soltos agora abrem numa caixa suspensa, igual à do motorista e dos ajudantes: equipe da segurança (coordenação e celular), áreas onde trabalha, especialidades, dias da semana da OS repetida, carga, quem executa (interna ou terceiro) e o que falta (OS em espera).
- Onde dá para marcar várias, a caixa fica aberta até tocar em Pronto (ou fora dela). Onde é uma só, fecha ao escolher.
- As abas (Logística, Manutenção, situação da OS etc.) e o OK / Problema dos checklists continuam como botões.

## Atualização 75 · Abertura mais resistente
- Se o banco de dados demorar para responder na abertura, o sistema tenta de novo até 3 vezes antes de mostrar "Não foi possível abrir".
- Quando o problema é o banco (Supabase) sem resposta, a tela de erro diz isso, para a coordenação conferir o projeto no Supabase.

## Atualização 76 · Relatório em PDF montado por você
- Nova tela "Relatório em PDF" (menu e botão "Montar relatório em PDF" no Relatório mensal).
- Você escolhe: título, período (este mês, mês passado, 7/30/90 dias, este ano ou datas), áreas (Logística, Traslado, Manutenção, Frota e Segurança) e cada bloco que entra, em 5 grupos: Ordens, Prazos e tempos, Custos e eficiência, Equipe e Veículos. Tem modelos prontos (completo, só ordens, custos, equipe, veículos, resumo para a gerência) e campo de observações.
- Gráficos estilo dashboard: rosca, barras, colunas por período e por mês, quadros de números e tabelas. A prévia ao lado é o próprio PDF.
- Gerar PDF abre a impressão: escolha "Salvar como PDF" e deixe marcado "Gráficos de plano de fundo".
- Custos e mão de obra só aparecem para a coordenação geral. Segurança só para quem vê a segurança.
- As escolhas ficam guardadas no navegador para o próximo relatório.

## Atualização 77 · Valores sempre dentro dos cards
- O número de cada card (no relatório em PDF e nas telas do sistema) diminui de tamanho sozinho até caber, sem passar da margem. O valor do centro da rosca também se ajusta.

## Atualização 78 · Custo por km do veículo corrigido e automático
- O combustível de cada OS agora usa a média real dos abastecimentos (soma dos valores ÷ soma dos km dos lançamentos dos últimos 120 dias), e não um lançamento só.
- Lançamento de combustível com km que não bate com os litros (ex.: 1,7 km/l num carro de 12 km/l) fica marcado "km a conferir" na tela de Combustível e não entra no custo por km.
- Cadastro do veículo: novo quadro "Custo por km calculado", que atualiza sozinho com o km por litro, o óleo, os pneus e o preço médio do litro dos abastecimentos. O campo "Custo por km manual" pode ficar vazio.

## Atualização 79 · Devolução do veículo sempre aparece
- Corrigido: em alguns casos (por exemplo, depois de criar uma OS pelo celular), o sistema voltava para o fluxo antigo de rota e o botão "Devolvi o veículo" sumia depois da entrega. Agora a devolução sempre aparece.
- A tela de "OS concluída" mostra "Devolver o veículo" mesmo quando a OS não ficou ligada ao uso.
- Corrigido: editar uma OS de Traslado estando na área Logística (ou o contrário) podia tentar criar a OS de novo.
- Quando o veículo ainda tem um uso aberto de outro dia, a mensagem explica e pede para a coordenação registrar a devolução em Rotas › Arrumar.

## Atualização 80 · Relatório em PDF mais enxuto e organizado
- Relatório mais compacto (cerca de metade das páginas), com letras, cards e gráficos menores, sem perder a leitura.
- Blocos organizados por assunto, cada grupo com uma faixa de abertura (Ordens, Prazos e tempos, Custos e eficiência, Equipe, Veículos). Os cards de meia largura ficam em pares; a lista das ordens vai sempre no fim.
- Nenhum card é cortado entre uma folha e outra (inclusive no iPhone).
- Capa corrigida: o enfeite não cobre mais o título, e títulos longos quebram linha.
- No celular e no tablet, "Gerar PDF" abre o relatório numa aba própria, com o botão "Salvar PDF / Imprimir".

## Atualização 81 · Custo por km do veículo automático e completo
- O campo "Custo por km" do cadastro do veículo agora é preenchido sozinho (não precisa digitar). Ele soma: combustível (real pelos abastecimentos; sem abastecimento do veículo, usa o preço médio do litro da frota ÷ km por litro), óleo e filtro, pneus, revisão (valor da última revisão ÷ intervalo) e reparos e outros serviços (gastos dos últimos 12 meses ÷ km rodados).
- O custo das OS, das rotas e da segurança passa a incluir revisão e reparos por km. Na Gestão e na Eficiência aparece a linha "Revisão e reparos".

## Atualização 82 · Volta à base dentro da OS
- Na tela de desembarque/entrega, nova caixa "E depois?": "Voltar para a base (a volta entra nesta OS)" — já vem marcada — ou "Terminar aqui (vou seguir para outra OS)".
- Escolhendo voltar, a OS fica "Voltando para …" e só termina quando o motorista toca em "Cheguei · concluir a OS" com o km da chegada. O km e o tempo da volta entram na OS (não ficam como km fora da OS).
- Se o motorista começar outra OS direto, a anterior termina sozinha com o km de onde ele começou a próxima. Se devolver o veículo direto, a OS termina com o km da devolução.

## Atualização 83 · Fechamento do mês do combustível
- Regra única: combustível por km do mês = total lançado no mês ÷ km que o veículo rodou no mês (do km do painel do primeiro lançamento ao do último; sem o painel, pelo odômetro).
- Tela Combustível: novo quadro "Fechamento do mês" por veículo, com valor, litros, km rodados, km/l, combustível por km, quanto foi nas OS e quanto foi fora das OS, e a situação (mês fechado, falta lançar dias X a Y, km a conferir). Tem CSV.
- O custo de combustível de cada OS usa o valor por km do mês dela. Quando a última quinzena é lançada, as OS do mês são recalculadas sozinhas. Sem lançamento no mês ainda, usa o do mês anterior.
- Relatório em PDF: o bloco "Combustível por veículo" mostra o fechamento do mês.

## Atualização 84 · Conciliação automática do combustível
- Lançamento repetido (mesmo veículo, período, valor e litros) conta uma vez só, e aparece o botão "Apagar repetidos". Vários abastecimentos na mesma quinzena continuam valendo (não são mais tratados como erro).
- Km do mês calculado pelas leituras confiáveis do veículo: o sistema monta a sequência de leituras em que o km só sobe e nunca passa de 800 km por dia; um km digitado errado (para mais ou para menos) fica de fora sozinho. O km do painel lançado pela coordenação e as conferências valem mais que as leituras do dia a dia.
- Se as leituras cobrem só parte do período, o km é projetado e aparece como "estimado". Se não houver leitura, aparece "Informar km": basta digitar o km do painel no início e no fim do período e tudo é recalculado.
- Conferência do resultado: km por dia acima de 600, km por litro fora do normal ou R$ por km fora do normal ficam marcados e não entram no custo das OS até serem corrigidos.
- Aviso de lançamentos sem litros.

## Atualização 85 · Abastecimento registrado pela equipe no celular
- Novo botão "Abasteci" no celular (motorista, traslado e segurança): veículo (todos os ativos, inclusive particulares), km do painel, litros, valor, combustível, foto do cupom (obrigatória), hora e posto. Mostra o preço do litro na hora e confere km e valores.
- Cada abastecimento vira uma leitura exata do km, o que deixa o fechamento do mês certo mesmo nos veículos sem rastreador.
- A coordenação vê os cupons na tela Combustível (com quem lançou e a foto). Cupom dentro de uma quinzena já lançada serve de conferência e não soma de novo; se a soma dos cupons não bater com a quinzena, aparece o aviso.
- A equipe vê e pode apagar (em até 24 h) só os próprios lançamentos.
- Banco: rode `supabase/38_abastecimento_campo.sql` (a conferência deve dizer OK nas 3 linhas).

## Atualização 86 · Integração com a Cobli
- Os veículos que estão na Cobli (ligados pela placa) passam a ter o km do rastreador no fim de cada dia e as transações de combustível importadas sozinhas. O fechamento do mês usa esse km (fonte "Cobli (rastreador)") e ele vale mais que qualquer outra leitura.
- Quadro "Cobli" na tela Combustível: situação, última sincronização, veículos ligados, placas sem par, "Sincronizar agora" e "Buscar desde 01/…". Sincroniza sozinho a cada 6 horas quando a coordenação abre o sistema.
- Abastecimento que já foi lançado pela equipe no celular não é importado de novo.
- Passo a passo em `COBLI.md`: rodar `supabase/39_cobli.sql`, cadastrar o segredo `COBLI_API_KEY` e publicar a função `supabase/functions/cobli-sync`.

## Atualização 87 · Cobli: km pela distância de cada dia
- O odômetro da Cobli só responde quando está calibrado lá (erro "Active checkpoint not found"). Agora a função busca a distância que o rastreador mediu em cada dia, para a frota toda (relatório por veículo da Cobli; se não houver, pelos trajetos), e o fechamento soma esses dias.
- O odômetro continua sendo lido quando estiver calibrado; sem calibragem aparece só um aviso.
- Lançamento de combustível com km do painel incoerente (mais de 600 km por dia) não é mais usado: vale o km da Cobli ou das leituras confiáveis.
- Republique a função `cobli-sync` (Edge Functions → cobli-sync → Code → colar o novo `index.ts` → Deploy).

## Atualização 88 · Combustível dos veículos da Cobli vem só da Cobli
- Corrigido: a Cobli aceita no máximo 200 transações de combustível por página (erro 400 "Page size must be less than or equal to 200").
- Veículo ligado à Cobli: no mês em que a Cobli tiver abastecimento dele, os lançamentos manuais (coordenação ou planilha) desse veículo não entram mais na conta, para não contar em dobro. No quadro Cobli aparece o botão para apagar esses lançamentos.
- Ao lançar combustível à mão num veículo da Cobli, o sistema avisa antes de salvar. Os veículos fora da Cobli continuam com o lançamento manual normal.
- Republique a função `cobli-sync`.

## Atualização 89 · Cobli: ajustes
- "Nenhuma transação no período" (404 da Cobli) não aparece mais como erro.
- O botão "Buscar desde 01/…" do quadro Cobli ficou em destaque e mostra que pode levar 1 minuto.
- Republique a função `cobli-sync`.

## Atualização 90 · Cobli em partes e lixeira do combustível
- Corrigido o erro 546 (a função da Cobli passava do limite de tempo do Supabase). Agora "Buscar desde" busca de 2 em 2 dias, mostrando o andamento, e tenta dia a dia se uma parte falhar. "Sincronizar agora" busca os 3 últimos dias, um de cada vez.
- Lixeira: todo lançamento de combustível apagado fica guardado por 90 dias e pode ser restaurado na tela Combustível ("Apagados recentemente" › Restaurar).
- Banco: rode `supabase/40_lixeira_combustivel.sql`. Republique a função `cobli-sync`.

## Atualização 91 · Cobli: explorar o que a API oferece
- No quadro Cobli › Diagnóstico, novo botão "Explorar o que a Cobli oferece": consulta veículos, dispositivos, posição atual, distância por veículo, trajetos, transações e gastos de combustível e relatório de custos, e mostra o formato de cada resposta, com botão "Copiar o resultado". É a base para montar o monitoramento, os trajetos e o combustível da Cobli.
- Republique a função `cobli-sync`.

## Atualização 92 · Cobli completa: km, combustível e monitoramento
- **Km rodado por dia**: agora vem do relatório diário da Cobli (uma consulta traz todos os dias de todos os veículos). Antes a resposta não era lida e o sistema gravava 0 km. Dia sem dado não grava nada.
- **Combustível da Cobli**: lidos data (`transaction_time`), litros, valor, km do painel, posto e motorista. Antes não gravava por causa do índice do código externo (corrigido no script 41).
- **Nova tela Frota › Monitoramento** (no menu: "Mapa"): mapa com a posição de cada veículo com rastreador (em movimento, ligado parado, desligado, sem sinal), atualizando a cada minuto. Toque num veículo para ver as **viagens do dia**: horário, km, tempo dirigindo, motorista, saída e chegada no Google Maps e o desenho no mapa. Pode escolher outro dia.
- "Buscar desde 01/…" busca de 10 em 10 dias. "Sincronizar agora" faz uma consulta só.
- O mapa usa o Leaflet (pasta `assets/leaflet`, licença BSD) e o mapa do OpenStreetMap.
- Banco: rode `supabase/41_cobli_ajuste.sql`. Republique a função `cobli-sync`. Depois, em Combustível › Cobli, toque em **Buscar desde 01/…**.

## Atualização 93 · Mapa e Cobli: correções
- Mapa: se a pasta `assets/leaflet` não estiver no site, o mapa é carregado da cópia pública do Leaflet (unpkg/jsdelivr).
- O sistema lia no máximo 1000 linhas de cada tabela (limite do Supabase). Agora lê em páginas; os km da Cobli e os abastecimentos antigos não ficam mais de fora.
- Combustível: o card "Km rodados" soma o km medido pela Cobli em cada dia mais o km dos outros veículos.
- Quadro Cobli mostra o que já está gravado no sistema (dias de km, km total, abastecimentos e valor) e quantos abastecimentos a Cobli tinha no período.
- Se ainda não tiver o mês anterior, a coordenação busca sozinha desde o dia 1º do mês anterior ao abrir o sistema.
- Republique a função `cobli-sync`.

## Atualização 94 · Combustível da Cobli grava sem depender do índice
- A função `cobli-sync` agora confere pelo código da Cobli o que já está gravado e insere só os abastecimentos novos (não depende mais do script 41 para gravar).
- "Buscar desde" mostra no quadro Cobli o resultado da busca inteira: leituras de km, quantos abastecimentos a Cobli tinha, quantos foram gravados, quantos já estavam e os erros, se houver.
- Fechamento do mês: veículo da Cobli sem combustível no mês aparece com o km medido pelo rastreador e o aviso "Falta o combustível do mês".
- Republique a função `cobli-sync`.

## Atualização 95 · Combustível da Cobli: sempre do mês anterior até hoje
- Toda sincronização (inclusive "Sincronizar agora" e a automática) busca os abastecimentos da Cobli do dia 1º do mês anterior até hoje. Os que já estão gravados não entram de novo.
- Se a Cobli não devolver nada com o filtro de datas, a função busca sem filtro e separa as datas ela mesma.
- Republique a função `cobli-sync`.

## Atualização 96 · Combustível da Cobli: várias formas de consulta
- A função tenta 5 formas de pedir os abastecimentos à Cobli (a mesma do "Explorar", que trouxe abastecimentos, é a 2ª) e usa a primeira que devolver dados. As datas são conferidas no próprio sistema.
- Se nenhuma trouxer nada, o quadro Cobli mostra exatamente o que a Cobli respondeu em cada tentativa.
- Republique a função `cobli-sync`.

## Atualização 97 · Combustível da Cobli: entra tudo o que a Cobli devolve
- A 2ª forma de consulta (a do "Explorar") trouxe 51 abastecimentos, mas o sistema descartava os que estavam fora de 01/11 até hoje. Agora entra tudo o que a Cobli devolveu no período pedido a ela (cerca de 2 meses), cada um no dia em que foi abastecido.
- O quadro Cobli mostra de que data a que data são os abastecimentos que a Cobli devolveu.
- Republique a função `cobli-sync`.

## Atualização 98 · Combustível da Cobli semana a semana
- A Cobli devolve no máximo cerca de 50 abastecimentos por consulta. Por isso só chegavam os de 01/10 a 18/10. Agora a função pede de 7 em 7 dias, dos últimos 2 meses até hoje, virando a página até não vir nada novo.
- O quadro Cobli mostra quantos abastecimentos vieram em cada semana.
- Republique a função `cobli-sync`.

## Atualização 99 · Teste do combustível da Cobli
- Quadro Cobli › Diagnóstico › "Testar busca de combustível": faz 11 consultas diferentes à Cobli (períodos, páginas, limite, fuso, placa) e mostra para cada uma o status, quantos abastecimentos, de que data a que data e a paginação que a Cobli devolveu.
- A busca semana a semana passa a mostrar o status e a resposta da Cobli em cada semana.
- Republique a função `cobli-sync`.

## Atualização 100 · Combustível da Cobli: junção de consultas
- Teste de 03/12: com página grande a Cobli só devolve os abastecimentos mais antigos (até 22/10); com página de 3 ela devolveu um de 27/11. Períodos de 30 e 7 dias voltam "não encontrado".
- A sincronização agora junta 16 consultas (períodos de 90, 62, 30 e 7 dias x páginas de 200, 50, 10 e 3), segue a "próxima página" que a Cobli indica e grava cada abastecimento uma vez só.
- O quadro mostra, para cada consulta, quantos abastecimentos novos trouxe e de que datas.
- "Buscar desde" só busca o combustível na última parte (as outras buscam só km), para não estourar o tempo.
- O teste de combustível ganhou consultas com páginas de 3, 10 e 50.
- Republique a função `cobli-sync`.

## Atualização 101 · Mapa mais limpo
- Opção **Satélite** (Esri). A escolha fica guardada no aparelho.
- Marcadores novos: círculo com carro na cor da situação, seta do rumo e pulso quando está andando, e etiqueta com o nome.
- Cartão ao passar o mouse, botões de zoom e "Centralizar", legenda sobre o mapa.
- Viagens: linhas com contorno branco, números clicáveis (clicar de novo volta a mostrar todas).

## Atualização 102 · Fundo do mapa sem chave
- O fundo da CARTO passou a exigir chave ("API KEY REQUIRED"). O mapa voltou a usar o OpenStreetMap, com as cores suavizadas para ficar mais limpo (e escurecido no tema escuro).
- Se o satélite não carregar, o mapa volta sozinho para o fundo normal.

## Atualização 103 · Veículo fica com quem pegou
- **Segurança**: a saída agora tem o mesmo checklist da logística (pneus, combustível, limpeza, luzes, avarias, documentos). Problema exige foto e vira OS da frota.
- **Devolução** (logística e segurança): a pessoa marca "Tudo certo" ou "Tem problema" e escreve o que aconteceu. Problema vira OS da frota na hora.
- **Um veículo por pessoa**: quem está com um veículo não consegue pegar outro sem devolver (no app e no banco). Continua valendo: ninguém pega um veículo que está com outra pessoa.
- **Monitoramento**: mostra com quem cada veículo está pelo sistema ("Com Fulano desde 07:10"), avisa quando um veículo está ligado sem ninguém registrado, e em cada viagem mostra quem estava com o veículo naquele horário.
- Banco: rode `supabase/42_veiculo_com_pessoa.sql`.

## Atualização 104 · Rodapé sem número de versão
- O número da versão saiu do rodapé e da tela de entrada. Para conferir a versão publicada: botão **Diagnóstico** › linha "Versão do app".

## Atualização 105 · Painel TV em tela inteira
- Aberto pelo menu ("Painel TV"), o painel agora ocupa a tela inteira: some o menu do site, o rodapé e o botão Diagnóstico. "Sair da TV" volta para os chamados.
- Botão **Tela cheia** no cabeçalho do painel (esconde também a barra do navegador). Na TV, toque uma vez depois de abrir.

## Atualização 106 · Conferência lançada no veículo errado
- Em "Corrigir o km de um dia", cada conferência ganhou dois botões: **É de outro veículo** (move a conferência, com km, horário e checklist, para o veículo certo) e **Apagar esta conferência** (vai para "Apagados recentemente" por 90 dias). Os dois pedem motivo e recalculam o km atual dos veículos.
- Corrigir o km de uma conferência dava "Cannot coerce the result to a single JSON object" porque o banco não deixava alterar conferências. Agora passa pela função `corrigir_conferencia`, que registra quem corrigiu, o valor antigo e o motivo.
- Banco: rode `supabase/43_corrigir_conferencia.sql` (precisa dos scripts 33 e 40).

## Atualização 107 · Letreiro da TV
- O letreiro "Agora" entra pela direita, atravessa a faixa, some à esquerda e volta a entrar pela direita (antes começava no meio e repetia o texto duas vezes).

## Atualização 108 · Tipos de saída da segurança
- Novos tipos: **Demandas Escritório** e **Rondas**.
- "Segurança" passa a se chamar **Segurança / acompanhamento da diretoria ou família**. As saídas antigas registradas como "Segurança" aparecem com o nome novo (nada é alterado no banco).

## Atualização 109 · Período da Segurança
- Página Segurança: o período ganhou **Este mês**, **Mês anterior** e **Escolher as datas** (De / Até). Os cards, a tabela e o CSV seguem o período escolhido.

## Atualização 110 · Relatório em PDF: gastos da frota
- Nova seção **Gastos da frota** (grupo Veículos): por veículo, combustível, manutenção (OS da frota concluídas), revisões, troca de óleo, outros serviços e lavagens, com total, km e custo por km; rosca da composição e barras por veículo.
- Entra nos modelos "Veículos e frota", "Custos e eficiência" e "Resumo para a gerência", e é marcada sozinha para quem já usava as seções de veículos ou de custos. Só a administração vê (como as outras seções de custo).

## Atualização 111 · Custo total só no início do relatório
- O relatório em PDF abre com o quadro **Custo total do período**: custo das ordens e gastos da frota lado a lado (não são somados, porque o custo das ordens já inclui o uso do veículo).
- As seções não repetem mais o total: "Resumo de custos" ficou com custo médio e composição; "Gastos da frota" perdeu o card de total, o total no centro da rosca e a linha Total da tabela (o total de cada veículo continua).

## Atualização 112 · Plantão do motorista de traslado
- **Cadastro**: em Cadastros › Usuários, acesso "Equipe de campo" ganhou o campo **Trabalha em** › "Só traslado (motorista do traslado)". Em Cadastros › Equipe, basta marcar só a área Traslado.
- **No celular do motorista do traslado** (só área Traslado): a tela inicial vira o **Plantão**.
  - **Começar o plantão**: veículo, checklist e km do painel (é a retirada do veículo).
  - **Novo cliente**: nome, onde buscar (local da lista ou endereço) e para onde levar. O endereço é procurado enquanto ele digita (OpenStreetMap) e abre no **Waze** já com o ponto certo.
  - O traslado começa no toque em "Começar o traslado" e termina no toque em **Entreguei o cliente**, com o horário do celular. Não pede km por cliente.
  - **Encerrar o plantão**: km do painel e "Como o veículo está voltando?". O km do plantão é a diferença entre o começo e o fim.
- Os traslados marcados pela coordenação continuam aparecendo na lista, como antes.

## Atualização 113 · Várias paradas e endereços salvos
- **Nova OS no caminho** (logística) e **Novo traslado** (plantão do traslado): agora dá para incluir **várias paradas**. Cada parada é Retirada/Entrega (ou Embarque/Desembarque), com local da lista ou endereço digitado; "Adicionar parada" e × para tirar.
- **Traslado com mais de um cliente**: "Mais um cliente"; em cada parada dá para dizer quem embarca ou desce ali. O Waze abre para cada parada.
- **Endereços dos clientes ficam salvos**: ao escrever o nome de um cliente que já foi levado, aparecem os endereços já usados com ele (um toque preenche). Se for outro endereço, é só digitar. O nome também é sugerido enquanto digita.
- Banco: rode `supabase/44_varias_paradas_enderecos.sql`.

## Atualização 114 · Equipe de campo da manutenção
- Quem tem acesso "Equipe de campo" e trabalha **só na manutenção** (Cadastros › Equipe com a área Manutenção, ou Usuários › Trabalha em: Manutenção) agora abre o app direto em **Ordens da manutenção**: todas as OS abertas da manutenção, com iniciar, pausar e finalizar, igual ao "Celular da manutenção". Antes caía na tela da logística.
- Banco: rode `supabase/45_campo_manutencao.sql` (libera a leitura das OS da manutenção e as ações para essa equipe).

## Atualização 115 · Manutenção: quem faz, abrir OS no celular e cancelamento pelo solicitante
- **Quem está fazendo**: a lista mostra todos os funcionários da manutenção, de qualquer especialidade (área Manutenção, especialidade marcada ou função de manutenção: eletricista, encanador, pintor…). Cadastros que são nome de equipe ("Manutenção geral", "Equipe …") não aparecem. Em "Mais alguém" dá para marcar quantas pessoas forem.
- **Abrir OS agora** (celular da manutenção): para algo urgente sem gestor. O que está sendo feito, onde, quem pediu, tipo de serviço, urgência, foto e quem está fazendo. A OS já começa no horário do celular e termina quando a equipe finaliza (com o que foi feito e foto).
- **Quem pediu cancela o próprio chamado** enquanto não começou (aberto ou agendado), sempre escrevendo por que o serviço não vai ser feito.
- Banco: rode `supabase/46_manutencao_campo_os.sql`.

## Atualização 116 · Celular da manutenção: layout que se ajusta à tela
- Textos dos cartões se ajustam à largura do aparelho (fonte proporcional à tela) e nunca saem do cartão. O título aparece inteiro até 3 linhas e termina com "…" (antes era cortado no meio da palavra). Na tela da OS o título aparece completo.
- Botão "Abrir OS agora" centralizado, com a explicação dentro do botão. Abas "A fazer / Em execução / Finalizadas" com os números alinhados.
- Conferido em telas de 320, 360 e 412 px de largura.
