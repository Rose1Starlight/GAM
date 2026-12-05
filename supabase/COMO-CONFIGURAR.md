# Campanhas online — como configurar (≈ 15 minutos, grátis)

O site continua funcionando offline como sempre. Estes passos só ligam a aba **🏰 Campanhas**.

## 1. Criar o projeto no Supabase
1. Crie uma conta em <https://supabase.com> e clique em **New project** (plano Free).
2. Anote a senha do banco (você não vai precisar dela no site) e espere o projeto ficar pronto.

## 2. Criar as tabelas e as regras de permissão
1. No painel: **SQL Editor → New query**.
2. Abra `supabase/schema.sql`, copie **tudo**, cole e clique em **Run**.
3. Deve aparecer "Success". Pode rodar de novo sem problema (é idempotente).

## 3. Ligar o site ao projeto
1. No painel: **Project Settings → API** (ou *Connect*).
2. Copie a **Project URL** e a chave **anon / publishable**.
3. Cole em `js/config-nuvem.js`:
   ```js
   window.NUVEM_CFG={ url:'https://SEU-PROJETO.supabase.co', key:'sua-chave-anon' };
   ```
   A chave *anon* é pública por natureza; quem protege os dados são as regras do `schema.sql`.
   **Nunca** use a `service_role` no site.

## 4. Login por e-mail
- **Authentication → Providers → Email** já vem ativo.
- Para testar rápido, desligue **Confirm email** (Authentication → Sign In / Providers → Email). Se deixar ligado, cada jogador precisa clicar no link que chega no e-mail antes do primeiro login (o app avisa).
- Esqueceu a senha? Por enquanto: Authentication → Users → ⋯ → *Send password recovery* ou *Reset password*.

## 5. Publicar o site (para os jogadores acessarem)
Qualquer hospedagem estática serve: **GitHub Pages**, **Netlify** (arraste a pasta), **Cloudflare Pages**, **Vercel**.
Depois, em **Authentication → URL Configuration**, ponha o endereço do site em *Site URL*.
Abrir o `index.html` direto do computador também funciona para você testar sozinho.

## Como usar
**Mestre:** aba Campanhas → criar conta → *Criar campanha* → passe o código de convite aos jogadores.
**Jogador:** criar conta → *Entrar com código* → *Nova ficha* (ou *Enviar ficha local*, que copia uma ficha da aba Fichas).

### Quem vê e edita o quê
| Quem | Ficha própria | Fichas de outros PCs | NPCs |
|---|---|---|---|
| Mestre | tudo | tudo | tudo |
| Jogador | vê e edita | só se a regra geral ou uma exceção liberar | só se a regra geral ou uma exceção liberar |

- **Permissões gerais** (mestre, na tela da campanha): ver/editar PCs de outros jogadores; ver/editar NPCs.
- **Exceções individuais** (botão 🔑 da ficha): por jogador, *Padrão / Pode ver / Pode ver e editar / Bloqueado*. A exceção **vence** a regra geral — dá para liberar só um jogador, ou esconder uma ficha de um jogador específico mesmo com a regra geral ligada.
- No 🔑 o mestre também troca o **dono** da ficha e converte PC ↔ NPC.
- Ficha somente leitura: campos travados, botões que alteram bloqueados e o servidor recusa qualquer gravação.

## Como funciona por dentro (resumo)
- Cada ficha é uma linha em `characters` (JSON inteiro em `data`), ligada a uma campanha.
- As permissões são **RLS** no Postgres (`char_perm` em `schema.sql`) — o servidor decide, não o navegador.
- Salva sozinho ~1 s depois da última alteração. Se duas pessoas editarem a mesma ficha ao mesmo tempo, o app detecta (coluna `rev`), recarrega a versão mais nova e avisa.
- Mudanças chegam em tempo real (Supabase Realtime); há também uma atualização a cada 30 s como reserva.
- Fichas de campanha **não** ficam no `localStorage` nem entram no "Exportar todas". Para ter uma cópia sua: abra a ficha e use **⬇ Copiar para minhas fichas**.

## Limites e cuidados
- Plano Free: projetos sem uso por ~1 semana são pausados (um clique no painel reativa). Faça backup exportando fichas importantes.
- Qualquer membro consegue ver o código de convite; o mestre pode **Gerar outro** ou desmarcar *aceitando jogadores novos*.
- O mestre enxerga todas as fichas, incluindo biografia e notas. Não há (ainda) campo secreto "só do mestre" dentro da ficha de um jogador.
- Imagens de retrato enviadas do computador (até 720 px) vão dentro da ficha; prefira link de imagem se a ficha ficar pesada.
