# Guia de Arton para Multiversos

Abra `index.html` no navegador (não precisa de servidor). Os dados ficam salvos no próprio navegador (localStorage).

## 📘 Livro Básico mesclado ao Jogo do Ano
- O **Livro Básico** deixou de existir como livro separado: seus 177 itens da loja (armas, armaduras, equipamentos, alquímicos, serviços, animais, veículos etc.) agora fazem parte do **Tormenta20 — Jogo do Ano**, junto dos 249 itens que já eram dele (total de 426 itens no livro).
- No Mercado, o filtro de livros e o selo de cada item mostram só **Jogo do Ano**. Nenhum item tinha o mesmo nome e categoria nos dois livros, então nada foi duplicado ou perdido.
- Carrinhos já salvos continuam valendo: as chaves antigas `B|…` são convertidas para `J|…` ao abrir o site.
- Os itens vindos do Livro Básico têm o campo `lp:1` em `js/data/items.js`: as páginas deles ainda seguem a paginação antiga, então o botão de abrir o PDF numa página específica não aparece para eles (a descrição continua na ficha do item).
- No catálogo (poderes, magias, classes etc.) e no Compêndio já era tudo “Jogo do Ano”; o filtro de livro só tem essa opção, e as fontes “Tormenta 20 Básico - Edição do Ano” já eram contadas nela.

## 📜 Mitos de Arton (pacote opcional — `mitos/`, `js/mitos.js`)
- **Aba ⚖️ Regras → “Usar Mitos de Arton”:** interruptor no topo. Ligado, o site carrega `mitos/mitos-de-arton.js` e acrescenta ao catálogo 37 raças, 26 classes (8 novas + 18 variantes), 26 origens e cerca de 1.200 poderes e habilidades (raças modulares, extras, variantes, golens, poderes de classe, gerais, da Tormenta, raciais e de grupo); desligado, tudo some. A escolha fica salva (`arton_mitos_v1`) e o pacote é recarregado ao abrir o site.
- Os dados ficam **numa pasta separada** (`mitos/`), pensada para ir depois para outro repositório: no cartão, “Onde está o arquivo?” permite trocar o endereço (GitHub Pages ou jsDelivr). Veja `mitos/LEIAME.md`.
- Compêndio: novo livro **Mitos de Arton** no filtro de Poderes; em Raças, Classes e Origens, busque “Mitos de Arton”. Cartões de raça e de classe mostram quadros laterais (campo `x`); os de classe também têm tabela de níveis e história.
- Fichas já salvas não mudam; o carregamento funciona abrindo o `index.html` direto (sem servidor).

## 🏰 Campanhas online (opcional — `js/nuvem.js`, `css/nuvem.css`, `js/config-nuvem.js`, `supabase/`)
- **Aba 🏰 Campanhas:** o mestre cria campanhas e convida jogadores por código; fichas de PCs e NPCs ficam online, com salvamento automático e atualização em tempo real.
- **Permissões:** gerais da campanha (ver/editar PCs e NPCs) + exceções individuais por ficha e por jogador (Padrão / Ver / Ver e editar / Bloqueado). Jogador sempre edita a própria ficha; só o mestre mexe em permissões, dono e tipo (PC/NPC). Tudo é aplicado no servidor (RLS).
- **Configuração:** `supabase/COMO-CONFIGURAR.md` (≈15 min, Supabase gratuito). Sem configurar, o site funciona offline como sempre.
- Fichas de campanha não vão para o `localStorage` nem para o “Exportar todas”; “⬇ Copiar para minhas fichas” gera uma cópia local.
- Arquivos existentes ajustados: `index.html` (aba, scripts), `js/fichas/base.js` (`NVMETA`, `saveNow`), `js/fichas/pastas.js` e `js/fichas/render.js` (só fichas locais na lateral), `js/fichas/acoes.js`, `js/mercado.js`, `js/init.js`.

