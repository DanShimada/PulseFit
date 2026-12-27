PULSEFIT v84 — PACOTE PWA (GITHUB PAGES)

O QUE HÁ NESTA PASTA
- index.html: aplicativo PulseFit completo.
- manifest.webmanifest: identidade e configuração de instalação PWA.
- service-worker.js: cache do app shell para abrir a interface offline.
- icons/: ícones do aplicativo.

PUBLICAR GRATUITAMENTE NO GITHUB PAGES
1. Entre em https://github.com e crie uma conta ou acesse sua conta.
2. Crie um repositório. Para manter o endereço simples, você pode chamá-lo de pulsefit.
3. Selecione a opção Public (o GitHub Pages gratuito normalmente publica a partir de repositórios públicos).
4. Envie TODOS os arquivos e pastas desta pasta para a raiz do repositório, mantendo a estrutura:
   index.html
   manifest.webmanifest
   service-worker.js
   icons/icon-192.png
   icons/icon-512.png
   icons/icon-512-maskable.png
5. No repositório, abra Settings > Pages.
6. Em Build and deployment, escolha Deploy from a branch.
7. Selecione a branch main e a pasta /(root), depois salve.
8. Aguarde a publicação e abra o endereço HTTPS exibido pelo GitHub Pages.

TESTAR E INSTALAR NO ANDROID
1. Abra o endereço HTTPS no Chrome do celular.
2. Permita localização para esse site quando solicitado.
3. Abra Percursos e inicie um teste de GPS ao ar livre.
4. Para instalar, use o botão de instalação que aparece no cabeçalho quando o Chrome disponibilizar a opção. Se não aparecer, abra o menu ⋮ do Chrome e escolha "Instalar app" ou "Adicionar à tela inicial".

NO IPHONE/IPAD
Abra no Safari, toque em Compartilhar e escolha "Adicionar à Tela de Início". O Safari pode não exibir o prompt automático de instalação.

IMPORTANTE — PRIVACIDADE E LIMITAÇÕES
- O código do site hospedado em GitHub Pages fica publicamente acessível se o repositório for público. Não coloque senhas, tokens privados ou informações pessoais no repositório.
- Os registros do PulseFit continuam armazenados no armazenamento local do navegador do dispositivo; publicar o HTML não envia automaticamente esses registros ao GitHub.
- A permissão de GPS é concedida ao endereço do site no navegador. HTTPS é necessário para a Geolocation API fora de localhost.
- O service worker armazena apenas o app shell. Não armazena tiles do OpenStreetMap nem respostas de terceiros, respeitando os serviços externos e evitando cache excessivo.
- A interface e os dados já salvos localmente podem funcionar offline. O mapa depende de internet para baixar os tiles; GPS pode variar conforme aparelho, navegador, permissões e recepção de sinal.
- O rastreamento contínuo em segundo plano pode ser suspenso pelo Android/navegador quando a tela é bloqueada. Esta versão não promete rastreamento GPS contínuo com o app fechado.

ATUALIZAÇÕES
Para atualizar o PulseFit, substitua os arquivos do repositório pelos novos arquivos da versão. O service worker tem nome de cache versionado e substitui o cache antigo quando a nova versão é ativada.


ATUALIZACAO v84
- O GPS foi integrado diretamente à ficha de divisões do tipo Corrida.
- A antiga aba Percursos foi removida da navegação.
- O mapa registra segmentos coloridos conforme corrida, tiro, caminhada e pausa/descanso.
- O botão de excluir treino voltou e também permite excluir o último treino cadastrado.
- Para atualizar: envie/substitua os arquivos do pacote no mesmo repositório GitHub Pages e aguarde a publicação.


ATUALIZACAO v84
- O painel de mapa agora é criado diretamente dentro do cartão da divisão de corrida, sem uma página/aba de percursos separada.
- O GPS inicia junto com o timer da corrida, pausa junto com o timer e finaliza ao concluir os blocos ou finalizar o treino.
- A captura GPS continua mesmo se o serviço de mapas não carregar; nesse caso, o trajeto pode ser registrado e exibido quando o mapa voltar.
- Para atualizar, substitua os arquivos do repositório pelos arquivos desta pasta. Mantenha os dados locais do navegador; não limpe o armazenamento.
