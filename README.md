# Flistaile

Jogo incremental (clicker/idle) no estilo Clicker Heroes / Taskbar Heroes. **Flistaile** é um guardião que luta com **dois escudos**, um em cada braço, e vai esmagando criaturas por nove regiões até o Abismo Eterno.

Site: https://flistaile.galorakdev.com/

## Como jogar

- **Clique na arena** para golpear (dano por clique): o botão esquerdo do mouse usa o escudo esquerdo e o direito usa o escudo direito. No crítico, Flistaile golpeia com os dois.
- Derrote **10 criaturas** para liberar a próxima zona. A cada **5 zonas** aparece um **chefe** com tempo limite; se ele vencer, você volta uma zona para farmar (ligue "Avançar" quando estiver mais forte).
- **Treinos**: aumentam o golpe e o DPS automático (escudos espectrais). A cada 25 níveis o treino dobra de força.
- **Atributos**: Precisão (crítico), Impacto Esmagador (dano crítico), Ganância (ouro) e Sinergia (golpe ganha parte do DPS).
- **Escudos**: forje o Escudo Esquerdo (multiplica o golpe) e o Escudo Direito (multiplica o DPS) de Madeira até Eterno. Manter os dois no mesmo nível dá o bônus de **Harmonia**.
- **10 habilidades** (teclas 1–9 e 0; passe o mouse para ver o que cada uma faz, e cada uma tem um efeito visual próprio): Fúria Dupla, Rajada, Olho do Falcão, Chuva de Ouro, Impacto Sísmico, Grito de Guerra, Muralha do Tempo, Ímã de Tesouros, Eco Temporal e Ascensão Gêmea. Elas são liberadas nas zonas 10, 25, 45, 70, 100, 140, 185, 240, 310 e 390.
- **Renascer** (zona 30+): recomeça da zona 1 e ganha **Égides** — cada uma dá +10% de dano e compra **Relíquias** permanentes. As relíquias podem ser compradas de 1, 10, 25 ou no máximo de uma vez. As **Botas da Marcha** (2,5 mil Égides no 1º nível, ×18 a cada nível) reduzem as criaturas por zona de 10 até 5.
- **Gemas**: vêm só das conquistas (chefes e baús não dão gemas). Com gemas você contrata **Escudeiros** (auto clickers), sem limite de quantidade. O jogo dá no total 525 gemas, exatamente o preço dos 10 primeiros; depois do 10º todos custam 160: arraste cada um até o monstro, uma habilidade ou um item da loja e ele fica apertando ali. Escudeiros no monstro aparecem na arena lutando ao lado de Flistaile; num item da loja, o card ganha borda amarela quando já dá para comprar. Clique num Escudeiro para recolhê-lo. Gemas e Escudeiros ficam após renascer.
- **Loja (💎)**: gaste gemas em Avanço no Tempo (1h, 8h, 24h de ouro), Escudeiros, Recarga Instantânea das habilidades e bônus de 1h (ouro ×2, dano ×2). Os pacotes de gemas por dinheiro real aparecem como "Em breve": o pagamento será ligado à loja da plataforma (Steam / Google Play / App Store) na versão de app — ponto de integração em `purchaseGemPack()` → `grantPaidGems()` no `game.js`.
- **40 conquistas**, cada uma com +3% de dano (elas são a única fonte de gemas do jogo). A aba mostra quanto falta para cada uma.
- **45 criaturas** em 9 regiões, com variações de cor próprias de cada região (e a rara Dourada, que dá ouro ×3) e jeitos diferentes de morrer.
- **Chefe final**: o Devorador de Mundos, na zona 500, conclui a história. Depois disso as zonas continuam.
- Baús Vivos aparecem de vez em quando e dão muito ouro.
- O jogo continua rendendo ouro com a aba fechada (até 12h).

## Balanceamento

Os parâmetros ficam em `BAL` no topo de `assets/game.js`. O simulador em `tools/sim.html` roda um jogador robô com as fórmulas reais do jogo e mede o tempo até cada zona; `tools/simworker.js` roda várias combinações em paralelo. Na configuração atual o robô (compras ótimas, 6 cliques/s) derrota o chefe final em ~78h — um jogador humano deve levar perto de 100h.

O progresso fica salvo no navegador (localStorage) e pode ser exportado/importado em **Opções**.

## Estrutura

Site estático, sem dependências nem build:

```
index.html
assets/style.css
assets/game.js   # lógica, economia e gráficos (canvas)
assets/icon.svg
```

## Rodar localmente

```
php -S 127.0.0.1:8095
```

(ou qualquer servidor de arquivos estáticos) e abra http://127.0.0.1:8095.

## Publicar

Envie os arquivos para a pasta pública do subdomínio na Hostinger (`public_html` do `flistaile.galorakdev.com`).
