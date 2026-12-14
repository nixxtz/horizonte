# Horizonte

O site usa HTML e JavaScript estáticos. Mantenha index.html, style.css, manrope.ttf, OFL.txt, catalogo.js, detalhes.js e a pasta imagens juntos na pasta publicada pelo GitHub Pages. Para abrir diretamente a lista, adicione #catalogo ao endereço.

## Ativar as sugestões

1. No repositório, habilite Issues em Settings → General → Features. Para receber indicações da comunidade, o repositório deve ser acessível a ela.
2. Em Settings → Pages, selecione a branch e a pasta que contêm o site. Em endereços padrão usuario.github.io ou usuario.github.io/projeto, o formulário identifica o repositório automaticamente.
3. Em um domínio próprio ou para usar outro repositório, preencha a constante repositorio em catalogo.js com "usuario/repositorio". Não inclua tokens ou senhas.
4. Teste o botão Sugerir programa. O GitHub mostrará uma issue preenchida para o visitante confirmar. Ainda será necessário entrar em uma conta do GitHub. Sem repositório detectado, a prévia salva uma cópia local da sugestão.

## Publicar um programa

Confira se o projeto é oficial e se o código tem uma licença de código aberto. Confira também o destino do download e as instruções de verificação do mantenedor. Não execute anexos enviados na issue.

Para aprovar, copie uma linha de catalogo.js dentro de programas, separe as linhas com vírgulas e preencha nome, categoria, descrição, licença e site oficial. O site inclui as novas categorias automaticamente. Revise a alteração e faça o commit na branch publicada. Depois da atualização do Pages, feche a issue.

Também é possível enviar um pull request alterando apenas catalogo.js. Revise o código antes de aceitar. O site direciona aos downloads oficiais e não hospeda instaladores.

## Imagens e downloads

Para incluir a ficha completa, adicione em detalhes.js uma entrada com o mesmo nome usado em catalogo.js. Use somente URLs HTTPS de arquivos confirmados nas páginas oficiais. O botão Baixar aqui abre o arquivo no servidor do distribuidor. No Linux, o arquivo .flatpakref é uma referência de instalação. O site não armazena instaladores.

Os ícones e capturas em imagens/ vêm das fichas dos respectivos projetos no Flathub. Consulte os metadados em https://flathub.org/api/v2/appstream/ID substituindo ID pelo identificador de detalhes.js.

## Classificação

Os campos total e mes são um recorte das estatísticas públicas do Flathub em https://flathub.org/api/v2/stats/ID. Para atualizar, use installs_total e a soma dos 30 últimos dias completos de installs_per_day. Ajuste as datas exibidas no index.html e confira os links de cada versão antes de publicar.

As visualizações e os cliques diretos são contados no armazenamento local de cada navegador. Não há transmissão desses contadores nem confirmação de instalação.

A abertura com agradecimento aleatório é exibida uma vez por perfil de navegador. A chave horizonte:abertura fica no armazenamento local. A fonte Manrope é distribuída sob a licença em OFL.txt.

## Seleção do catálogo

Os 100 programas acrescentados aos seis originais foram selecionados entre os 250 resultados da [coleção de populares do Flathub](https://flathub.org/api/v2/collection/popular). Foram considerados projetos com licença livre, ficha ativa e imagens disponíveis, cobrindo diferentes finalidades. A popularidade no Linux serve de referência para descoberta e não representa um ranking mundial de todos os sistemas.

O filtro de plataforma indica a disponibilidade de links diretos no Horizonte. Para outras versões, use a página oficial de cada programa. As referências Linux vêm do [Flathub](https://flathub.org/). Para Windows e macOS, também consultamos os manifestos de [WinGet](https://github.com/microsoft/winget-pkgs) e [Homebrew Cask](https://formulae.brew.sh/cask/). Os instaladores não são armazenados neste repositório. Links podem mudar conforme os lançamentos.
