## Especificação da Task

A atividade consiste em implementar a tela responsável por **adicionar novas senhas** e **editar registros existentes** na aplicação **PlainText**.

A mesma tela deve atender aos dois casos:

```text
Adicionar nova senha
        ↓
campos inicialmente vazios

Editar Senha
        ↓
campos preenchidos com os dados existentes
````

A interface utiliza `Scaffold` como estrutura principal e o componente `EditInput` para os campos de entrada.

---

## Descrição da Implementação

A função `EditList()` recebe um objeto `Screen.EditList`, que contém um `PasswordInfo` com os dados do registro.

```kotlin
@Composable
fun EditList(
    args: Screen.EditList,
    navigateBack: () -> Unit,
    savePassword: (password: PasswordInfo) -> Unit
)
```

O objeto recebido é utilizado para preencher os campos durante uma edição ou identificar quando o usuário deseja cadastrar uma nova senha.

---

## Adição e Edição

A função `isPasswordEmpty()` verifica se o registro recebido possui informações.

```kotlin
fun isPasswordEmpty(password: PasswordInfo): Boolean {
    return password.name.isEmpty() &&
            password.login.isEmpty() &&
            password.password.isEmpty() &&
            password.notes.isNullOrEmpty()
}
```

Quando todos os campos estão vazios, a tela apresenta:

```text
Adicionar nova senha
```

Caso o objeto possua informações, é apresentado:

```text
Editar Senha
```

A definição do título é realizada através de:

```kotlin
val titulo = if (isPasswordEmpty(password)) {
    "Adicionar nova senha"
} else {
    "Editar Senha"
}
```

---

## Estados dos Campos

Os valores recebidos pelo `PasswordInfo` são utilizados para inicializar os estados da interface.

```kotlin
val nomeState = rememberSaveable {
    mutableStateOf(password.name)
}

val usuarioState = rememberSaveable {
    mutableStateOf(password.login)
}

val senhaState = rememberSaveable {
    mutableStateOf(password.password)
}

val notasState = rememberSaveable {
    mutableStateOf(password.notes.orEmpty())
}
```

Assim, durante uma edição os campos são preenchidos com os dados existentes. Para novos registros, os campos permanecem inicialmente vazios.

---

## Estrutura da Tela

A interface foi construída utilizando `Scaffold` e uma `Column` para organizar os componentes verticalmente.

```kotlin
Scaffold(
    topBar = {
        TopBarComponent()
    }
) { innerPadding ->

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(innerPadding)
            .padding(vertical = 20.dp)
    ) {
        // campos e botão
    }
}
```

---

## Campos EditInput

O componente `EditInput` foi utilizado para os campos Nome, Usuário, Senha e Notas.

```kotlin
EditInput(
    textInputLabel = "Nome",
    textInputState = nomeState
)

EditInput(
    textInputLabel = "Usuário",
    textInputState = usuarioState
)

EditInput(
    textInputLabel = "Senha",
    textInputState = senhaState
)

EditInput(
    textInputLabel = "Notas",
    textInputState = notasState,
    textInputHeight = 100
)
```

O componente utiliza um `OutlinedTextField`, atualizando o estado conforme o usuário digita.

```kotlin
OutlinedTextField(
    value = textInputState.value,
    onValueChange = {
        textInputState.value = it
    },
    label = {
        Text(textInputLabel)
    }
)
```

---

## Salvamento dos Dados

Ao pressionar o botão **Salvar**, é criado um novo objeto `PasswordInfo` com os valores atuais dos campos.

```kotlin
Button(
    onClick = {
        savePassword(
            PasswordInfo(
                id = password.id,
                name = nomeState.value,
                login = usuarioState.value,
                password = senhaState.value,
                notes = notasState.value.ifBlank { null }
            )
        )

        navigateBack()
    }
) {
    Text("Salvar")
}
```

Após o salvamento, a função `navigateBack()` retorna o usuário para a tela de lista.

```text
Campos preenchidos
        ↓
Botão Salvar
        ↓
PasswordInfo
        ↓
savePassword()
        ↓
ListViewModel
        ↓
PasswordDBStore
        ↓
Room
        ↓
navigateBack()
        ↓
ListView
```

---

## Preview da Tela

Como a atividade envolve a implementação de uma nova interface, o Preview pode ser utilizado para validar visualmente os campos e a organização da tela antes da execução no aplicativo.


### Execução no Emulador

Também pode ser registrado o funcionamento da tela no emulador.
<img width="738" height="1599" alt="WhatsApp Image 2026-08-24 at 21 32 34" src="https://github.com/user-attachments/assets/bee7c501-78dd-438c-be59-e3e340763fc4" />

---

# 7.1 - EditList Navegação

## Especificação da Task

A atividade também contempla a integração da tela `EditList` ao sistema de navegação da aplicação.

Foram implementados:

* destino `EditList` na estrutura `Screen`;
* função de navegação no `AppState`;
* registro da tela no `NavHost`;
* navegação pelo botão `+`;
* navegação pelo clique em um item da lista.

---

## Destino EditList

O destino recebe um `PasswordInfo` como argumento.

```kotlin
@Serializable
data class EditList(
    val password: PasswordInfo
)
```

O mesmo destino é utilizado para adicionar ou editar registros.

---

## Função de Navegação

No `JetcasterAppState`, foi adicionada a função:

```kotlin
fun navigateToEditList(
    password: PasswordInfo
) {
    navController.navigate(
        Screen.EditList(password)
    )
}
```

Essa função centraliza a navegação para a tela `EditList`.

---

## Navegação pelo Botão +

Na tela de lista, o botão `+` utiliza um `PasswordInfo` vazio.

```kotlin
navigateToAdd = {
    appState.navigateToEditList(
        PasswordInfo(
            id = 0,
            name = "",
            login = "",
            password = "",
            notes = null
        )
    )
}
```

Como todos os campos estão vazios, a tela identifica que se trata de um novo registro.

```text
ListView
   ↓
