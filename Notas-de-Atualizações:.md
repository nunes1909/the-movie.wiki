# v1.0 ➡ v2.0
* Inclusão da feature de Login com Firebase Authentication.
  * Possibilidade de Login com conta Google.
* Inclusão da feature de Cadastro com Firebase Authentication.
  * Criação de usuários com E-mail e Senha.
* Inclusão da feature de Conta.
  * Com informação do usuário atual logado.
  * Com botão de acesso a feature de Favoritos.
  * Com botão de Logout.
* Modificações na feature Favoritos:
  * Removido o acesso à feature diretamente pelo Bottom Navigation, agora o acesso é somente pela feature de Conta.
  * Removida a ImageView e TextView para quando a listagem estava vazia.
  * Agora os Movies são salvos/excluídos não mais em cache, mas sim no Cloud Firestore.
    * Cada usuário possui seus movies salvos no firebase.
* Modulos:
  * Removido o modulo de Cache e as dependências Room.
  * Agora a persistência de dados é feita no modulo Remote com o Cloud Firestore.