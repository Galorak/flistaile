# Flistaile

Jogo incremental (clicker/idle). **Flistaile** é um guardião que luta com **dois escudos**, um em cada braço, e vai esmagando criaturas por nove regiões que se repetem cada vez mais fortes. A jornada não tem fim.

Site: https://flistaile.galorakdev.com/

## Como jogar

- **Clique na arena** para golpear (dano por clique): o botão esquerdo do mouse usa o escudo esquerdo e o direito usa o escudo direito. No crítico, Flistaile golpeia com os dois. Todo golpe soma 5% do DPS.
- Derrote **10 criaturas** para liberar a próxima zona. A cada **5 zonas** aparece um **chefe** com tempo limite; se ele vencer, você volta uma zona para farmar (ligue "Avançar" quando estiver mais forte).
- **Treinos**: aumentam o golpe e o DPS automático (escudos espectrais). Nos treinos de DPS, o treino dobra de força nos níveis 10, 25 e 50 e depois a cada 50 níveis (100, 150, 200…); a Força do Braço cresce sempre o mesmo tanto por nível, sem esses marcos. Cada treino é liberado quando você junta metade do preço base dele em ouro (não depende mais da zona), então quem tem mais relíquias libera tudo mais rápido.
- **Compra**: cada aba (Treinos e Relíquias) guarda o seu modo de compra (×1/×10/×25/Máx), e o botão **Ocultar máx.** esconde o que já chegou ao nível máximo.
- **Contas claras**: cada compra mostra o valor final antes → depois (ex.: "DPS total: 1,2K → 1,5K (+300)"), já com a quantidade escolhida em ×1/×10/×25/Máx.
- **Escudos**: forje o Escudo Esquerdo (multiplica o golpe) e o Escudo Direito (multiplica o DPS) de Madeira até Infinito: cada forja multiplica a força por ×6 e custa 10.000× a anterior. Manter os dois no mesmo nível dá o bônus de **Harmonia** (+40% de todo o dano por forja em comum). O **Ritmo do Arremesso** (1.000 de ouro, ×7 por nível, até 20) dá +10% de arremessos do escudo espectral (e de DPS) por nível. A **Vigília dos Escudos** (5.000 de ouro, ×10 por nível, até 12) soma +1h ao tempo que o jogo rende fechado (12h → 24h).
- **10 habilidades** (teclas 1–9 e 0; passe o mouse para ver o que cada uma faz, e cada uma tem um efeito visual próprio). Elas são liberadas nas zonas 10, 25, 45, 70, 100, 140, 185, 240, 310 e 390.
- **Renascer** (zona 50+): recomeça e ganha **Égides** — cada uma dá +3% de dano e compra **Relíquias** permanentes (compra de 1, 10, 25 ou no máximo). Entre elas: Ponto Fraco (+1% de crítico, até 50%), Impacto Esmagador (+15% de dano crítico), Sinergia (+1% do DPS em cada golpe, até +50%, somando aos 5% de base), Cálice das Égides e Bússola do Atalho (sem limite), Faro de Tesouro (até 15% de baú no nível 10) e Bênção do Ferreiro (até 50% em 20 níveis). Antes da zona 50 o cartão aparece trancado ("Desbloqueado na zona 50").
  - **Cálice das Égides** (50 Égides, ×3 por nível, até 10): +5% de Égides ao renascer por nível.
  - **Botas da Marcha** (2,5 mil Égides no 1º nível, ×18 a cada nível): reduzem as criaturas por zona de 10 até 5.
  - **Bússola do Atalho** (100 Égides no 1º nível, ×2,5 a cada nível, até 20 níveis): renasce 5 zonas mais à frente por nível, já com o ouro que essas zonas dariam.
