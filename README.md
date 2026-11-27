# Shokuzai

Ação 2D em pixel art no Japão do século XIX: um samurai que largou a espada precisa voltar a empunhá-la.

> **Este jogo é uma demo e está em desenvolvimento.** Fases, desafios, arte e sons ainda vão mudar e crescer.

![Tela de título](screenshots/titulo.png)

## Baixar e jogar

1. Abra a página de [Releases](https://github.com/argsilvax/shokuzai/releases) e baixe o arquivo `Shokuzai-demo-0.1.0-windows.zip`.
2. Clique no arquivo com o botão direito, escolha **Extrair tudo** e confirme.
3. Abra a pasta criada e dê dois cliques em `Shokuzai.exe`. Não precisa instalar nada, nem de internet.

Extraia antes de jogar e mantenha todos os arquivos juntos na pasta: o `Shokuzai.exe` não funciona sozinho fora dela. Para ter um atalho, clique nele com o botão direito e escolha enviar para a área de trabalho.

O jogo é para **Windows (64 bits)**. Como o programa ainda não tem assinatura digital, o Windows pode mostrar o aviso "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**. Baixe somente pela página de Releases deste repositório.

## A história

O tempo dos samurais está acabando. Saitoshi voltou das guerras sem conseguir deixá-las para trás: as mãos ainda tremem e toda noite os pesadelos voltam. Dez invernos assim, lavrando a terra sozinho na vila de Yasuragi. Vivo, mas não exatamente.

Até que uma tigela escapa de sua mão na barraca de cerâmica de Yuki. Ela recusa o dinheiro, conserta a peça com ouro e diz que quebrado não quer dizer acabado. Com ela, Saitoshi aprende outra vida. Quando a filha, Kira, nasce, ele sorri pela primeira vez em muitos anos, e a espada vai parar no fundo do rio.

Dois anos depois, numa única noite, a vila é atacada e Kira é levada. Para encontrá-la, Saitoshi terá de lutar de novo. A pergunta é se ele consegue fazer isso sem voltar a ser o homem que era.

![Saitoshi e Yuki no arrozal](screenshots/historia-arrozal.png)
![O casamento em Yasuragi](screenshots/historia-casamento.png)

## O jogo

Shokuzai alterna uma história contada em pinturas de pixel art com fases de ação lateral, rápidas e acrobáticas, em que cada inimigo guarda, esquiva e contra-ataca.

**Na demo:**

- A abertura da história, do passado de Saitoshi à noite do ataque.
- Um sonho de guerra, com Saitoshi no auge da forma.
- A floresta de bambu à noite: emboscadas de shinobi, copas entrelaçadas, uma caverna com armadilhas e desmoronamento, e uma ravina de bambus queimados.
- O primeiro chefe, Sakaki Genzō, o ronin da floresta, sob chuva e trovões.
- Combo de espada, defesa, pulo duplo, voadora, shurikens, cipós, passagens para rastejar e pedaços de jade escondidos.
- Dois espaços de save, comandos reconfiguráveis e suporte a controle.

![Um sonho de guerra](screenshots/sonho-de-guerra.png)
![Combate no bambuzal](screenshots/combate-bambu.png)
![Emboscada na floresta](screenshots/emboscada.png)
![No meio do bambuzal](screenshots/bambuzal.png)
![A chegada de Genzō](screenshots/chefe-entrada.png)
![O duelo sob a tempestade](screenshots/chefe-luta.png)

## Controles

| Ação | Teclado | Controle (padrão Xbox) |
|---|---|---|
| Andar e subir | Setas ou W A S D | Direcional ou analógico |
| Pular (aperte de novo no ar) | Espaço | A |
| Atacar (repita para o combo) | J | X |
| Voadora | Pular e atacar | A e depois X |
| Defender | Shift | LB |
| Arremessar shuriken | K | Y |
| Interagir | E | B |
| Pausa, golpes e opções | Esc | Start |

## O que vem pela frente

A demo termina na floresta de bambu. O caminho planejado segue por fases bem diferentes entre si, cada uma com cenário, desafios, inimigos e chefe próprios:

- **O rio e a grande árvore:** travessias sobre a água e uma subida até o alto das copas.
- **Ferro e vapor:** a cidade e o trem de um Japão que se moderniza.
- **A fortaleza da Sombra.**
- **E outros capítulos** que ainda não vamos revelar.

Também estão nos planos novas técnicas que Saitoshi recupera pelo caminho, mais tipos de inimigos, desafios mais variados de exploração e plataforma, e mais capricho em arte, animação e som. É um plano de trabalho e pode mudar.

![O mapa da jornada](screenshots/mapa.png)

## Tecnologias

| Área | Ferramentas |
|---|---|
| Linguagem | TypeScript |
| Motor de jogo | Phaser 4 |
| Build | Vite |
| Testes | Vitest e testes jogados automaticamente no navegador |
| Versão para Windows | Electron e electron-builder |
| Arte em pixel art | Gerada com apoio de IA (PixelLab) e ajustada com ferramentas próprias |
| Música, efeitos e vozes | Gerados com apoio de IA (ElevenLabs) e tratados com ffmpeg |

## Opinião

Jogou? Conte o que achou, o que travou e o que gostaria de ver abrindo uma [issue](https://github.com/argsilvax/shokuzai/issues).

---

Obra de ficção inspirada no Japão do século XIX. Todos os direitos reservados.
