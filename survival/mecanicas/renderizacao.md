---
description: Página que explica como funciona a renderização do Survival.
icon: grid-4
cover: ../../.gitbook/assets/Inserir_um_titulo_3.png
coverY: 0
---

# Renderização

{% hint style="warning" %}
A página ainda está sendo construída, por esse motivo, pode conter informações incompletas.
{% endhint %}

## Introdução

O Minecraft divide o mundo em regiões chamadas de chunks, o carregamento e o processamento dessas regiões são importantes para o funcionamento de farms, plantações, spawners, redstone e tudo mais que depende de um jogador próximo para que aconteça.

{% hint style="info" %}
No Survival, a distância de simulação e visualização estão definida para 4 chunks.
{% endhint %}

{% hint style="info" %}
### Chunk

Uma chunk é uma região do mundo que possui 16x16 blocos na horizontal e toda a altura da dimensão, ou seja, no mundo normal (Overworld) essa altura vai da comada -64 até a 319.

A distancia em chunks a ser calculada começa na chunk atual do jogador.

Na versão Java, existe uma forma nativa para visualizar as divisões das chunks, para isso, só usar o atalho F3+G. (Caso não tenha alterado nas configurações.)
{% endhint %}

## Distância de visualização

Essa distância está definida para 4 chunks para cada lado, além da atual do jogador, ela é responsável por tudo que o jogador consegue ver. O jogador pode alterar sua distância de visualização(renderização), mas só terá efeito do mínimo até 4 chunks, após isso, é irrelevante a quantidade de chunks informada, o jogador só conseguirá visualizar 4 chunks.&#x20;

## Distância de simulação

Essa distância está definida para 4 chunks para cada lado, e ela é responsável pelos processos e atividades do mundo.

⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛\
⬛🟥🟥🟥🟥🟥🟥🟥🟥🟥⬛\
⬛🟥🟨🟨🟨🟨🟨🟨🟨🟥⬛\
⬛🟥🟨🟩🟩🟩🟩🟩🟨🟥⬛\
⬛🟥🟨🟩🟦🟦🟦🟩🟨🟥⬛\
⬛🟥🟨🟩🟦⬜🟦🟩🟨🟥⬛\
⬛🟥🟨🟩🟦🟦🟦🟩🟨🟥⬛\
⬛🟥🟨🟩🟩🟩🟩🟩🟨🟥⬛\
⬛🟥🟨🟨🟨🟨🟨🟨🟨🟥⬛\
⬛🟥🟥🟥🟥🟥🟥🟥🟥🟥⬛\
⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛

<table data-search="false"><thead><tr><th width="166">Representação</th><th width="200">Distância</th></tr></thead><tbody><tr><td>⬜</td><td>Chunk do Jogador</td></tr><tr><td>🟦</td><td>1 chunk</td></tr><tr><td>🟩</td><td>2 chunks</td></tr><tr><td>🟨</td><td>3 chunks</td></tr><tr><td>🟥</td><td>4 chunks</td></tr><tr><td>⬛</td><td>5 chunks</td></tr></tbody></table>

Após a 6ª chunk, os mecanismos deixam de serem atualizados, sendo necessário outro jogador para carregar area maior que essa.&#x20;

### Funcionamento

<table><thead><tr><th width="298">Mecânica</th><th width="126" align="center">Até o 4º chunk</th><th width="86" align="center">5º chunk</th><th width="89" align="center">6º chunk</th></tr></thead><tbody><tr><td>Crescimento de plantações</td><td align="center">✅</td><td align="center">❌</td><td align="center">❌</td></tr><tr><td>Redstone</td><td align="center">✅</td><td align="center">✅</td><td align="center">❌</td></tr><tr><td>Fornalhas</td><td align="center">✅</td><td align="center">✅</td><td align="center">❌</td></tr><tr><td>Funis</td><td align="center">✅</td><td align="center">✅</td><td align="center">❌</td></tr><tr><td>Movimento de carrinhos de mina</td><td align="center">✅</td><td align="center">❌</td><td align="center">❌</td></tr><tr><td>Processamento de itens dropados</td><td align="center">✅</td><td align="center">❌</td><td align="center">❌</td></tr><tr><td>IA de mobs</td><td align="center">✅</td><td align="center">❌</td><td align="center">❌</td></tr></tbody></table>

{% hint style="warning" %}
Tabela em construção, ainda será adicionado mais informações.
{% endhint %}

{% hint style="info" %}
Nem todos da lista continuam atualizando em todo eixo y.
{% endhint %}

{% hint style="info" %}
Essa tabela retrata apenas limites gerais, alguns blocos possuem mecânicas e limites próprios, como os geradores de criatura, que funcionam a no máximo 16 blocos.
{% endhint %}