- **Gemas**: vêm só das conquistas e somam 525 no jogo todo, exatamente o preço dos 10 Escudeiros (40, 45, 50, 50, 50, 55, 55, 60, 60, 60). Os primeiros chegam depois de um tempo de jogo; depois do 10º, cada Escudeiro custa 60 gemas.
- **Escudo do céu**: a cada 10 a 30 minutos um escudo cai num ponto aleatório do chão e fica preso. Clique nele para ganhar 1 a 3 gemas extras (fora das 525 das conquistas); um novo só cai depois que você pegar o anterior. Se o jogo for fechado, o escudo some sem dar gemas e o tempo recomeça ao abrir.
- **Escudeiros** (auto clickers, 1 toque/s cada): arraste cada um até o monstro, uma habilidade ou um item da loja e ele fica apertando ali. Os golpes deles contam nas conquistas de golpes. Escudeiros no monstro aparecem na arena lutando ao lado de Flistaile; num item da loja, o card ganha borda amarela quando já dá para comprar. Com 9 ou mais Escudeiros no monstro, eles alternam 30s de luta normal com 30s de **Formação Tartaruga** (testudo) na arena — por enquanto só visual. Gemas e Escudeiros ficam após renascer.
- **Loja (💎)**: abre numa janela com 6 compras em 2 linhas × 3 colunas: Avanço no Tempo (1h, 8h ou 24h de ouro), Escudeiro, Recarga Instantânea, Bênção do Ouro e Fúria dos Escudos (ouro ×2 e dano ×2 para sempre, 500 gemas cada, compra única) e Colheita de Égides (recebe as Égides do renascimento sem recomeçar, a partir da zona 50). Também vende 4 skins (300 gemas cada). Pacotes de gemas: 500, 1000, 2000 e 4000. Os pacotes de gemas por dinheiro real aparecem como "Em breve": o pagamento será ligado à loja da plataforma (Steam / Google Play / App Store) na versão de app — ponto de integração em `purchaseGemPack()` → `grantPaidGems()` no `game.js`.
- **118 conquistas** em quadrados, cada uma com +1% de dano; 78 delas são metas de nível de cada treino (25, 50, 100, 500, 1000, 2000), e as de 100, 500 e 1000 dão algumas gemas. Passe o mouse (ou toque) num quadrado para ver o que fazer e o progresso; as que dão gemas têm um 💎 pequeno no canto.
- **45 criaturas** em 9 regiões, com variações de cor próprias de cada região (e a rara Dourada, que dá ouro ×3) e jeitos diferentes de morrer.
- **Skins do herói** (mudam armadura e escudos, sem mudar o tamanho): Flistóvão Colombo (padrão); Flistão Mato Grandão (galhos, folhas, chifres de madeira e escudo de madeira), Abominável Flister das Neves (espinhos de gelo e escudo cristalino), Flister sem cabeça (cabeça de escuridão, sombras em volta e escudo de obsidiana) e Chama Flistinho (elmo de cabeça de dragão vermelho, brasas e escudo com fendas de lava), na Loja; Flistercúrio (50 conquistas) e Midas Flistólico (70 conquistas), reluzentes; e O Último Flistólico (todas as conquistas), com escudo real. Os nomes novos valem só em português; em inglês ficam os nomes originais. Escolha em **Opções → Skin do herói**, com prévia de cada uma.
- **Idiomas**: Português e English, em **Opções**. Lá também fica o **Guia do jogo**, que explica todas as mecânicas.
- Baús Vivos aparecem de vez em quando e dão muito ouro.
- O jogo continua rendendo ouro com a aba fechada (12h, até 24h com a Vigília dos Escudos).

## Balanceamento

Os parâmetros ficam em `BAL` no topo de `assets/game.js`. O simulador em `tools/sim.html` roda um jogador robô com as fórmulas reais do jogo e mede o tempo até cada zona; `tools/simworker.js` roda várias combinações em paralelo. Na configuração atual o robô (compras ótimas, 6 cliques/s) passa da zona 100 em poucos minutos, renasce pela 1ª vez perto da zona 210 e chega à zona 500 em ~24h (comprando Bolsa), com o 1º Escudeiro em ~0,1h e o 5º em ~1,4h — um jogador humano deve levar bem mais.

O progresso fica salvo no navegador (localStorage) e pode ser exportado/importado em **Opções**.

## Estrutura

Site estático, sem dependências nem build:

```
index.html
assets/style.css
assets/i18n.js   # traduções (chave = texto em português)
assets/game.js   # lógica, economia e gráficos (canvas)
assets/icon.svg
tools/           # simulador de balanceamento
```

Para traduzir um texto novo: no `game.js`, passe-o por `T('texto em português')` (com `{nome}` para valores) e acrescente a tradução em `assets/i18n.js`.

## Rodar localmente

```
php -S 127.0.0.1:8095
```

(ou qualquer servidor de arquivos estáticos) e abra http://127.0.0.1:8095.

## Publicar

Envie ao GitHub e faça o deploy Git do subdomínio na Hostinger (`flistaile.galorakdev.com`).
