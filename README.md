# Meu aviso interativo

Você vai começar com uma prévia e, junto com a turma, transformar a página em um mural onde dá para criar, ver, editar e excluir posts.

## Antes de começar

1. Clone o repositório no VS Code com **Git: Clone** ou com `git clone URL_DO_REPOSITORIO`. Abra a pasta clonada no VS Code.
2. Abra `index.html` no navegador com dois cliques e deixe `script.js` aberto no VS Code.
3. Digite um título e uma mensagem diferentes do exemplo e clique em **Publicar aviso**. Só o título da prévia muda. Esse é o ponto de partida.

Depois de cada mudança, salve com **Ctrl + S**, atualize o navegador com **F5** e refaça o teste. Preencha os dois campos ao testar. Os posts desta atividade ficam na memória e somem quando você recarrega a página.

## Onde estou?

Use **Ctrl + F** em `script.js` para encontrar a etapa. Se aparecer mais de uma ocorrência, siga a indicação de função ou de bloco abaixo. Só avance depois de ver o resultado indicado. Construa cada etapa sobre o código da anterior.

| Etapa | O que você constrói | O que deve aparecer no navegador |
| --- | --- | --- |
| 01 | Mensagem da prévia | O título e a mensagem mudam ao publicar. |
| 02 | Ocultar e mostrar | O cartão some ao ocultar e volta ao publicar. |
| 03 | Criar posts | O número em **Ver posts** sobe a cada publicação. |
| 04 | Ler posts | A aba mostra um cartão por post em ordem do mais recente para o mais antigo. |
| 05 | Editar posts | **Editar** carrega os campos e **Salvar alterações** mantém a quantidade de posts. |
| 06 | Excluir posts | O cartão some da lista depois de confirmar e a contagem diminui. |

## Etapa 01 · Atualizar a mensagem

Em `publicarAviso()`, veja a linha que copia `titulo` para `tituloAviso.textContent`. Abaixo dela, use o mesmo caminho com `mensagem` e `mensagemAviso`. Troque o texto de status por “Prévia atualizada.”.

**Confira** se o cartão mostra exatamente os dois textos que você digitou.

## Etapa 02 · Ocultar a prévia

Em `ocultarAviso()`, use `aviso.hidden` para esconder o cartão e troque o texto de status por “Prévia oculta. Publique para mostrá-la novamente.”. Veja qual valor a função `publicarAviso()` usa para mostrar o cartão.

**Confira** se ocultar deixa os campos disponíveis e se publicar traz o cartão de volta.

## Etapa 03 · Guardar cada post

No primeiro marcador da etapa, crie `const posts = []` e selecione `#contador-posts` com o nome `contadorPosts`. Em `publicarAviso()`, no segundo marcador da etapa, use `unshift()` para colocar um objeto com `titulo` e `mensagem` no início da lista. Mostre `posts.length` no contador e troque o status para “Post publicado!”.

**Confira** se duas publicações mudam o número de 0 para 2. Os cartões entram na próxima etapa.

## Etapa 04 · Mostrar a lista

No marcador da etapa, selecione `#lista-posts`, `#lista-vazia` e `#modelo-post`. Use os nomes `listaPosts`, `listaVazia` e `modeloPost`. Abra o fim de `index.html` para ver o `<template>` que já está pronto e siga a sequência abaixo para criar `mostrarPosts()`.

1. Limpe o conteúdo de `#lista-posts`, atualize o contador e esconda “Nenhum post publicado ainda.” quando `posts.length > 0`.
2. Faça um `for` que começa no índice 0 e vai até antes de `posts.length`.
3. Dentro do laço, guarde `posts[indice]` em `post` e copie o modelo com `modeloPost.content.cloneNode(true)`. Preencha o `h3` e o `p` da cópia com `textContent` e coloque a cópia na lista com `append()`.

No final de `publicarAviso()`, troque a atualização do contador pela chamada `mostrarPosts()`.

**Confira** se aparecem dois cartões depois de duas publicações. O último que você publicou deve ficar no topo.

## Etapa 05 · Editar um post

1. Declare `let postEmEdicao = null` perto da lista de posts. Selecione `#titulo-editor`, `#botao-publicar` e `#botao-cancelar`.
2. No laço de `mostrarPosts()`, encontre `.botao-editar` na cópia do cartão, mostre o botão e ligue o clique a `editarPost(post)` com `() => editarPost(post)`.
3. No marcador da etapa, escreva `editarPost(post)`. Guarde esse objeto em `postEmEdicao`, preencha os campos com seus dados, mude o título e o texto do botão para o modo de edição, mostre **Cancelar edição** e chame `abrirAba("editor")`.
4. Em `publicarAviso()`, se `postEmEdicao` tiver um post, atualize o título e a mensagem desse objeto. Use `unshift()` no outro caso. Mantenha `mostrarPosts()` após essa decisão.
5. Escreva `sairDaEdicao()` para voltar `postEmEdicao` a `null`, limpar os campos com `formulario.reset()`, restaurar os textos do editor e esconder **Cancelar edição**. Chame a função ao salvar uma edição e ligue o clique de **Cancelar edição** a ela.

**Confira** se editar o segundo de dois posts muda só aquele cartão, com a contagem ainda em 2. Comece outra edição, mude algo e clique em **Cancelar edição**. A lista deve continuar como estava.

## Etapa 06 · Excluir um post

No laço de `mostrarPosts()`, mostre `.botao-excluir` e ligue o clique a `() => excluirPost(indice)`. Em `excluirPost(indice)`, peça confirmação com `window.confirm()`. Antes de remover o item, compare `posts[indice]` com `postEmEdicao`. Se forem o mesmo post, chame `sairDaEdicao()` para limpar o formulário. Use `posts.splice(indice, 1)` para remover o item e chame `mostrarPosts()` para atualizar a lista.

**Confira** se cancelar a confirmação mantém o post. Depois confirme a exclusão. Ao excluir o último, a aba volta a mostrar “Nenhum post publicado ainda.”.

## Teste final

Crie dois posts, edite um, exclua os dois e tente publicar deixando um dos campos vazio. Se travar, procure o primeiro teste da tabela que falhou e volte ao marcador daquela etapa.

Se sobrar tempo, personalize o `h1` em `index.html` e o fundo da regra `.aviso` em `style.css`.
