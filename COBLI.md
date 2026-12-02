# Integração com a Cobli

O sistema busca na Cobli, para os veículos que estão lá (ligados pela **placa**):
- o **km rodado em cada dia** (medido pelo rastreador);
- os **abastecimentos** lançados na Cobli (data, litros, valor, km do painel, posto e motorista);
- a **posição atual** de cada veículo e as **viagens de cada dia** (tela Frota › Monitoramento).

Os veículos que não estão na Cobli (família, particulares) continuam com o km da equipe (retirada, devolução, OS, saídas da segurança e o botão "Abasteci").

## 1. Banco
No Supabase, **SQL Editor → New query**, cole `supabase/39_cobli.sql` e clique em **Run**. As 3 linhas devem dizer **OK**. Depois rode `notify pgrst, 'reload schema';`.
Em seguida rode também `supabase/41_cobli_ajuste.sql` (a linha deve dizer **OK**).

## 2. Chave da Cobli (só no Supabase)
1. No painel da Cobli: **Integrações → APIs → Criar chave de API**. Copie a chave.
2. No Supabase: **Edge Functions → Secrets → Add new secret**.
   - Name: `COBLI_API_KEY`
   - Value: a chave da Cobli
3. Clique em **Save**.

Nunca coloque essa chave no `config.js`, no GitHub nem em mensagens.

## 3. Publicar a função
1. No Supabase: **Edge Functions → Deploy a new function → Via Editor**.
2. Nome da função: `cobli-sync` (exatamente assim).
3. Apague o exemplo e cole todo o conteúdo de `supabase/functions/cobli-sync/index.ts`.
4. Clique em **Deploy function**.

## 4. Primeira busca
No sistema, área **Frota → Combustível**, quadro **Cobli**:
- **Buscar desde 01/…**: traz o km e o combustível do mês anterior e do atual (use uma vez).
- **Sincronizar agora**: traz os últimos 3 dias. O sistema também faz isso sozinho a cada 6 horas, quando a coordenação abre o sistema.

Se aparecer "Placas da Cobli sem veículo igual no cadastro", corrija a placa no cadastro do veículo para ficar igual à da Cobli.

## 5. Monitoramento
Área **Frota → Monitoramento** (no menu aparece como **Mapa**). Mostra no mapa onde está cada veículo com rastreador e atualiza a cada minuto. Toque num veículo (no mapa ou na lista) para ver as viagens do dia; escolha outro dia no campo **Dia**.
Só aparecem os veículos com rastreador da Cobli e com a placa igual no cadastro.
