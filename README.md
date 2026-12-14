# Horizonte

O site usa HTML e JavaScript estáticos. Mantenha index.html e catalogo.js juntos na pasta publicada pelo GitHub Pages. Para abrir diretamente a lista, adicione #catalogo ao endereço.

## Ativar as sugestões

1. No repositório, habilite Issues em Settings → General → Features. Para receber indicações da comunidade, o repositório deve ser acessível a ela.
2. Em Settings → Pages, selecione a branch e a pasta que contêm o site. Em endereços padrão usuario.github.io ou usuario.github.io/projeto, o formulário identifica o repositório automaticamente.
3. Em um domínio próprio ou para usar outro repositório, preencha a constante repositorio em catalogo.js com "usuario/repositorio". Não inclua tokens ou senhas.
4. Teste o botão Sugerir programa. O GitHub mostrará uma issue preenchida para o visitante confirmar. Ainda será necessário entrar em uma conta do GitHub. Sem repositório detectado, a prévia salva uma cópia local da sugestão.

## Publicar um programa

Confira se o projeto é oficial e se o código tem uma licença de código aberto. Confira também o destino do download e as instruções de verificação do mantenedor. Não execute anexos enviados na issue.

Para aprovar, copie uma linha de catalogo.js dentro de programas, separe as linhas com vírgulas e substitua os seis valores. O site inclui as novas categorias automaticamente. Revise a alteração e faça o commit na branch publicada. Depois da atualização do Pages, feche a issue.

Também é possível enviar um pull request alterando apenas catalogo.js. Revise o código antes de aceitar. O site direciona aos downloads oficiais e não hospeda instaladores.