botão +
   ↓
PasswordInfo vazio
   ↓
Screen.EditList
   ↓
Adicionar nova senha
```

---

## Navegação para Edição

Ao clicar em um registro da lista, o `PasswordInfo` correspondente é enviado para a tela de edição.

```kotlin
.clickable {
    navigateToEdit(password)
}
```

A navegação é conectada através de:

```kotlin
navigateToEdit = appState::navigateToEditList
```

O fluxo fica:

```text
ListItem
   ↓
PasswordInfo existente
   ↓
navigateToEditList()
   ↓
Screen.EditList
   ↓
Editar Senha
```

Os campos são preenchidos automaticamente com os dados do registro selecionado.

---

## Registro no NavHost

O destino foi registrado no `NavHost` utilizando `PasswordInfo` como argumento parcelável.

```kotlin
composable<Screen.EditList>(
    typeMap = mapOf(
        typeOf<PasswordInfo>() to parcelableType<PasswordInfo>()
    )
) {
    val args = it.toRoute<Screen.EditList>()

    EditList(
        args = args,
        navigateBack = {
            appState.navController.popBackStack()
        },
        savePassword = { password ->
            listViewModel.savePassword(password)
        }
    )
}
```

Com isso, o botão **Salvar** persiste os dados através do `ListViewModel` e retorna para a lista.

---

## Geração Automática do ID

Durante os testes, foi identificado que novas senhas estavam substituindo registros existentes por utilizarem o mesmo identificador.

Para resolver o problema, a chave primária da entidade `Password` passou a utilizar geração automática.

```kotlin
@PrimaryKey(autoGenerate = true)
@ColumnInfo(name = "id")
val id: Int = 0
```

Para novos registros:

```text
Nova senha
id = 0
   ↓
Room gera novo ID
```

Exemplo:

```text
Google     → id 1
GitHub     → id 2
Instagram  → id 3
```

Durante uma edição, o identificador existente é mantido, permitindo atualizar somente o registro selecionado.

---

## Fluxo Completo

```text
                     ListView
                    /        \
                   /          \
              botão +       ListItem
                 ↓              ↓
          PasswordInfo      PasswordInfo
              vazio          existente
                 \              /
                  \            /
                   ↓          ↓
               navigateToEditList()
                        ↓
                 Screen.EditList
                        ↓
                    EditList
                   /        \
                  ↓          ↓
        Adicionar nova    Editar Senha
             senha
                  \          /
                   \        /
                    ↓      ↓
                      Salvar
                        ↓
                 ListViewModel
                        ↓
                PasswordDBStore
                        ↓
                      Room
                        ↓
                voltar para List
```

---

## Testes Realizados

### Adicionar nova senha

Foi utilizado o botão `+` da tela `List`. Após preencher os campos e selecionar **Salvar**, um novo registro foi inserido no banco e exibido na lista.

Também foi validada a criação de múltiplos registros, confirmando que cada senha recebe um identificador diferente.

### Editar senha

Foi selecionado um registro existente. A tela `EditList` foi aberta com os dados preenchidos e, após a alteração e salvamento, o registro correspondente foi atualizado.

---

## Conformidade com a Especificação

| **Requisito**                                 | **Status**     |
| --------------------------------------------- | -------------- |
| Implementação da tela `EditList`              | ✅ Implementado |
| Utilização de `Scaffold`                      | ✅ Implementado |
| Utilização de `EditInput`                     | ✅ Implementado |
| Campo Nome                                    | ✅ Implementado |
| Campo Usuário/Login                           | ✅ Implementado |
| Campo Senha                                   | ✅ Implementado |
| Campo Notas                                   | ✅ Implementado |
| Modo `Adicionar nova senha`                   | ✅ Implementado |
| Modo `Editar Senha`                           | ✅ Implementado |
| Salvamento através de `ListViewModel`         | ✅ Implementado |
| Destino `Screen.EditList`                     | ✅ Implementado |
| Entrada de `EditList` no `NavHost`            | ✅ Implementado |
| Função de navegação para `EditList`           | ✅ Implementado |
| Botão `+` abre `Adicionar nova senha`         | ✅ Implementado |
| Clique em `ListItem` abre `Editar Senha`      | ✅ Implementado |
| Retorno para a lista após salvar              | ✅ Implementado |
| Geração automática de IDs                     | ✅ Implementado |
| Inclusão de múltiplas senhas sem substituição | ✅ Implementado |
| Testes de adição e edição                     | ✅ Implementado |
| Registro dos responsáveis                     | ✅ Implementado |

```
