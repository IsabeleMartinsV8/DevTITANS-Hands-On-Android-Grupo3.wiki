

## Especificação da Task

A atividade consiste em implementar a autenticação da aplicação **PlainText**, utilizando os valores atuais de login e senha armazenados no `PreferencesViewModel`.

Ao pressionar o botão **Enviar**, as credenciais informadas pelo usuário devem ser verificadas. Caso sejam inválidas, deve ser exibido um `Toast` com a mensagem:

```text
Login/Senha invalidos
```

Caso as credenciais estejam corretas, a aplicação deve realizar a navegação para a tela `List`.

## Descrição da Implementação

A autenticação foi implementada utilizando os estados da `LoginScreen` para armazenar os valores digitados pelo usuário e o `PreferencesViewModel` como fonte das credenciais válidas da aplicação.

O fluxo de autenticação é iniciado quando o usuário pressiona o botão **Enviar**.

### Verificação das Credenciais

No `PreferencesViewModel`, foi criada a função `checkCredentials()`, responsável por comparar o login e a senha informados com os valores armazenados em `PreferencesState`:

```kotlin
fun checkCredentials(
    login: String,
    password: String
): Boolean {
    return login == preferencesState.login &&
        password == preferencesState.password
}
```

Por padrão, o estado de preferências foi inicializado com:

```kotlin
PreferencesState(
    login = "devtitans",
    password = "123",
    preencher = true
)
```

Dessa forma, a autenticação utiliza sempre os valores atuais definidos na tela de Preferências. Caso o usuário altere o login ou a senha, a função `checkCredentials()` passa a considerar os novos valores.

### Compartilhamento do PreferencesViewModel

Para que a tela de Login e a tela de Preferências utilizem a mesma fonte de dados, uma única instância de `PreferencesViewModel` é utilizada no nível do `PlainTextApp`.

Essa instância é encaminhada para as telas que precisam acessar as preferências:

```kotlin
composable<Screen.Login> {
    Login_screen(
        navigateToSettings = appState::navigateToPreferences,
        navigateToList = appState::navigateToList,
        preferencesViewModel = preferencesViewModel
    )
}
```

Com isso, alterações realizadas na tela de Preferências ficam disponíveis para a autenticação na tela de Login.

### Ação do Botão Enviar

Foi adicionada ao `LoginContent` a função:

```kotlin
onSubmit: () -> Unit
```

Essa função representa a ação executada ao pressionar o botão **Enviar**.

O botão utiliza:

```kotlin
Button(
    onClick = onSubmit,
    enabled = state.buttonEnabled
)
```

A lógica de autenticação é definida na `Login_screen`:

```kotlin
onSubmit = {
    if (
        preferencesViewModel.checkCredentials(
            state.login,
            state.password
        )
    ) {
        navigateToList()
    } else {
        Toast.makeText(
            context,
            "Login/Senha invalidos",
            Toast.LENGTH_SHORT
        ).show()
    }
}
```

### Tratamento de Credenciais Inválidas

Quando `checkCredentials()` retorna `false`, é exibido um `Toast` informando que as credenciais não são válidas:

```kotlin
Toast.makeText(
    context,
    "Login/Senha invalidos",
    Toast.LENGTH_SHORT
).show()
```

Nesse caso, o usuário permanece na `LoginScreen` e pode corrigir os dados informados.

### Navegação em Caso de Sucesso

Quando as credenciais estão corretas, é executada a função:

```kotlin
navigateToList()
```

Essa função é fornecida pelo `AppState` e direciona a aplicação para `Screen.List`.

O fluxo de sucesso é:

```text
Credenciais corretas
        ↓
checkCredentials() = true
        ↓
navigateToList()
        ↓
Screen.List
```

### Controle do Botão Enviar

O botão de autenticação utiliza o estado `buttonEnabled` da `LoginViewState`:

```kotlin
data class LoginViewState(
    val login: String = "",
    val password: String = "",
    val saveLogin: Boolean = false,
    val buttonEnabled: Boolean = false
)
```

O botão permanece desabilitado enquanto algum dos campos estiver vazio.

A atualização é feita pelo `LoginViewModel`:

```kotlin
fun updateLogin(login: String) {
    loginState = loginState.copy(
        login = login,
        buttonEnabled =
            login.isNotBlank() &&
            loginState.password.isNotBlank()
    )
}
```

e:

```kotlin
fun updatePassword(password: String) {
    loginState = loginState.copy(
        password = password,
        buttonEnabled =
            loginState.login.isNotBlank() &&
            password.isNotBlank()
    )
}
```

Assim, o botão **Enviar** somente pode ser utilizado quando os campos de login e senha estiverem preenchidos.

## Fluxo da Autenticação

```text
Usuário preenche login e senha
              ↓
        LoginViewModel
              ↓
    LoginViewState atualizado
              ↓
     Botão Enviar habilitado
              ↓
      Usuário pressiona
              ↓
 PreferencesViewModel
   .checkCredentials()
              ↓
       ┌──────┴──────┐
       ↓             ↓
     válido       inválido
       ↓             ↓
navigateToList()    Toast
       ↓        "Login/Senha
 Screen.List       invalidos"
```

## Testes Realizados

A autenticação foi validada no emulador utilizando diferentes combinações de credenciais.

### Credenciais Corretas

```text
Login: devtitans
Senha: 123
```

**Resultado esperado:** navegação para a tela `List`.

### Senha Incorreta

```text
Login: devtitans
Senha: 999
```

**Resultado esperado:** exibição do `Toast`:

```text
Login/Senha invalidos
```

### Login Incorreto

```text
Login: usuario
Senha: 123
```

**Resultado esperado:** exibição do `Toast` informando que as credenciais são inválidas.

### Alteração das Credenciais

Também foi considerado o comportamento após a alteração das credenciais na tela de Preferências.

Exemplo:

```text
Senha anterior: 123
Nova senha: 456
```

Após a alteração:

```text
devtitans / 123 → credenciais inválidas
devtitans / 456 → credenciais válidas
```

Esse teste confirma que a autenticação utiliza os valores atuais armazenados no `PreferencesViewModel`.

## Registro da Execução

### Credenciais Inválidas
<img width="366" height="789" alt="Screenshot from 2026-08-23 14-52-11" src="https://github.com/user-attachments/assets/7d2390f0-dbeb-4d2b-bd81-41f026138b43" />



### Credenciais Válidas
<img width="366" height="789" alt="Screenshot from 2026-08-23 14-52-46" src="https://github.com/user-attachments/assets/aec8e00e-1a40-4338-8178-38edac9cb2f8" />

> Inserir o print da tela `List` após uma autenticação realizada com sucesso.

## Conformidade com a Especificação

| **Requisito**                                               | **Status**     |
| ----------------------------------------------------------- | -------------- |
| Leitura dos estados atuais de login e senha                 | ✅ Implementado |
| Função no ViewModel para verificar as credenciais           | ✅ Implementado |
| Verificação executada ao pressionar o botão Enviar          | ✅ Implementado |
| Exibição do Toast `Login/Senha invalidos`                   | ✅ Implementado |
| Permanência na LoginScreen em caso de erro                  | ✅ Implementado |
| Navegação para `Screen.List` em caso de sucesso             | ✅ Implementado |
| Utilização das credenciais atuais do `PreferencesViewModel` | ✅ Implementado |
| Botão Enviar habilitado após preenchimento dos campos       | ✅ Implementado |
| Teste da autenticação no emulador                           | ✅ Implementado |
| Registro dos responsáveis pela atividade                    | ✅ Implementado |
