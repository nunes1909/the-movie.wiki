# Um pouco sobre as Features:
- **Feature de Filmes.**
   - Nesta feature é exibida uma listagem dos filmes mais populares no momento.
     - Cada item dessa lista possui a ação de ir para a feature de Detalhes.
   - Nesta feature é exibido um Filme principal.
     - O filme principal possui três botões de ação:
       - Salvar/Remover dos favoritos.
       - Abrir Trailer.
       - Abrir os Detalhes.
- **Feature de Séries.**
   - Exatamente a mesma coisa que a feature de Filmes, com a exceção de que os movies são Séries.
- **Feature de Pesquisa.**
  - Nesta feature é feita uma pesquisa por qual quer Filme.
  - Os itens apresentados na listagem possuem a ação de ir para a feature de Detalhes.
  - Nesta feature não é possível buscar por Séries, pois o endpoint de Multi Search da API estava com defeito durante o desenvolvimento do App.
- **Feature de Favoritos.**
  - Nesta feature é exibida uma listagem dos Filmes e Séries salvos como favoritos.
  - A listagem desta feature possui animação com ItemTouchHelper para remover itens.
  - Os itens apresentados nesta listagem também possuem a ação de ir para a feature de Detalhes.
  - Nesta feature também é possível pesquisar pelos Filmes e Séries salvos.
- **Feature de Detalhes:**
  - Nesta feature é exibido o Banner principal do filmes.
     - Neste Banner é possível clicar para abrir o Trailer do Movie.
  - É exibida a imagem em Cartaz do Movie.
  - São exibidos Título, Descrição, Nota e Gêneros.
     - Existe uma ação de clique na Descrição em que é aberto um Dialog.
        - Neste Dialog é possível ver o Banner, o título e a Descrição completa.
        - Em alguns casos a Descrição é muito grande e por isso ela é limitada na feature de Detalhes.
  - Nessa feature é exibida uma lista com Filmes ou Séries semelhantes ao Movie que está aberto.
  - Nessa feature existe um Checkbox que ao marcar o Movie é salvo nos favoritos, e ao desmarcar o Movie é removido.
- **Feature de Splash:**
  - Nessa feature é apresentado um Splash Screen com o logo da Aplicação em conjunto com uma animação de Fade-in e out.
  - Ela foi configurada para ser exibida toda vez que o App for aberto.
- **Feature Navegação:**
  - Esta não é exatamente uma feature, mas sim dois componentes:
    - Bottom Navigation e NavGraph, que são os responsáveis por toda a nevagação do App.

# Animações:
### Animação de Abertura:
![Abertura](https://user-images.githubusercontent.com/80295127/193172578-952e73b9-32fa-4a2d-be16-d1d896612809.gif)
### Animação dos Filmes:
![Filmes](https://user-images.githubusercontent.com/80295127/193172676-62d123a1-ec19-4f1d-9d03-029a3ea58a86.gif)
### Animação das Séries:
![Series](https://user-images.githubusercontent.com/80295127/193172707-8b104b38-63e4-4372-8436-e7d450b48a4b.gif)
### Animação de Pesquisa:
![Pesquisa](https://user-images.githubusercontent.com/80295127/193172764-4b93b543-c9c0-4540-9de6-cd5bdb787aec.gif)
### Animação dos Favoritos:
![Vídeo sem título ‐ Feito com o Clipchamp](https://user-images.githubusercontent.com/80295127/193172790-dc083cab-269c-45d8-8848-348f4bc54b37.gif)
### Animação dos Detalhes:
![detalhes](https://user-images.githubusercontent.com/80295127/193172810-02123381-76fb-48dc-aa55-618838af6c0c.gif)
