# APKClick

Auto clicker para Android com alvos posicionáveis sobre outros apps. Você marca
onde quer que os toques aconteçam, define o tempo entre eles e executa a
sequência em loop — tudo por cima do app que quiser automatizar.

## Recursos

- Alvos arrastáveis sobre qualquer app, numerados na ordem da sequência
- Tempo entre cliques em ms, segundos ou minutos
- Tamanho do alvo ajustável, com modo minimalista (só ponto + número)
- Painel de controle flutuante — em pé ou deitado, com tamanho ajustável
- Perfis: salvar e carregar conjuntos de alvos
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
2. Abra o arquivo no celular. O Android vai avisar que é de "fonte
   desconhecida" — isso é normal para apps fora da Play Store. Toque em
   **Instalar mesmo assim** / **Permitir desta fonte**.
3. Abra o APKClick e conceda as duas permissões que ele pede (o próprio app
   guia você até elas):
   - **Serviço de acessibilidade** — é a única API do Android capaz de tocar na
     tela de outros apps sem root.
   - **Sobrepor outros apps** — desenha os alvos e o painel de controle por
     cima do app que você quer automatizar.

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
lê, não guarda e não envia o que aparece nas telas.

## Observações

- A confirmação de clique garante que o **sistema** executou o toque, não que o
  app-alvo reagiu a ele. Jogos e telas desenhadas em canvas não fornecem esse
  retorno.
- Distribuído como APK por aqui. A política do Google para a API de
  acessibilidade é restritiva com auto clickers, então não há publicação na
  Play Store.

---

*Instale apenas em dispositivos seus e use de forma responsável.*