## 🎲 Rolagens, RD e macros (`js/fichas/macros.js`, `css/macros.css`)
- **Atributos extras na perícia:** o botão **＋** ao lado do atributo de cada perícia deixa somar outros atributos ao total (ex.: Atletismo = For + Des). Aparece como **+N** quando ativo. Vale também para ataques que usam a perícia.
- **RD na ficha:** novo bloco em *Recursos* com RD base e campo livre para RD específicas. Efeitos com alvo **RD** (aba Efeitos) somam no total. No botão **Dano** de PV, marque **−RD** para descontar a RD automaticamente.
- **Vantagem/desvantagem:** barra *Rolagem de d20* (Normal/Vantagem/Desvantagem) nas abas Principal, Calculadoras e Macros; **Shift+clique** = vantagem, **Alt/Ctrl+clique** = desvantagem. Vale para atributos, perícias, ataques, calculadora de arma e macros. O modo escolhido fica salvo.
- **🎲 Macros (nova aba):** crie rolagens com nome, grupo, descrição e fórmula. Use `@` para puxar valores da ficha (`@for`, `@perc`, `@luta`, `@nivel`, `@cd`, `@rd`…) e `;` ou linhas para várias rolagens (`Ataque: 1d20+@luta ; Dano: 1d8+@for`). Cada macro pode forçar vantagem/desvantagem e ter margem de crítico própria. Há busca, exemplos prontos, duplicar, desfazer ao remover, exportar/importar e copiar de outra ficha. Ficam salvas na ficha (`f.macros`).

## ⚙️ Automação (`js/fichas/automacao.js`)
- **Aba ⚙️ Automação:** dê efeitos a qualquer **poder, magia ou item** da ficha. Enquanto a fonte estiver ligada (armas/armaduras/escudos: equipados), os efeitos somam sozinhos em PV, PM, atributos, Defesa, RD, deslocamento, perícias, ataque, dano, CD, resistências e carga.
- Valor é número ou **fórmula**: `@nivel`, `@meio`, `@treino`, `@for`…`@car` (atributos base, sem efeitos), com `+ − * /` (ex.: `@nivel/2`, `@car*2`). Há modelos prontos em “＋ Efeito…”.
- O painel da direita mostra o **total por alvo** e de onde vem cada parte. Atalho **⚙️ Automação** nos cartões de poderes/magias e **⚙️** nos itens do inventário.
- Dados em `o.au` / `o.on` de cada poder, magia ou item (vão no Exportar/Importar). A aba 🧪 Efeitos continua para bônus temporários manuais.

## 🙏 Deuses menores e devoções múltiplas (`js/data/deuses-menores.js`)
- **60 deuses menores** do *Guia de Deuses Menores* entram no catálogo com seus **poderes concedidos** (tipo “Poderes concedidos”, origem = nome do deus). Aparecem no catálogo da ficha e no Compêndio (novo livro **Deuses Menores** no filtro).
- **Campo Divindade da ficha:** agora é uma lista com **Panteão** (sem deus específico), **Deuses maiores**, **Deuses menores** e “✎ Outra (digitar)…”. O botão **＋** no canto adiciona outra devoção; **✕** remove. Fichas antigas continuam valendo (os nomes ficam em `f.div`, separados por vírgula).
- A lista usada pela ficha está em `window.DEUSES_LISTA`, no mesmo arquivo.

## 🔎 Poderes concedidos por deus e filtros com vários valores
- Os poderes concedidos do catálogo base agora usam o **nome do deus** no campo de origem (ex.: Allihanna, Lena, Thwor), conforme a Tabela 1-20 do livro, em vez do conceito (Natureza, Vida, Goblinóides…).
- Valores com mais de um item (ex.: "Lena, Thyatis", "Anão, Hobgoblin") são **separados nos filtros**: escolher Lena mostra também os poderes marcados "Lena, Thyatis"; vale para deuses e para raças (inclui "Suraggel (Aggelus)" em Suraggel e "Qareen da Luz" em Qareen).
- Código: `sToks` / `sTem` / `sOpcoes` em `js/fichas/base.js`; usados no catálogo da ficha (`js/fichas/render.js`) e no Compêndio (`js/compendio.js`). Dados em `js/data/catalogo.js`.

## Estrutura
- `index.html` — página única, carrega os CSS e JS abaixo.
- `css/` — `base`, `navegacao-carrinho`, `fichas`, `modal`, `calc`, **`pastas`** (lateral de fichas) e **`compendio`** (aba de pesquisa).
- `js/data/` — `items.js` (loja), `catalogo.js` (poderes, magias, classes, raças, origens), **`parceiros.js`** (parceiros de Ameaças de Arton) e **`parceiros-jda.js`** (parceiros e regras do Jogo do Ano).
- `js/mercado.js` — loja, carrinho e navegação entre as abas.
- `js/fichas/` — `base`, `render`, `acoes`, `retrato`, `calc` e **`pastas.js`** (lateral com pastas).
- **`js/compendio.js`** — aba Compêndio.
- **`js/mitos.js`** — carrega/descarrega o pacote Mitos de Arton (cartão na aba Regras).
- `js/init.js` — inicialização (a ordem dos scripts no `index.html` importa).

