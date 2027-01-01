<img src="icone.png" width="96" alt="Ícone do GBL Companion">

# GBL Companion

App para Android que aparece por cima do Pokémon GO durante a GO Battle League e mostra os golpes do rival, a energia estimada e o momento de soltar o carregado.

**[Baixar a versão mais nova](../../releases/latest)**

<img src="exemplo.png" width="420" alt="Golpes carregados do rival com a contagem de ataques, e os dois ataques rápidos ligados pela linha de ritmo">

## Como ler

- **Círculo:** golpe carregado. `4/5` quer dizer 4 ataques rápidos de 5 para encher.
- **Losango:** ataque rápido, com o número de turnos.
- **Borda inteira:** golpe confirmado. **Tracejada, com "?":** golpe provável.
- **1,6× em vermelho, 0,63× em azul:** o golpe tira mais ou menos dano por causa dos tipos.
- **Barra em volta do seu carregado:** quanto da vida que resta ao rival ele tira. Explosão em contorno: pode derrubar, depende dos IVs. Explosão cheia: derruba, se você carregar bem e o rival não usar escudo.
- **Linha entre os losangos:** aparece quando há um momento melhor para soltar o carregado. O ✓ mostra a hora.

Os golpes prováveis vêm do ranking do PvPoke. O que é estimado pode errar.

## Instalar

Precisa de Android 10 ou mais novo, em aparelho de 64 bits (arm64).

1. Baixe o arquivo `.apk` e abra. O Android pede para permitir a instalação de apps dessa origem.
2. Abra o GBL Companion, toque em **Iniciar** e permita que ele apareça sobre outros apps.
3. Toque em **Iniciar** de novo e aceite a captura de tela. O jogo abre em seguida.

Versões novas aparecem como um botão de atualizar dentro do app.

## Privacidade

A tela é lida só no aparelho e nada dela é enviado. O app não lê a rede do jogo nem toca em nada por você. A internet serve só para procurar e baixar versões novas.

O registro das lutas vem desligado. Ligado, guarda no aparelho os textos da luta e, se uma barra de vida não for lida, imagens dela.

## Aviso

App de fã, não oficial, sem ligação com Niantic, Scopely, Nintendo ou The Pokémon Company. As marcas são dos donos. O uso de apps de terceiros pode contrariar as regras do jogo: use por sua conta.

## Créditos

- Dados de Pokémon, golpes e ranking: [PvPoke](https://pvpoke.com), licença MIT, Copyright (c) 2019 pvpoke. O texto da licença está no app, em **Ajustes > Sobre**.
- Símbolos dos tipos: [duiker101/pokemon-type-svg-icons](https://github.com/duiker101/pokemon-type-svg-icons).
- Leitura de texto: Google ML Kit.
