## Especificação da Task

A atividade consiste em implementar a tela responsável por exibir a lista de senhas cadastradas na aplicação **PlainText**.

A tela deve utilizar um `Scaffold` como estrutura principal, contendo:

- `LazyColumn` para exibição das senhas cadastradas;
- `AddButton` no campo `floatingActionButton`;
- `ListItem` para representar cada registro da lista.

Também deve ser possível selecionar um item da lista para posteriormente realizar sua edição.

---

## Descrição da Implementação

A tela foi desenvolvida utilizando **Jetpack Compose** e organizada através da função `ListView()`.

### 1. Estrutura principal da tela

A função `ListView()` utiliza um `Scaffold` contendo a barra superior, o botão de adição e o conteúdo principal da lista.

```kotlin
@Composable
fun ListView(
    navigateToAdd: () -> Unit,
    navigateToEdit: (PasswordInfo) -> Unit,
    viewModel: ListViewModel = hiltViewModel()
) {
    val listState = viewModel.listViewState

    Scaffold(
        topBar = {
            TopBarComponent()
        },
        floatingActionButton = {
            AddButton(
                onClick = navigateToAdd
            )
        }
    ) { innerPadding ->

        ListItemContent(
            modifier = Modifier.padding(innerPadding),
            listState = listState,
            navigateToEdit = navigateToEdit
        )
    }
}
````

O estado da tela é obtido através do `ListViewModel`:

```kotlin
val listState = viewModel.listViewState
```

As funções `navigateToAdd` e `navigateToEdit` são utilizadas para realizar as ações de navegação da tela.

---

### 2. Exibição da lista

A função `ListItemContent()` verifica inicialmente se os dados já foram carregados.

```kotlin
when {
    !listState.isCollected -> {
        LoadingScreen()
    }

    else -> {
        LazyColumn(
            modifier = modifier
                .fillMaxSize()
        ) {
            items(listState.passwordList.size) {
                ListItem(
                    listState.passwordList[it],
                    navigateToEdit
                )
            }
        }
    }
}
```

Enquanto os registros não estão disponíveis, é exibido o componente `LoadingScreen()`.

Após o carregamento, os registros presentes em:

```kotlin
listState.passwordList
```

são apresentados através de uma `LazyColumn`.

---

### 3. Item da lista

Cada senha cadastrada é representada pelo componente `ListItem()`.

```kotlin
@Composable
fun ListItem(
    password: PasswordInfo,
    navigateToEdit: (password: PasswordInfo) -> Unit
) {
    val title = password.name
    val subTitle = password.login

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .height(70.dp)
            .clickable {
                navigateToEdit(password)
            }
            .padding(horizontal = 10.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        // conteúdo do item
    }
}
```

São utilizadas principalmente as informações:

```kotlin
password.name
password.login
```

Dessa forma, cada item apresenta o nome do serviço e o login associado.

Também foi adicionada uma ação de clique:

```kotlin
.clickable {
    navigateToEdit(password)
}
```

Ao selecionar um registro, o objeto `PasswordInfo` correspondente é enviado para a ação de edição.

---

### 4. Botão de adição

O botão utilizado para adicionar um novo registro foi desenvolvido com `FloatingActionButton`.

```kotlin
@Composable
fun AddButton(
    onClick: () -> Unit
) {
    FloatingActionButton(
        onClick = {
            onClick()
        },
        containerColor = MaterialTheme.colorScheme.secondaryContainer,
        contentColor = MaterialTheme.colorScheme.secondary
    ) {
        Icon(
            Icons.Filled.Add,
            "Small floating action button."
        )
    }
}
```

O componente foi inserido no campo:

```kotlin
floatingActionButton
```

do `Scaffold`.

Quando pressionado, executa a função `navigateToAdd`.

---

### 5. Estado de carregamento

Enquanto os dados ainda não foram coletados pelo `ListViewModel`, é apresentada uma tela de carregamento.

```kotlin
@Composable
fun LoadingScreen() {
    Row(
        modifier = Modifier.fillMaxSize(),
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.Center
    ) {
        Text("Carregando")
    }
}
```

Esse comportamento é controlado pela propriedade:

```kotlin
listState.isCollected
```

---

## Preview da Tela

Para visualizar a tela diretamente no Android Studio, foi utilizado um estado fictício contendo algumas senhas de exemplo.

```kotlin
val fakeState = ListViewState(
    passwordList = listOf(
        PasswordInfo(
            id = 1,
            name = "Google",
            login = "usuario@gmail.com",
            password = "123456",
            notes = "Conta principal"
        ),
        PasswordInfo(
            id = 2,
            name = "GitHub",
            login = "usuarioGitHub",
            password = "git123",
            notes = "Conta de desenvolvimento"
        ),
        PasswordInfo(
            id = 3,
            name = "Instagram",
            login = "usuario123",
            password = "insta123",
            notes = "Conta pessoal"
        )
    ),
    isCollected = true
)
```

O uso de dados fictícios permite visualizar o funcionamento da `LazyColumn` sem depender do banco de dados durante o Preview.

### Resultado no Preview

> Inserir abaixo o print do Preview da tela.

![Preview da List Composable](CAMINHO_DO_PRINT_PREVIEW)

---

## Execução no Emulador

Após a implementação, a tela pode ser executada no emulador Android para validar o comportamento da lista.

Durante a execução é possível verificar:

* exibição dos registros cadastrados;
* funcionamento da rolagem da lista;
* botão flutuante de adição;
* seleção de um registro através do clique;
* estado de carregamento dos dados.

### Resultado no Emulador
<img width="406" height="868" alt="Screenshot from 2026-08-23 15-45-02" src="https://github.com/user-attachments/assets/b983b0bd-257f-4fb8-bcaa-54efdc28b902" />

---

## Estrutura da Implementação

```text
ListView
│
└── Scaffold
    ├── TopBarComponent
    │
    ├── AddButton
    │   └── navigateToAdd
    │
    └── ListItemContent
        │
        ├── LoadingScreen
        │
        └── LazyColumn
            │
            └── ListItem
                └── navigateToEdit
```



## Conformidade com a Especificação

| Requisito                                    | Status         |
| -------------------------------------------- | -------------- |
| Criação da tela de listagem de senhas        | ✅ Implementado |
| Utilização de `Scaffold`                     | ✅ Implementado |
| Utilização de `LazyColumn`                   | ✅ Implementado |
| `AddButton` no `floatingActionButton`        | ✅ Implementado |
| Utilização de `ListItem`                     | ✅ Implementado |
| Exibição do nome do registro                 | ✅ Implementado |
| Exibição do login do registro                | ✅ Implementado |
| Clique em cada item da lista                 | ✅ Implementado |
| Estado de carregamento                       | ✅ Implementado |
| Integração com `ListViewModel`               | ✅ Implementado |
| Preview com dados fictícios                  | ✅ Implementado |
| Preparação para navegação de adição e edição | ✅ Implementado |

```
