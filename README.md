<div align="center">
  <a href="https://adotepatas.page.gd/"><img src="./AdotePatas/images/global/Logo-Nome.png" width="230" alt="Adote Patas"></a>
  <h1>Adote Patas · Adote Vidas</h1>
  <p>Uma plataforma de adoção responsável para quem procura um pet<br>e para quem cuida dele enquanto espera por um lar.</p>
  <p>
    <strong><a href="https://adotepatas.page.gd/">Acessar o site</a></strong>
    &nbsp; · &nbsp; <a href="#galeria">Ver as telas</a>
    &nbsp; · &nbsp; <a href="#campanha-para-instagram">Campanha</a>
  </p>
</div>

[![Demonstração em quatro etapas: entrar, conhecer a gata Jujuba, responder ao formulário sobre o lar e conversar com a ONG.](./docs/demonstracao.gif)](./docs/demonstracao.gif)

<p align="center"><sub>15 segundos · Abertura e ficha reais do app. O formulário e a conversa são simulações com respostas fictícias.</sub></p>

## Como pedir a adoção da Jujuba

A Jujuba tem cinco anos, é castrada e vacinada. Mas quem já tem outro gato em casa talvez queira saber mais: **como ela se dá com outros animais?** No Adote Patas, essa conversa começa na própria ficha do pet.

1. **Encontre um pet.** Clique em **Quero adotar** e entre na sua conta. No catálogo, pesquise pelo nome, filtre por características como “Dócil” e salve os favoritos.
2. **Conheça a história dele.** Abra a ficha para ver fotos, idade, porte, cuidados de saúde e localização aproximada.
3. **Apresente sua casa.** Em **Quero Adotar!**, responda às perguntas sobre moradia, convivência e experiência com animais. Selecione **Enviar Solicitação**.
4. **Fale com o responsável.** O envio abre um chat vinculado ao pedido. A ONG ou o protetor pode tirar dúvidas, acompanhar a entrevista e registrar a decisão. Quando a adoção é concluída, o pet sai da lista de disponíveis.

## Galeria

| Início | Ficha do pet |
| :---: | :---: |
| [![Página inicial com o botão Quero adotar e um filhote de cachorro](./docs/telas/inicio.webp)](./docs/telas/inicio.webp) | [![Galeria de fotos e ficha da gata Jujuba, com idade, vacinação e porte](./docs/telas/jujuba.webp)](./docs/telas/jujuba.webp) |
| **Conversas** | **Moderação** |
| [![Chat com a ONG e lista de conversas organizadas por pet](./docs/telas/conversas.webp)](./docs/telas/conversas.webp) | [![Painel administrativo com o cadastro do Pipoca aguardando análise](./docs/telas/moderacao.webp)](./docs/telas/moderacao.webp) |

Protetores e ONGs cadastram os animais, enviam fotos e recebem solicitações. A equipe de moderação analisa os anúncios antes da publicação e verifica os cadastros das ONGs.

## Campanha para Instagram

<p align="center">
  <a href="./docs/instagram/01-sofa.jpg"><img width="32%" src="./docs/instagram/01-sofa.jpg" alt="Cão caramelo no sofá. Cabe mais um no sofá? Conheça os pets disponíveis."></a>
  <a href="./docs/instagram/02-rotina.jpg"><img width="32%" src="./docs/instagram/02-rotina.jpg" alt="Gato preto e branco. Como é a rotina dele? Pergunte pelo chat."></a>
  <a href="./docs/instagram/03-lar.jpg"><img width="32%" src="./docs/instagram/03-lar.jpg" alt="Mulher abraça um cão caramelo. Um lar pra vida toda. Adote com responsabilidade."></a>
</p>

**Um lar pra vida toda.** Três posts conceituais para o feed, com imagens geradas por IA. Os animais das peças são ilustrativos e não representam anúncios de adoção.

[Ver artes em tamanho completo · 1080 × 1350 px](./docs/instagram/)

## Como funciona por dentro

O backend em **PHP 8.3** acessa o **MySQL** via PDO. A interface combina HTML, CSS, Bootstrap 5 e JavaScript. O Composer gerencia as dependências, incluindo o PHPMailer para os e-mails transacionais.

| Parte do sistema | Decisão de implementação |
| --- | --- |
| [Solicitações](./AdotePatas/processa-adocao.php) | Uma transação registra o novo pedido, as respostas, a conversa e a primeira mensagem. Uma falha posterior no SMTP não desfaz o pedido. |
| [Chat](./AdotePatas/chat.php) | As conversas são vinculadas ao pet e à solicitação. Além da conexão WebSocket, o cliente consulta novas mensagens a cada três segundos. |
| [Adoção](./AdotePatas/atualizar-status-adocao.php) | O servidor verifica quem pode alterar o pedido. O adotante pode cancelar a solicitação; a conclusão marca o animal como adotado. |
| [Segurança](./AdotePatas/app/security.php) | Cookies de sessão com `HttpOnly`, `SameSite=Lax` e `Secure` em HTTPS, proteção CSRF e limite de tentativas. |
| [Anexos](./AdotePatas/app/upload.php) | Validação de tamanho e tipo de arquivo. O [acesso aos anexos do chat](./AdotePatas/chat-anexo/index.php) exige autorização. |

A área de privacidade permite exportar dados e solicitar a exclusão da conta. Consulte as [notas de implementação](./IMPLEMENTACAO-MELHORIAS.md) para ver as regras de moderação, auditoria e recuperação de senha.

## Equipe

Trabalho de Conclusão de Curso em **Informática para Internet** na **ETEC de Praia Grande**.

[Cristian Lira](https://github.com/CristianLira-dev) · Diogo Rodrigues · Marcella Rossinoli · Inácio Andrade · Giulia Baptista

[Sobre o projeto](./AdotePatas/Sobre-nos.php) · [Licença](./LICENSE)
