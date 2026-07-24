# Política de Privacidade — APKClick

_Última atualização: 24 de julho de 2026_

O APKClick é um auto clicker para Android que executa toques nas posições que
você marca na tela. Esta política explica, de forma direta, o que o app faz e
não faz com os seus dados.

## Resumo

**O APKClick não coleta, não armazena e não transmite nenhum dado pessoal.**
Tudo o que você configura fica apenas no seu aparelho.

## Serviço de acessibilidade

O app usa a API de acessibilidade do Android **exclusivamente para enviar
toques** (`dispatchGesture`) nas posições que você definiu. A configuração do
serviço declara `canRetrieveWindowContent="false"`: o APKClick **não lê o
conteúdo das telas**, não captura texto, não tira prints e não observa o que
você faz em outros aplicativos.

## Dados armazenados no aparelho

Ficam salvos **somente no seu dispositivo** (SharedPreferences), nunca enviados
a lugar nenhum:

- posições dos alvos e perfis salvos;
- preferências (intervalo entre cliques, tamanho do painel, idioma, etc.).

Os "códigos de compartilhamento" de perfil são gerados **no próprio aparelho** e
só saem dele se **você** decidir enviá-los a alguém. Eles contêm apenas
coordenadas de alvos e o intervalo — nenhum dado pessoal.

## Rede

O app acessa a internet para uma única finalidade: **verificar e baixar
atualizações** a partir da página oficial de _releases_ no GitHub. Nenhuma
informação sobre você é enviada nessa checagem.

## Permissões e por quê

- **Serviço de acessibilidade** — enviar os toques (função principal do app).
- **Sobrepor outros apps** — desenhar os alvos e o painel de controle.
- **Internet** — verificar/baixar atualizações no GitHub.
- **Instalar pacotes** — abrir o instalador da nova versão que você baixou.

O app **não** pede permissões de contatos, localização, câmera, microfone,
armazenamento de mídia ou qualquer outra sem relação com sua função.

## Sem anúncios e sem rastreamento

O APKClick não contém anúncios, SDKs de analytics, rastreadores ou bibliotecas
de terceiros que coletem dados.

## Crianças

O app não é direcionado a crianças e não coleta dados de ninguém.

## Contato

Dúvidas sobre esta política podem ser abertas como _issue_ no repositório do
projeto no GitHub.
