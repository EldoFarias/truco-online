<img src="img/capa.svg" width="100%" alt="Truco Odle: truco online, com amigos ou contra bots">

Jogo de truco online para Android, nas regras Paulista e Mineiro, para jogar 1x1, em duplas ou em trios. Está publicado na Google Play.

**[Baixar na Google Play](https://play.google.com/store/apps/details?id=com.farias.truco)**

Este repositório apresenta o projeto; **o código é privado**. Precisa de um jogo online ou de um app em tempo real? Escreva para [contato.odle@odle-x.com.br](mailto:contato.odle@odle-x.com.br).

## O jogo

<table>
<tr>
<td width="33%"><img src="img/mesa.png" alt="Mesa de truco em duplas, na vez do jogador"><br><b>Mesa</b><br><sub>Cartas animadas, figurinhas e sinais que só o parceiro vê.</sub></td>
<td width="33%"><img src="img/truco.png" alt="Adversário pediu truco"><br><b>Truco!</b><br><sub>Aceitar, correr ou pedir seis.</sub></td>
<td width="33%"><img src="img/dupla.png" alt="Apresentação das duplas antes da partida"><br><b>Duplas</b><br><sub>Com um amigo ou com um parceiro da fila.</sub></td>
</tr>
<tr>
<td width="33%"><img src="img/inicio.png" alt="Tela inicial"><br><b>Início</b><br><sub>Partida rápida, mesas públicas, mesas privadas e modo offline.</sub></td>
<td width="33%"><img src="img/torneios.png" alt="Lista de torneios"><br><b>Torneios</b><br><sub>Mata-mata com horário marcado e troféus no perfil.</sub></td>
<td width="33%"><img src="img/publica.png" alt="Criação de mesa pública"><br><b>Mesas públicas</b><br><sub>O jogador escolhe o formato e o valor em moedas do jogo.</sub></td>
</tr>
</table>

<sub>Imagens da página do app na Google Play. Algumas telas mudaram nas versões mais novas.</sub>

O app também tem ranking, amigos, clãs, missões diárias, conquistas, replays, mensagem de voz na mesa e convite que abre a mesa no navegador. As moedas são virtuais: não são vendidas nem valem dinheiro.

## Como funciona

<img src="img/fluxo.svg" width="100%" alt="O app envia a jogada, o servidor confere as regras e devolve a mesa a cada jogador">

Quem decide é o servidor. O celular só pede uma jogada; o servidor confere se ela vale, atualiza a mesa e avisa todos.

## Desafios resolvidos

- **Ninguém espia a mão do outro.** O servidor envia a cada jogador só as próprias cartas, e um teste automático confere isso. O embaralhamento usa um gerador criptográfico, que não dá para prever.
- **Internet que cai no meio da partida.** O lugar fica guardado por 60 segundos. Quem reabre o app volta para a mesma mesa.
- **Jogada repetida.** Se a rede reenviar a mesma jogada, o servidor reconhece e não joga duas cartas.
- **As mesmas regras com e sem internet.** O modo offline tem o motor reescrito em outra linguagem. Partidas de referência geradas no servidor são refeitas jogada por jogada no app, para os dois nunca divergirem.
- **Bots que jogam de verdade.** No nível Mestre, o bot simula várias distribuições possíveis das cartas escondidas antes de decidir. Ele só usa o que uma pessoa veria na mesa.

As regras, as salas e o app têm mais de 460 testes automáticos.

## Tecnologias

| Parte | Usado |
|---|---|
| App | Flutter, Dart |
| Servidor em tempo real | Node.js, TypeScript, Colyseus |
| Banco de dados e login | Cloud Firestore, Firebase Auth |
| Notificações, anúncios e assinatura | Firebase Cloud Messaging, AdMob, Google Play Billing |
| Hospedagem | Fly.io |

## Contato

Desenvolvido por [Eldo Farias](https://github.com/EldoFarias): [contato.odle@odle-x.com.br](mailto:contato.odle@odle-x.com.br)

<sub>Todos os direitos reservados.</sub>
