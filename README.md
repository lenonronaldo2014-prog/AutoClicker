# APKClick

Auto clicker para Android com alvos posicionáveis sobre outros apps. Você marca
onde quer que os toques aconteçam, define o tempo entre eles e executa a
sequência em loop — tudo por cima do app que quiser automatizar.

## Recursos

- Alvos arrastáveis sobre qualquer app, numerados na ordem da sequência
- Tempo entre cliques em ms, segundos ou minutos
- Tamanho do alvo ajustável, com modo minimalista (só ponto + número)
- Painel de controle flutuante — em pé ou deitado, com tamanho ajustável
- Painel recolhível durante a execução: some da frente e deixa só o play, com
  os alvos invisíveis, sem parar os cliques
- Perfis: salvar, carregar e **compartilhar por código** — outra pessoa importa
  o código e recria os mesmos alvos, ajustados ao tamanho da tela dela
- Confirmação de clique com repetição automática
- Atualização in-app: baixa a nova versão direto do GitHub
- Interface em 6 idiomas: Português, English, Español, Français, Deutsch,
  Italiano

## Baixar

Pegue o APK mais recente na aba **[Releases](../../releases)**.

> Somente Android (7.0 ou superior). Não há versão para iOS — a Apple não
> permite que um app simule toques em outros aplicativos.

## Instalação

1. Baixe o `APKClick-vX.Y.Z.apk` da última release.
2. Abra o arquivo no celular. Se o Android pedir para **permitir instalar de
   fonte desconhecida**, toque em **Configurações** e ligue a permissão para o
   navegador ou gerenciador de arquivos que você usou; depois volte e confirme.
3. Se aparecer o aviso do **Play Protect** ("app não verificada" / "app não
   seguro"), toque em **Mais detalhes → Instalar mesmo assim**. Esse aviso é
   automático para qualquer app fora da Play Store — não é acusação: o Google
   apenas não reconhece a assinatura de um app que ele nunca escaneou.
4. Abra o APKClick e conceda as duas permissões que ele pede (o próprio app
   guia você até elas):
   - **Serviço de acessibilidade** — é a única API do Android capaz de tocar na
     tela de outros apps sem root.
   - **Sobrepor outros apps** — desenha os alvos e o painel de controle por
     cima do app que você quer automatizar.

### Por que o Play Protect avisa

O APKClick usa o **serviço de acessibilidade** (para tocar na tela) e se
**atualiza sozinho** baixando a nova versão do GitHub. As duas coisas são
legítimas, mas caem em categorias que o Play Protect vigia de perto, então o
aviso pode aparecer. O app é de código aberto, **não lê nem envia** o conteúdo
das suas telas (veja [PRIVACY.md](PRIVACY.md)) e todas as versões são assinadas
com a mesma chave. Você pode instalar com segurança tocando em **Instalar mesmo
assim**.

## Como usar

1. Na aba **Início**, ajuste o tempo entre cliques.
2. Toque em **Abrir editor de alvos**. O app vai para segundo plano e mostra um
   painel flutuante sobre a tela.
3. Arraste os alvos para onde quiser tocar. Use **+** para adicionar e a
   **lixeira** para remover.
4. Vá até o app que quer automatizar e toque em **▶** para executar. Toque
   novamente para parar.
5. No botão de **3 pontos** do painel você salva e carrega configurações de
   alvos (perfis).

## Privacidade

O APKClick usa a permissão de acessibilidade apenas para **enviar toques**. Ele
declara a leitura de conteúdo de tela como desligada na sua configuração — não
lê, não guarda e não envia o que aparece nas telas. Detalhes completos em
[PRIVACY.md](PRIVACY.md).

## Observações

- A confirmação de clique garante que o **sistema** executou o toque, não que o
  app-alvo reagiu a ele. Jogos e telas desenhadas em canvas não fornecem esse
  retorno.
- Distribuído como APK por aqui. A política do Google para a API de
  acessibilidade é restritiva com auto clickers, então não há publicação na
  Play Store.

---

*Instale apenas em dispositivos seus e use de forma responsável.*
