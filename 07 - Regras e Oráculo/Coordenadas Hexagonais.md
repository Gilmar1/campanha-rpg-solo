# Coordenadas Hexagonais (Padrão Digital/Grade)

## 1. Notação e Origem

- Cada hexágono é identificado por um par de coordenadas inteiras **(x, y)**, onde o hexágono inicial da campanha é **(0, 0)** (_O Vale das Cinzas_).
- O eixo **Y** cresce para baixo (padrão de grade/digital), e o eixo **X** cresce para a direita.
- **Registro obrigatório:** todo hexágono anotado deve conter coordenadas `(x, y)`, terreno, status (conhecido/explorado) e pontos de interesse ou bases.

## 2. Deslocamento dos 6 Hexágonos Adjacentes

A partir de um hexágono `(x, y)` em grade de topo plano (_flat-top_), o deslocamento `(Δx, Δy)` para os seis vizinhos — listados em sentido horário a partir do topo — é:

|Direção|Deslocamento `(Δx, Δy)`|Exemplo a partir de `(0, 0)`|
|---|---|---|
|**Norte (topo)**|`(0, -1)`|`(0, -1)`|
|**Nordeste**|`(+1, -1)`|`(+1, -1)`|
|**Sudeste**|`(+1, 0)`|`(+1, 0)`|
|**Sul (baixo)**|`(0, +1)`|`(0, +1)`|
|**Sudoeste**|`(-1, +1)`|`(-1, +1)`|
|**Noroeste**|`(-1, 0)`|`(-1, 0)`|
## 3. Geração e Persistência na Exploração

- **Geração inicial:** ao abrir uma região, o hexágono inicial não recebe verificação de característica do terreno; os seis adjacentes são gerados conforme os procedimentos de ermos do _Classic Roll_.
- **Primeira entrada:** ao cruzar para um hexágono inédito, marque o terreno, faça a verificação de característica do terreno (se aplicável) e resolva descobertas/encontros segundo o _Classic Roll_.
- **Imutabilidade:** hexágonos já mapeados mantêm terreno e registro persistentes em viagens de retorno, salvo alteração explícita por evento ou magia.

## 4. Hierarquia de Autoridade

- Esta convenção serve exclusivamente para cartografia e movimentação; em caso de conflito mecânico ou oracular, prevalecem o **Classic Roll** e o **VrzzN**, conforme a hierarquia de **MESTRE DE RPG.md**.