## Novidades desta versão
- **Novo nome:** *Guia de Arton para Multiversos* (antes Mercado de Arton). As fichas e o carrinho já salvos continuam funcionando.
- **Fichas na lateral:** lista fixa à esquerda, com **pastas e subpastas**.
  - Arraste uma ficha para uma pasta, para outra posição da lista ou para a faixa “Solte aqui para tirar da pasta”.
  - Arraste pastas para dentro de outras pastas (o topo da pasta coloca antes dela; não deixa criar ciclos).
  - Sem mouse (celular): o botão **⇄** de cada ficha e o **⋯** de cada pasta abrem o menu “Mover para…”, renomear, excluir.
  - **＋** na pasta cria uma ficha já dentro dela. Excluir uma pasta não apaga nada: o conteúdo sobe um nível.
  - Campo “Filtrar fichas…” e botão **«** para recolher a lateral. Exportar/Importar “Todas” leva as pastas junto.
  - No carrinho, a ficha compradora aparece com o caminho da pasta.
- **Aba 📚 Compêndio** (ao lado de Mercado): pesquisa e filtros em **poderes, magias, classes, raças e origens**.
  - Busca por nome ou também pela descrição (ignora acentos, vários termos, realce dos termos).
  - Poderes: tipo, classe/origem/divindade, execução, custo, livro. Magias: círculo, espécie, escola, execução, alcance, duração, livro, PM máximo, “causa dano”, “tem aprimoramentos”. Classes: base/variante, PV, PM. Raças: bônus/penalidade de atributo.
  - Atalhos entre as seções (ex.: da classe para as habilidades dela) e botão **＋ Adicionar à ficha ativa**.
  - Atalho de teclado `/` foca a busca (Mercado e Compêndio).

## Parceiros de *Ameaças de Arton* (`js/data/parceiros.js`, `js/fichas/parceiros.js`, `css/parceiros.css`)
- **69 entradas** (Apêndice A, Tabela A-2, e as fichas das criaturas): montarias, parceiros especiais (adepto, ajudante, assassino, combatente, companheiro animal, fortão, guardião, perseguidor, vigilante), familiares e bestas de carga, cada um com os benefícios de **Iniciante, Veterano e Mestre**, o efeito como familiar (quando houver), observações e página do livro.
- **Compêndio → 🐾 Parceiros:** busca por nome ou efeito; filtros por tipo, subtipo especial e tamanho de montaria; ordenação por nome, tipo ou página; **＋ Adicionar à ficha ativa** e **Copiar texto**.
- **Ficha → aba 🐾 Parceiros:** agrupa por tipo; cada parceiro tem seletor de nível (destaca os benefícios ativos), apelido, anotações e **Remover**. Botões **＋ Do catálogo** (janela com busca e filtros) e **＋ Personalizado** (parceiro criado à mão). Salvo na ficha (`f.parc`), então vai junto no Exportar/Importar e nas fichas antigas aparece vazio.
- Observações: o platan aparece como Médio na Tabela A-2 e como Grande na ficha (p. 322); o app usa Grande e registra a nota. Mamute usa os benefícios do elefante; elementais do veneno médio e grande usam os do pequeno (como no livro).

## Parceiros do *Tormenta20 Jogo do Ano* (cap. 6, pp. 260–262 — `js/data/parceiros-jda.js`)
- **12 tipos de parceiro especial** com Iniciante/Veterano/Mestre: Adepto, Ajudante, Assassino, Atirador, Combatente, Destruidor, Fortão, Guardião, Magivocador, Médico, Perseguidor e Vigilante. Entram no catálogo como "Nome (tipo de parceiro)" e ganharam os subtipos atirador, destruidor, magivocador e médico nos filtros.
- **6 montarias:** Cavalo (e pôneis), Cão de caça, Lobo-das-cavernas (e lobos comuns), Grifo, Gorlogg e Trobo. Gorlogg e Trobo levam "(Jogo do Ano)" no nome para não se confundir com as versões de Ameaças de Arton.
- **Painel 📖 Regras de parceiros** (recolhível) na aba Parceiros da ficha e no topo do Compêndio → Parceiros: uso, regras gerais, montarias e combate montado, e a variante Parceiros Vulneráveis.
- A ficha mostra **N/limite** de parceiros pelo nível total (1 até o 4º, 2 do 5º ao 16º, 3 do 17º em diante); fica laranja se passar, mas não bloqueia nada.
- Compêndio → Parceiros: novo filtro de **livro** (Jogo do Ano / Ameaças de Arton).

## Conteúdo de *Heróis de Arton* (cap. 1) incluído no catálogo

- **Raças novas:** Duende, Eiradaan, Galokk, Meio-Elfo e Sátiro (bônus de atributo, habilidades como poderes raciais, resumo na ficha; o Galokk aplica tamanho Grande).
- **Classes:** Treinador (com melhor amigo, truques e mascotes) e 14 classes variantes — Alquimista, Atleta, Burguês, Duelista, Ermitão, Inovador, Machado de Pedra, Magimarcialista, Necromante, Santo, Seteiro, Usurpador, Vassalo e Ventanista. Aparecem no seletor como “Variante (Classe base)”; as habilidades ficam em *Poderes → Do catálogo → Habilidades de classe*.
- **Origens novas (30):** lista de sugestões no campo Origem da ficha, com benefício e itens; cada uma também existe como poder de origem.
- **Correções:** Introdução Calorosa, Lobo do Mar, Lorotas da Terra e do Mar, Onda de Sangue e Passo das Ondas (estavam fundidos/embaralhados), além de ~20 poderes que traziam texto de tabelas e rodapés misturado.
- `render.js` e `acoes.js` ganharam os detalhes de raça/origem na ficha; `catalogo.js` ganhou os campos `ori`, `v` (classe base) e `d`/`tam` nas raças.

## Conteúdo de *Deuses de Arton* (cap. 1, pp. 36–41 — `js/data/deuses.js`)
- **Suraggel variantes:** as 22 *Heranças* planares (Al-Gazara, Arbória, Chacina, Deathok, Drashantyr, Kundali, Magika, Nivenciuén, Odisseia, Ordine, Pelágia, Pyra, Ramknal, Serena, Skerry, Solaris, Sombria, Sora, Terápolis, Venomia, Vitalia e Werra) entram como poderes raciais de **Suraggel**, ao lado de Luz Sagrada e Sombras Profanas, que elas substituem.
- **Classe Frade:** PV 12 (+3/nível), 6 PM/nível, 4 perícias à escolha, sem proficiências. Habilidades de classe (Devoto Fiel, Erudição, Magias, Versiculário, Poder de Frade, Sacrários, Dádiva da Fé com Proteção Sagrada e Cólera Divina, Solo Santificado) e os **29 poderes de frade**, incluindo os 9 sacrários. Aparece no seletor de classes, e as habilidades ficam em *Poderes → Do catálogo*.
- Nomes com sufixo “(Frade)” (Devoto Fiel e Magias) evitam confusão com as habilidades do Clérigo. As regras de Sacrários e a nota sobre Dom da Ressurreição estão dentro das habilidades correspondentes.
- Os **poderes concedidos** de *Deuses de Arton* (pp. 42–47) já estavam no catálogo.
- Carregado depois de `atlas.js` e antes de `ordem.js`, para entrar na ordem alfabética.

## Origens regionais do *Atlas de Arton* (`js/data/atlas.js`)
- **66 origens** do apêndice “Origens Regionais” (pp. 470–479): benefício, itens, texto de ambientação e região, mais os quadros laterais (Alikunhá, Personagens Puristas, Encontrando-se Consigo Mesmo, Por um Punhado de Tibares e Tatuagem Mística) junto das origens a que se referem.
- Carregado depois de `catalogo.js`; acrescenta em `CATALOGO.ori` (sem duplicar nomes). *Amazona de Hippion* vale para Deheon **e** Namalkah.
- Compêndio → Origens: novos filtros **Região** e **Livro**, ordenação por região, busca também pela região, selo de fonte “Atlas de Arton p. N”.
- Ficha: as origens aparecem na lista do campo Origem e o resumo mostra a região e o quadro lateral, quando houver.
- Regras do apêndice: no lugar da origem comum, para nativos ou quem passou os anos formativos na região; se o benefício der treinamento em perícia que você já tem, escolha outra perícia de classe.

## Ajustes de ficha (retrato, armaduras e calculadoras)
- **Armadura sem proficiência:** a penalidade vale para *todas* as perícias e ataques; com proficiência, só para as marcadas “pda”. Proficiências (leves/pesadas/escudos) ficam no card de Defesa e na Biografia.
- **Aparência 1:1** acima das perícias: link, arquivo do computador, arrastar ou Ctrl+V.
- **Aba 🧮 Calculadoras:** dano de arma e magia + gasto de PM. Arquivos novos: `js/fichas/calc.js`, `js/fichas/retrato.js`, `css/calc.css`.

## Conteúdo de *Ameaças de Arton* incluído (`js/data/ameacas.js`)
Arquivo carregado depois de `items.js` e `catalogo.js`; acrescenta ao catálogo sem mexer nos arquivos grandes.
- **Raças jogáveis (40 entradas):** Meio-Orc, Orc, Tabrachi, Trog Anão, Ogro, Bugbear, Hobgoblin, Centauro, Gnoll, Kaijin, Kappa, Mashin, Nezumi, Minauro, Kobolds, Harpia, Ceratops, Pteros, Velocis, Voracis, Yidishan, Elfo-do-Mar, Nagah (macho/fêmea), Finntroll, Tengu, Kallyanach, Soterrado e as 12 heranças de Moreau (Coruja, Hiena, Raposa, Serpente, Búfalo, Coelho, Crocodilo, Gato, Leão, Lobo, Morcego, Urso).
- **Poderes raciais** de cada uma (inclui talentos do bando kobold, bênçãos kallyanach e maravilhas mecânicas mashin) e os **golens despertos** (chassis, fontes de energia, tamanho) como poderes raciais do Golem.
- **Poderes de montaria:** Adestrar Montaria, Combate Montado, Dois Como Um, Resistência Montada.
- **Magias:** Açoite Flamejante, Dardo Gélido, Invocar Fagulha Elemental, Jato Corrosivo, Katana Celestial, Momento de Tormenta, Transformação em Dragão + novos aprimoramentos de Conjurar Mortos-vivos.
- **Loja:** simbiontes de Aharadak (5), melhorias Multifuncional e Penetrante, materiais raros (Couraça de Kaiju, Couro de Bulette, Cristal de Sol, Pena de Kraken, Quitina Razza), recursos naturais (7) e Lancinante revisado. (Armas, armaduras, alquímicos, itens mágicos e artefatos do Bazar já estavam na loja.)
- Compêndio: novo filtro de livro “Ameaças de Arton”.

## ⚖️ Regras opcionais de *Heróis de Arton* (cap. 4, pp. 280–328 — `js/regras.js`, `css/regras.css`)
- **Aba ⚖️ Regras (topo do site):** interruptores para as 31 regras opcionais, cada uma com página e resumo da mecânica; **presets “Estilos de Jogo”** do livro (Tática, Épica, Velha Guarda) e “Desligar tudo”; seletor de **geração de atributos** (Heroica, Clássica, Épica, Valkaria, Khalmyr, Nimb, 5/10/15 pontos). Fica salvo no navegador (`arton_regras_v1`) e vale para todas as fichas. Desligar uma regra-mãe desliga as sub-opções.
- **Ferramentas que aparecem quando a regra está ligada:** rolador de **Efeitos Críticos** (Tabela 4-4 completa, com severidade cumulativa), rastreador de **Masmorra** (dado de encontro por barulho, segmentos de cena, acampamento), roladores de **Domínio** (impostos por nível e evento 1d%) e tabela de **Culinária** (25 pratos, com filtro).
- **Aba ⚖️ Regras da ficha:** Idade (faixa, ajuste por raça, complicações de idade, níveis extras), Complicação (gerais e de classe, †, Superação), Objetivo heroico, Papel no grupo, Raças Abertas (distribui os modificadores raciais), Lesões / Ferimentos permanentes, **teste de morte** (Morte Alternativa), **Desafiar a morte** e rolagem de fim de vida (Morte por Velhice).
- **Aplicado automaticamente nos números da ficha** (via `rxEfeitos` em `efSoma`): atributos, Defesa, resistências, perícias, PV/PM (inclusive “por nível”), Defesa Épica, penalidade de lesões, tamanho Menor de criança, Armas Leves e Ágeis (Destreza no ataque/dano) e o contador de pontos (5/10/15). O quadro “Efeitos automáticos” mostra tudo o que está sendo somado.
- **Só descritivas (sem automação):** regras de mesa de combate (ações rápidas, ataques de oportunidade, posicionamento, cobertura, RD combinada, saque rápido, movimento intercalado, lancinante, escalar criaturas, mirados) e efeitos de condição das complicações; a **tabela de Falhas Críticas (d100, p. 302) não está embutida**.
- **Conferir:** a conversão de rolagem em modificador (`rxConv`, no topo de `regras.js`) segue os exemplos do livro (8 → −1, 10 → 0, 14 → 2, 18 → 4); compare com a tabela de Tormenta20 p. 17 e ajuste se precisar.

## Layout da aba Fichas e celular (`css/responsivo.css`)
- Cabeçalho do site mais compacto na aba Fichas; cabeçalho da ficha em grade (nome + nível lado a lado).
- Abas da ficha ficam fixas no topo ao rolar; no desktop quebram em duas linhas (nada fica escondido), no celular rolam na horizontal e a aba ativa é centralizada.
- O layout responde à largura real da área da ficha (container queries), com ou sem a lateral aberta.
- Celular: a lista de fichas vira uma gaveta (botão “☰ Fichas · nome”), fecha tocando fora ou com Esc; campos com 16px (sem zoom no iOS) e alvos de toque maiores.

## Temas (`css/temas.css`, `js/temas.js`)
- Botão **🎨 Temas** no topo: 20 paletas (Neon, Cyberpunk, Synthwave, Terminal, Arcade, Medieval, Steampunk, Floresta Élfica, Arcano, Realeza, Sakura, Maré, Gelo, Deserto, Pântano, Brasa, Ferro, Tenebra, Leitura e Alto contraste), cada uma com versão **escura e clara** (todas com contraste de texto ≥ 5:1).
- Modo: Escuro / Claro / Automático (segue o sistema). O botão **◐ Modo** alterna rapidamente.
- A escolha fica salva no navegador (`arton_skin`, `arton_mode`) e é aplicada antes de pintar a página.
- Para criar outro tema, copie um bloco `[data-skin=...]` em `temas.css`, registre o nome em `SKINS` (`temas.js`).

## Ordem alfabética (`js/ordem.js`)
- Tudo em A–Z (ignora acentos e maiúsculas; números em ordem natural): catálogo de poderes, magias, classes, raças, origens e parceiros já nasce ordenado, então listas suspensas, catálogos da ficha e sugestões herdam a ordem.
- **Compêndio:** a ordem padrão é **por categoria (A–Z)** com cabeçalhos — poderes por tipo, magias por círculo, classes (base/variantes), parceiros por tipo. A opção **Geral (A–Z)** mostra tudo numa lista só.
- **Mercado:** padrão **Por categoria (A–Z)** com cabeçalho de cada categoria; **Geral (A–Z)** lista tudo junto. Os filtros (grupo, categoria, livro) continuam valendo e mantêm a ordem.
- **Ficha:** perícias (inclusive as personalizadas) e inventário em ordem alfabética dentro de cada grupo.

## ⟳ Habilidades automáticas (ficha)
- Ao **escolher a raça**, a ficha recebe as habilidades da raça (poderes raciais fixos). Poderes opcionais (Heróis de Arton, Mitos) e as escolhas de raças modulares (“Presente: …”, “Natureza: …”) não entram sozinhos.
- Ao **escolher a classe ou subir/descer de nível**, a ficha recebe as habilidades de classe cujo nível já foi alcançado (nível lido da tabela de níveis nas classes do Mitos e, nas demais, do texto “No Xº nível” da descrição; sem indicação = 1º nível). Poderes de classe escolhidos (ex.: “Poder de Guerreiro”) continuam manuais.
- Itens automáticos levam a marca `auto`; se a raça mudar ou o nível baixar, eles saem. O que você adicionou à mão nunca é removido, e o que você apagar de um item automático não volta sozinho.
- Botão **⟳ Sincronizar** (card “Poderes e habilidades”) refaz o cálculo em fichas antigas. Para desligar: aba Ficha → Ajustes → “Habilidades automáticas de raça e classe”.
- Limite: classes variantes recebem só as habilidades listadas para a variante (as “como o X básico” aparecem como linha de referência).

## ✎ Editar e remover itens da ficha
- **Poderes e magias:** cada linha agora tem **✎ Editar** (nome, custo, execução, descrição; nas magias também espécie, círculo, alcance, alvo, duração, resistência e dano) e **🗑 Remover da ficha**.
- Remover poderes/magias mostra o aviso **Desfazer** por 5 segundos. Um poder automático removido não volta no próximo sincronizar (use ⟳ Sincronizar para restaurar).
- Itens do inventário já tinham ✎ editar e 🗑 remover (com desfazer).
